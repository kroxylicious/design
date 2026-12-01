# 000 - Applied configuration identity

Today a proxy instance cannot say which configuration it runs, so a fleet cannot tell whether its instances agree, and a half applied hot reload is visible only to its caller and in metrics and logs.
This proposal adds an identity for the configuration each instance applies, a digest of a canonical form plus an optional revision, exposed as two info metrics, on `GET /configz` and in a log line.
It is one of three proposals answering the discussion on [kroxylicious#4705](https://github.com/kroxylicious/kroxylicious/issues/4705), next to readiness and health signalling ([design#PR_READINESS](https://github.com/kroxylicious/design/pull/PR_READINESS)) and controlled drain and shutdown ([design#PR_DRAIN](https://github.com/kroxylicious/design/pull/PR_DRAIN)).
Receiving configuration, by push or by pull, stays with controllers under the SPI of design PR https://github.com/kroxylicious/design/pull/117 and is Future work, because the identity lets either be verified.

## Current situation

`ConfigParser` parses one YAML file into the `Configuration` record, ten top level keys, and rejects a key the running version does not know.
`ConfigParser.toYaml(Configuration)` is not canonical: keys follow declaration or input order, durations take their largest unit, `RecordEncryption` and its fully qualified class name serialise differently, and an `InlinePassword` is written in clear.

`KafkaProxy.reconfigure(Configuration)`, added by [proposal 083](./083-hot-reload-feature.md), reconciles `virtualClusters`, `filterDefinitions`, `defaultFilters`, `routerDefinitions` and `clusterDefinitions`.
The other five sections (`management`, `micrometer`, `useIoUring`, `development` and `network`) are static: `StaticSectionDiffer` rejects a difference with `StaticConfigurationChangedException` and treats any new top level key as static by default.
`ReplaceCluster` removes a modified cluster and adds the new one.
When the add half fails, because a filter factory throws from `initialize()` or a gateway port cannot be bound, the cluster stays `stopped` and the result carries a `ReconfigureError`.
The orchestrator still records the submitted configuration as current, so a later reconfigure with the same section does not retry the cluster.
It records nothing when a `RuntimeException` escapes change detection, planning or applying, the `catastrophic` outcome.
It keeps that configuration in a private field with no getter, and nothing in the shipped binary calls `reconfigure()` today.

No metric describes a configuration: `kroxylicious_reconfigure_total{outcome}` and `kroxylicious_reconfigure_clusters_affected_total{operation,outcome}` say that a reload ran and how it ended, and the lifecycle metrics of [proposal 016](./016-virtual-cluster-lifecycle.md) say which cluster is `serving` or `stopped`.
The management server serves `GET /livez`, always 200, and `GET /metrics` when `management.endpoints.prometheus` is present: GET only, exact path match, text/plain, no TLS, no authentication.

The Kubernetes operator renders one `Configuration` per `KafkaProxy` into the ConfigMap `<name>-proxy-config`, mounted with `subPath`, never refreshed in a running pod ([proposal 151](./151-proxy-pod-scheduling.md)).
Changes reach the pods through a rolling update forced by the pod template annotation `kroxylicious.io/referent-checksum`.
That checksum is a CRC-32 over the `uid` and `generation` or `resourceVersion` of the virtual cluster resources, their own referent checksums, and on OpenShift the Route host names.
It identifies resource versions, not the rendered configuration, is computed in the Deployment dependent resource after the ConfigMap, and the proxy never sees it.
The operator never reads pods or the management endpoint, and both of its probes read `GET /livez`.
Files the configuration points at are part of it, as the README says, but plugins read them outside the runtime's view, a gap proposal 083 records.

## Motivation

The discussion on kroxylicious#4705 asks for a way to keep every instance on the same configuration and to detect when one is not.
This proposal supplies the primitive detection lacks: an identity each instance reports for the configuration it runs, exported as a metric next to the readiness signal.

The three proposals share one worked example.
A bank runs the producing and consuming applications and a proxy tier (tier A) in its own Kubernetes cluster, managed by the operator.
A brokerage runs the Kafka brokers and a proxy tier (tier B) on Podman hosts managed with Ansible, behind HAProxy in TCP mode.
Neither organisation can reach the other's platform, management ports or Prometheus: only Kafka traffic to the address the brokerage publishes crosses the boundary.
The identity is scraped inside each domain and compared where the scrapes are collated, within a tier, and because it travels wherever metrics go it must never carry a secret.

The severity of divergence depends on what the configuration does.
For traffic management configuration, such as an advertised address pattern or a connect timeout, a rolling change is eventual consistency, because Kafka clients retry and reconnect on their own.
For payload transforming configuration it is a correctness problem: suppose the brokerage adds the `RecordEncryption` filter to tier B and one host runs the new configuration first.
A record produced through an old host lands in the topic as plaintext, the same record through the new host is encrypted.
The filter's `unresolvedKeyPolicy`, `PASSTHROUGH_UNENCRYPTED` by default or `REJECT`, governs records whose key cannot be resolved on the instance that has the filter, a same instance choice rather than divergence, and neither value can see that another instance lacks the filter.
On fetch the filter passes a record without an encryption wrapper through unchanged, so the plaintext is served silently through the new host too, and nothing self heals.

The identity also settles what a failed push leaves open, whether the configuration applied and the response was lost or it never applied.
A source that reads back what each instance reports needs no reliable acknowledgement and reconciles the difference, as the operator already does on Kubernetes.

## Proposal

### Scope

The proposal adds no transport: a push endpoint, a file watcher or a pull controller is a `VirtualClusterConfigController` under the SPI of design PR 117 and is Future work.
On its own it reports and detects, design#PR_READINESS makes an instance that could not apply its configuration fail closed, and design#PR_DRAIN lets a rolling change avoid its window outside the operator.
Statements about Kubernetes, Podman, systemd, HAProxy, Ansible, Prometheus and Kafka clients follow those platforms' documentation and are not verified in this repository.

### Intended and applied

The intended configuration is the one the orchestrator last committed: the startup file, or the argument of any `reconfigure()` that ran to completion, with or without per cluster errors.
A reconfigure rejected before any change, for a static difference or a concurrent call, and one that failed catastrophically while planning or applying, leave it untouched.
The applied configuration needs no new bookkeeping: it is the intended configuration minus every `virtualClusters` entry whose cluster is not `serving` or has no registry entry, with everything else unchanged, including the static sections.
A serving cluster always runs its section of the intended configuration, because any difference in it or in a definition it reaches would have made the change detectors replace it.
A cluster whose add or replace failed is `stopped`, or absent from the registry when a new cluster's model could not be built, and contributes nothing.
After a successful reconfigure the two are equal, after a partial failure they differ until someone acts, because proposal 083 never retries a failed cluster until its section changes.
Whenever applied differs from intended the instance is not ready under design#PR_READINESS, whose verdict requires every cluster of the intended configuration to be serving.
The converse does not hold: a cordoned, draining or stopping instance is not ready with equal identities, and `kroxylicious_proxy_state` says which.
Both identities are evaluated at the end of startup and at each `commit()`, never on read, so neither the shutdown drain nor an administrative drain moves them.

### Digest and revision

The digest is `sha256:` followed by the lower case hexadecimal SHA-256 of a canonical form computed over the parsed `Configuration`, never over the bytes of a file.
Whatever the change detectors of proposal 083 treat as equal shares a digest, so layout, comments and the spellings below do not matter.
The canonical form is the mapper's JSON tree of the record, normalised as follows.

- Map keys are sorted.
- Null, empty, `false` and zero values are omitted, as the mapper's `NON_DEFAULT` inclusion already does.
- A documented default written out, such as `drainTimeout: 10s`, stays, because `VirtualCluster.sameAs()` treats it as different from an absent value.
- Durations are written in the mapper's compact form, so `120s` and `2m` are one value.
- Plugin type names are replaced by the fully qualified class name the plugin registry resolves them to, so both spellings of `RecordEncryption` are one value.
- The lists the change detectors index by name are sorted by name: `virtualClusters`, `filterDefinitions`, `clusterDefinitions`, `routerDefinitions` and each cluster's `gateways`, which `VirtualCluster.canonical()` already sorts.
- `defaultFilters`, a cluster's `filters` and a router's routes keep their order, which is semantic.
- Every `PasswordProvider` value is removed: an `InlinePassword` becomes a fixed marker, and a file based secret contributes its path and other non secret attributes, never the file's content.

The digest therefore never depends on secret material, and a changed inline password does not change it while a changed path does.
Because the static sections are in the digest, a per host value such as `management.bindAddress` or a host tag under `micrometer` makes every host's digest unique.
A tier runs identical files, with the container on `0.0.0.0` and the port scoped by `PublishPort` or a firewall as the `PublishPort=` line of design#PR_READINESS does.

The revision is an optional string chosen by whoever produces the configuration, a commit id, a run id or the operator's referent checksum, carried under a new optional top level key:

```yaml
metadata:
  revision: 7f3a9c1   # chosen by the source of the file, carried, not interpreted
management:
  endpoints:
    prometheus: {}
```

`metadata.revision` is ignored by every other component and limited to one line of at most 253 characters, since it becomes a label and a log field.
The revision is not part of the digest input: the digest identifies the content, the revision the delivery.
A byte identical configuration therefore has one digest in every Kubernetes cluster and on every host, whatever was stamped.
`metadata` is carried, not compared: `StaticSectionDiffer` excludes it, since a new key is static by default and every stamped delivery would otherwise be rejected, and no change detector reads it.
A reconfigure that differs only in the revision therefore applies nothing, counts as a `success` like any other no-op, and replaces both series with the new `revision` label and unchanged digests.
The key does not collide with design PR https://github.com/kroxylicious/design/pull/96, which adds `version` at the top level.
Under design PR 117 `metadata` travels in the `Snapshot`, the identities still move only at `commit()`, and design#PR_READINESS owns what ready means before the first one.

### Exposure

`kroxylicious_applied_configuration_info{digest,revision}` identifies the configuration the instance serves and `kroxylicious_intended_configuration_info{digest,revision}` the one last committed.
Both follow `kroxylicious_build_info{version,commit_id}`, the one identity exported today: a gauge fixed at 1 with its values in labels.
Both always carry both labels, `revision=""` when there is none, because `MeterRegistries` rejects a name registered with a different label set.
Exactly one series exists per name: when a value changes the previous series is removed, as `MeterRegistries.close()` removes meters, so no dead series accumulate.
The intended series appears at startup before any port is bound, the applied series when the proxy reaches `STARTED`, where startup is all or nothing so the two are equal.

`GET /configz` on the management server returns the same values as three lines of text:

```
applied: sha256:db2df66b88567d05acf531e182c18b5f4d937bfeb8a8361a4387c0957f4cb798
intended: sha256:db2df66b88567d05acf531e182c18b5f4d937bfeb8a8361a4387c0957f4cb798
revision: 7f3a9c1
```

While starting the first line reads `applied: none`, and without a revision the third line reads `revision:` with nothing after the colon.
The route is always on when `management` is configured, like `GET /livez`, since it carries no secret.
The proxy also logs one INFO line at startup and at every commit with the keys `appliedDigest`, `intendedDigest` and `revision`.

### Divergence is a comparison

Divergence is more than one applied digest in a tier for longer than its rollout window.

```
count(count by (digest) (kroxylicious_applied_configuration_info{job="proxy-tier-b"})) > 1

kroxylicious_applied_configuration_info unless on (instance, digest) kroxylicious_intended_configuration_info

count(count by (digest) (kroxylicious_applied_configuration_info{job="proxy-tier-b"} and on (instance) kroxylicious_proxy_ready == 1)) > 1
```

The first query is the convergence check, and it also fires on a cordoned instance that still reports an old digest.
The second names the instances whose applied configuration is not the one they were given, and a starting instance, with no applied series yet, does not match.
The third counts only ready instances, so it names the state that matters for a payload transforming filter, two configurations serving at once.
The `instance` and `job` labels come from the scraper, a tier label from the scrape configuration or from `micrometer` through `CommonTagsHook`.

### Severity and fail closed

The discussion asks that an instance running configuration that must not diverge marks itself not ready.
A cluster whose new configuration fails to apply ends `stopped` after the remove half of its replace, so it never serves the old configuration while the instance claims the new one.
The strict verdict of design#PR_READINESS then reports the instance not ready, `kroxylicious_proxy_ready` reads 0, the pod leaves every Service or HAProxy marks the server DOWN, and `GET /configz` shows applied different from intended.
This is the fail closed behaviour the discussion asked for, without a classification flag on filters.

Across instances the dangerous state is the rollout window itself, which the third query makes observable and measurable, and which a payload transforming change avoids instead of watching.
A cordon of design#PR_DRAIN is not enough, because a cordoned instance keeps serving its existing connections and Kafka producers hold them open.
`POST /admin/drain` closes them after the hold and leaves the instance `cordoned` and out of the pool.
On Podman hosts the brokerage posts `/admin/drain` to every host before the first replacement, so every old instance is DOWN in HAProxy and serving nothing, then runs the rolling replacement of design#PR_DRAIN.
Each new container starts `serving` and HAProxy marks it UP once `GET /readyz` answers 200, so only the new configuration serves from the first replacement on, at the price of an interruption clients ride out by reconnecting.
On Kubernetes a `Recreate` strategy would do the same, but the operator sets no strategy, proposal 151 defers Deployment level controls, and design#PR_DRAIN does not enable the administrative routes on operator managed pods.
Until a `strategy` field on the `KafkaProxy` or an operator driven cordon exists, the bank scales the Deployment to zero around the change, which the CRD allows.
The alternative is to gate the producer side change on the third query staying quiet.

### Kubernetes: the bank's tier A

The operator stamps `metadata.revision` with the referent checksum it already puts on the pod template, so the ConfigMap of a `KafkaProxy` named `simple` carries `revision: q3Jv2PaL8mA`, the annotation's value.
The sidecar webhook of [proposal 100](./100-sidecar-injection-webhook.md) stamps the `KroxyliciousSidecarConfig` generation it already records in the pod annotation `sidecar.kroxylicious.io/config-generation`.
Because the webhook enables no `/metrics`, sidecars publish the identity on `GET /configz` only, and pods injected at different generations differ until recreated.
The operator needs no read back: under design#PR_READINESS a pod becomes Ready only once every virtual cluster serves, and a rollout proceeds only past Ready pods, so a completed rollout is convergence and the ConfigMap records what was intended.
A configuration the new pods cannot apply stalls the rollout at the first replacement, which the Deployment reports through `Progressing`.
The old pods keep the old digest and revision, none on the broken configuration ever entered a Service, and the fleet alert stays quiet.
No new `KafkaProxy` condition is defined here: design PR https://github.com/kroxylicious/design/pull/153 adds `Programmed` and [kroxylicious#4906](https://github.com/kroxylicious/kroxylicious/issues/4906) owns `Ready`, where a fact such as "every pod reports the same digest" belongs.
The bank's Prometheus scrapes tier A through the `PodMonitor` of the monitoring guide, and the queries become a `PrometheusRule` with `for` set to the rollout window.

### Podman, Ansible and HAProxy: the brokerage's tier B

The brokerage keeps the proxy configuration in a repository and renders it with an Ansible template, so the commit is the natural revision.
The proxy reads its file once at startup, so a changed file arrives through a new container, after `podman stop -t` lets the old one drain, or through `systemctl restart` of the Quadlet unit.
The rolling replacement of design#PR_DRAIN runs with `serial: 1`, drains, replaces and waits for `GET /readyz` to answer 200, and this proposal adds one task before the next host:

```
- name: Check the applied configuration identity
  ansible.builtin.uri:
    url: "http://{{ inventory_hostname }}:9190/configz"
    return_content: true
  register: configz
  failed_when: "not (configz.content is search('^revision: ' ~ revision ~ '$', multiline=True))"
```

The play checks the revision it stamped, because nothing computes the canonical digest outside the proxy, anchored so that `7f3a9c1` does not pass for `7f3a9c1b`.
A final `run_once` task asserts that every host reported the same `applied` line, the host side form of the first query.
A host that cannot apply the new file exits 1, because startup is all or nothing, so the `until` loop fails the play, the first query fires and the third stays quiet, the other hosts being cordoned on the old digest.
A static target list keeps the fleet alert armed between rollouts and catches a hand edited file from that host's next restart.

### Implementation notes

The canonicaliser is new code next to `ConfigParser`, because the existing mapper never normalises plugin type names: the synthesised type information is visible to Jackson only when deserialising.
It walks the record graph with the `@PluginImplName` and `@PluginImplConfig` annotations the parser already uses, which name the plugin interface of each `type`, nested plugins such as a `kms` included.
A plugin configuration that cannot be serialised, a failure `toYaml` already has, does not stop startup: both digests read `unavailable` and a WARN line says why.
`KafkaProxy.doStartup()` creates the identity holder with the intended digest right after the build info metric, before any bind, sets the applied digest at `STARTED`, and the orchestrator updates both in `commit()`.
By then a bind failure has left the cluster `stopped` through `initializationFailed`, a failed replace keeps the `stopped` entry its remove half left, and a failed add has no registry entry, which counts as non serving.
`ManagementInitializer` gains the holder for the `GET /configz` route beside `/livez`, and `metadata` becomes a record component of `Configuration` that `StaticSectionDiffer` skips.
In the operator the referent checksum is computed before the configuration is generated, not in the Deployment dependent resource, and the webhook's `ProxyConfigGenerator` sets the same component.

### Known limits

Files that plugins read are outside the digest until plugins read them through the runtime, as proposal 083 intends: a password file, key store, trust store or ACL rules file contributes its path and non secret attributes, never its content.
Two instances with the same digest may therefore trust different certificate authorities, the mutual TLS case the discussion raised: a client certificate then fails depending on where the load balancer sends the connection.
On Kubernetes the revision still moves, since the referent checksum covers the Secrets' `resourceVersion`, while on Podman hosts the playbook checks the files themselves.
After `kroxylicious_reconfigure_total{outcome="catastrophic"}` increments, the identities may not describe the instance until the next completed reconfigure, and the caller resubmits.

## Security considerations

The digest is a one way function of a tree without its `PasswordProvider` values, so it reveals nothing beyond equality with a configuration the reader already holds.
In tree plugins carry their secrets as `PasswordProvider` values, the repository's rule.
A third party plugin holding a secret as a plain string puts it in the digest input, and the digest then confirms a guess of it, which the redaction hook under Future work closes.
`metadata.revision` is published verbatim in labels, lines and logs, so no source stamps a secret into it.
The management server has no TLS or authentication today, and one more GET route without secrets or input leaves its exposure unchanged ([proposal 138](./138-kubernetes-network-policies.md)).
This proposal accepts no configuration over the network, and the security model of receiving it is still to be written: design PR 117 says nothing about authentication or trust.
Configuration carries credential references and filter chains that load plugin code, so anyone able to push or substitute it has taken over the proxy.

## Affected/not affected projects

Affected:

- `kroxylicious-runtime`: the `metadata` component and its static diff exclusion, the canonicaliser and digest, the two info metrics, the `GET /configz` route and the log line, with unit tests and an integration test beside `HotReloadIT`.
- `kroxylicious-kubernetes/kroxylicious-operator`: computing the referent checksum before generating the configuration and stamping it as `metadata.revision` under the image rule, with golden files updated.
- `kroxylicious-kubernetes/kroxylicious-admission`: stamping `metadata.revision` with the configuration generation under the same rule.
- `kroxylicious-docs`: the `metadata` key, the metrics, `GET /configz` and the queries in the monitoring chapter, the operator guide's note on the revision and the image rule, and a changelog entry.

Not affected:

- `kroxylicious-api`: the YAML gains one optional key, and no Java API changes.
- `kroxylicious-filters`: the record encryption filter is an example, not a change.
- The CRDs: no new field, the operator derives the revision.
- Existing metrics and routes.

## Compatibility

The change is additive: every existing configuration parses unchanged, runs exactly as today and gains two metrics, one route and one log line.
`metadata` is a new top level key and the parser rejects unknown keys, so a configuration that carries it needs a proxy with this change, including on downgrade.
A stamped configuration on an older proxy image fails at startup, and `KROXYLICIOUS_IMAGE` is a documented way to pin one, so the operator stamps `metadata.revision` only when the operand image is its bundled default or `KROXYLICIOUS_STAMP_REVISION` is `true`.
The webhook, whose image is always set through `KROXYLICIOUS_IMAGE`, stamps only when `KROXYLICIOUS_STAMP_REVISION` is `true`, and the operator guide states the upgrade order: operand image first, then the stamp.
Digests are compared between instances of one version: a release that changes the canonical form changes the digest of an unchanged file, and `kroxylicious_build_info` tells a version upgrade apart from a configuration change.

## Future work

**Push and pull controllers.** Both fit design PR 117 as a `VirtualClusterConfigController`.
A push model, where the proxy hosts an endpoint, is the easier to scope, because distribution is left to the user.
A pull model fetches from a shared source, outbound only and self healing, at the price of eventual consistency bounded by the poll interval, and the control plane the discussion mentions is one.
Whichever is built, its security model is part of its proposal, and both read the identity back to learn what happened.

**Deployment strategy.** A `strategy` on the `KafkaProxy`, so that an operator managed rollout of a payload transforming change can be `Recreate`.

**Plugin redaction hook.** A way for a plugin configuration to mark a plain string field as secret.

**Multi file configuration.** Design PR 96 makes the configuration a set of files: the canonical form covers the merged model, binary resources contribute their generation rather than their bytes, and passwords stay outside.

## Rejected alternatives

### A digest of the file bytes

Rejected because the operator's rendered file and a hand written file for the same configuration differ in the ways listed under Current situation, and a hand written file may carry an `InlinePassword`.

### The operator's referent checksum as the identity

Rejected because it identifies Kubernetes resource versions, not the configuration: identical configurations in two namespaces differ, a recreated Secret changes it, the proxy never sees it, and it means nothing outside Kubernetes.
It is the right revision for operator managed instances, so `metadata.revision` carries it, and for the same reasons it never enters the digest.

### A per filter "must not diverge" flag

Rejected because the proxy cannot act on it locally: the dangerous state exists only across instances, and the instance that would have to mark itself not ready runs the old configuration and cannot learn of a newer one.
A flag could only make an instance refuse a configuration it could not apply, which the readiness verdict already does, and the window still has to be avoided or gated.

### Instances comparing themselves with each other

Rejected because proxy instances are independent processes that do not know about each other, as the project README states, and because the discussion frames availability across failure domains where no instance can reach another.
