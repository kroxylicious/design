# 160 - Configuration identity

Someone who manages an estate of proxy instances cannot tell which configuration each instance is running, so cannot detect that one of them has diverged or confirm that a change has reached them all.
This proposal adds one primitive: each instance reports an identity of the configuration it is running, made of a keyed digest of its content and the revision its producer stamped on it.
Comparing the identities of a tier, the instances meant to run one configuration, detects divergence and confirms convergence.
The primitive stands alone: it depends on no readiness signal, no drain and no dynamic reload.
It composes with the two other proposals answering [kroxylicious#4705](https://github.com/kroxylicious/kroxylicious/issues/4705), readiness and health signalling ([design#158](https://github.com/kroxylicious/design/pull/158)) and controlled drain and shutdown ([design#159](https://github.com/kroxylicious/design/pull/159)).

## Current situation

Nothing identifies the configuration a proxy instance has applied, as opposed to the one defined for it, whatever the platform.
`kroxylicious_build_info` identifies the binary, and no metric, log line or endpoint does the same for the configuration.

The Kubernetes operator writes a checksum into the pod template annotation `kroxylicious.io/referent-checksum`, a CRC-32 over the versions of the virtual clusters attached to a `KafkaProxy` and of the resources they refer to, so that a change in any of them rolls the pods.
That detects a change and triggers a rollout, which is not identity: it does not describe the configuration a proxy runs, the proxy never sees it, and it has no meaning outside Kubernetes.
One checksum can even stand for two configurations, because it leaves out the `KafkaProxy` resource itself: a change to its `spec.network` changes the rendered configuration and not the checksum.

## Motivation

For any given proxy instance, the configuration that has been applied is unknown, applied as opposed to defined.

For traffic management configuration, such as an advertised address pattern or a connect timeout, instances that disagree for a while are an eventually consistent system, because Kafka clients retry and reconnect on their own.
For configuration that transforms payloads it is a correctness problem.
Suppose a tier gains the `RecordEncryption` filter and one instance still runs the previous configuration.
A record produced through that instance lands in the topic as plaintext, and the same record through any other instance is encrypted.
On fetch the filter passes a record without an encryption wrapper through unchanged, so the plaintext is served silently and nothing self heals.

The identity detects that state and makes it observable.
It does not prevent it: it bounds how long a divergence stays unnoticed.

## Proposal

### Scope

The proxy exposes an identity of the configuration each instance is running, so that divergence can be detected across an estate.
The transport that brings a configuration to an instance, by push or by pull, is not covered and belongs under the SPI of design PR https://github.com/kroxylicious/design/pull/117.

### The identity

The identity has two parts: the digest identifies the content, and the revision identifies the delivery.

An instance loads its configuration once, at startup, and the identity is computed then, not on read.
It names the configuration the instance loaded, and does not say whether all of it is served.
Today the difference is marginal, because startup fails as a whole when a virtual cluster cannot be brought up: the known exception is a gateway the proxy skips, with a warning, while its OpenShift Route has no host.

### Digest

The digest is computed over a canonical form of the parsed `Configuration`, not over the bytes of a file.

- Layout, comments and the order of keys do not matter.
- Two spellings of one value are one value, such as `120s` and `2m`, or the short name and the class name of a plugin.
- The order of entries the proxy identifies by name, such as virtual clusters, filter definitions and the routes of a router, does not matter, and the order of a filter chain does, because it is semantic.
- An absent value stays distinct from an empty one where the proxy reads them differently: a virtual cluster without `filters` takes the default filters, and one with an empty list has none.
- No default is applied, so `drainTimeout: 10s` differs from an absent `drainTimeout`.
- Every `PasswordProvider` value is excluded: an inline password becomes a fixed marker, and a file based one contributes its path and not the content of the file.
- `metadata` is excluded, so a revision never changes a digest.

The digest is a function of the configuration, the proxy version, the plugins the proxy loads and the secret key introduced under Protecting the digest, and nothing else from the environment of the instance enters it.
The exact bytes of the canonical form are an implementation matter.
A plugin configuration that cannot be serialised does not stop the proxy: the digest reads `unavailable` and a WARN line says why.

### Revision

The revision is a string chosen by whoever produces the configuration, carried as `metadata.revision` under a new top level key.
Paired with the digest it turns "the digests differ" into "which generation each instance is on", which points at a delivery or trigger failure and not only at an inconsistency.
It is also what a producer compares with what it sent, because only the proxy can compute the digest.
Every configuration therefore has one, at three levels of requirement.

- It must be present and comparable for equality, because the diagnosis rests on that.
  A configuration without `metadata.revision` is given the fixed value `UNKNOWN`.
- It should be meaningful and traceable to its source, such as a commit id, a Kubernetes `metadata.generation`, a build id or a timestamp, in preference to an opaque random identifier.
- It may be ordered where a deployment has a single monotonic source, which adds "which is latest".
  No ordered format is required, because ordering needs one producer and does not compose across independent ones.

The revision is one line of at most 253 characters, is published verbatim and is ignored by every other part of the proxy.

### Protecting the digest

A plain hash of the canonical form would be a confirmation oracle.
Most of a configuration is low entropy, host names, addresses, ports, user names, cluster and tenant names, so someone who knows most of it can fix the known fields and try values for an unknown one until the hash matches.
Removing the secret values does not prevent that, because the remaining fields can be guessed too.
The identity is published on the management port, which has no authentication and is reachable by whatever probes and scrapes it, and in the log.
Two protections are possible, and the choice between them is put to review.

**A keyed digest.** The digest is an HMAC of the canonical form under a secret key shared by the instances of a tier.
Without the key a guess cannot be confirmed, and instances that share the key still compare by equality, which a per instance salt would break.
The cost is one more secret per tier to generate, distribute and rotate, and a digest that compares only among holders of the same key.

**An authenticated surface.** The digest stays a plain hash and is published only where its readers are authenticated.
The management port cannot authenticate its readers today, so until a proposal adds authentication the digest appears in the log line alone and `GET /metrics` carries only the revision.
The cost is that content cannot be compared with a metrics query until then, and that authentication protects the first hop only: a plain digest remains an oracle for whoever reads the logs or the stored series.

This proposal prefers the keyed digest, because the comparison stays on the metrics pipeline wherever `/metrics` is served, and because a reader without the key learns from the published value only which instances agree and when a configuration changes, wherever metrics and logs travel.
The rest of the text is written for it, and the two are not exclusive.

The digest is `hmac-sha384:` followed by the lower case hexadecimal HMAC-SHA-384 of the canonical form.
The key is read once, when the instance starts, from a file named in the configuration:

```yaml
metadata:
  revision: 7f3a9c1
  digestKeyFile: /opt/kroxylicious/identity/digest.key
```

The key is the first line of the file without its line ending, taken as text and not decoded: at least 64 characters from a cryptographic random generator, for example the output of `openssl rand -base64 48`.
The proxy refuses a key file that its group or others can read or write, the check the SCRAM credential store applies to its own file, and accepts a group readable one only where the variable that relaxes that check is set, as the operator sets it for the Secrets it mounts.

Without a key, or with one that is too short, cannot be read or is refused, the digest reads `unavailable`, the log says why, and the revision alone identifies the configuration.
A new key gives every configuration a new digest, so a rotation is rolled out like a configuration change and under a new revision, and the tier shows two digests until the last instance has the new key.

### Exposure

`kroxylicious_configuration_info{digest,revision}` is a gauge fixed at 1 with its values in labels, like `kroxylicious_build_info{version,commit_id}`.
Exactly one series exists per instance, so a change of identity replaces the series.
The proxy also logs one INFO line with the same two values when it computes the identity.
No endpoint is added.
Where nothing scrapes an instance, the series can be read directly with a `GET /metrics` on its management port.

### Detecting divergence

Divergence is more than one digest among the instances of a tier that run the same proxy version, for longer than a rollout takes.

```
count by (tier, version) (
  count by (tier, version, digest) (
    kroxylicious_configuration_info
    * on (job, instance) group_left (version)
    kroxylicious_build_info
  )
) > 1
```

`tier` is a label that tells tiers apart, set in the scrape configuration or through the existing `micrometer` `CommonTagsHook`, and `job` and `instance` come from the scraper.
Without it the query compares every scraped instance of a version as one tier.
The join with `kroxylicious_build_info` scopes the comparison to a proxy version, because the canonical form may change between releases and a tier that is being upgraded would otherwise read as divergent.
The same count over `revision` in place of `digest` compares deliveries and needs no join, because a revision does not depend on the proxy version, so it also covers a tier without a key and a tier left on two versions.

A silent query is not convergence, because an instance that is not scraped or that predates this change does not show in it.
Convergence is confirmed when every instance of the tier reports the expected revision and the same digest.

Where the instances of a tier and a version differ, the pair says how.

- Different digests, different revisions: a delivery or a trigger failed, or a rollout is still running.
- Different digests, same revision: one revision has two contents or two keys, because a file was altered after it was stamped, an instance holds another key or none, or the configuration was rendered again under the same revision, as in the `spec.network` case of Current situation.
- Same digest, different revisions: one content was delivered twice, and whatever changed, if anything did, is outside the digest, such as a password or a file the configuration points at.

`unavailable` and `UNKNOWN` identify nothing.
One instance that reports `unavailable` among peers that report a digest counts as different, which is the safe reading.
Instances that all report one of these values match each other on that part without having been compared, so a tier that is meant to publish both also alerts on `digest="unavailable"`, on `revision="UNKNOWN"` and on a failed scrape.

### Configuration and environment

The identity covers the declared configuration, not the environment it runs in.
"Read this trust store" and "allow this cipher suite" are configuration.
The content of the trust store, and whether the JVM supports the cipher suite, are environment.
The line is deliberate and runs between configuration fragments and referenced resources.
The fragments of a configuration split over several files, as design PR https://github.com/kroxylicious/design/pull/96 proposes, are configuration and belong in the identity.
A key store, trust store, password file or ACL rules file the configuration points at is a referenced resource: it contributes its path and stays out.
An environment difference that matters shows on another axis: a wrong trust store fails the handshake, which the connection error counters and the log already report.
A value that differs per host, such as a bind address, is declared configuration and gives every host its own digest.
The instances of a tier are therefore given identical files, and a restriction of the management port that differs per host is made outside them, by a published address or a firewall.

### What changes in the operator and the webhook

- The operator stamps `metadata.revision` with the referent checksum, the value it writes on the pod template, which it must now compute before it renders the configuration.
- The admission webhook stamps `metadata.revision` with the generation of the `KroxyliciousSidecarConfig`, which it already records in the pod annotation `sidecar.kroxylicious.io/config-generation`.
- Both write `metadata` only under the image rule set out under Upgrading.
- With the keyed digest, the `KafkaProxy` gains an optional reference to a Secret in its namespace that holds the key and that the user creates.
  The operator mounts it as an optional volume, read only and with a file mode the permission check accepts, writes its path into `metadata.digestKeyFile` and adds the Secret to the referent checksum, so a new key rolls the pods under a new revision.
  A missing Secret leaves the pods without a digest and does not keep them from starting, and the operator needs no new permission, because it only reads Secrets.
- A sidecar gets no key in this proposal and serves no `/metrics`, so it reports the revision alone, in its log line.
- No `KafkaProxy` condition is added: whether every pod reports one identity belongs with the meaning of `Ready`, which design PR https://github.com/kroxylicious/design/pull/153 leaves to a separate proposal.

Outside Kubernetes no component changes: whoever produces the configuration file stamps the revision and supplies the key file.

### Composes with

**Readiness.** The verdict of design#158 says whether an instance serves every virtual cluster of the configuration its identity names.
Adding `and on (job, instance) kroxylicious_proxy_ready == 1` after the join restricts the query to ready instances, the case of two configurations serving at once.

**Drain.** A rolling replacement under design#159 reads the identity of a new instance back before it moves to the next one.

**Dynamic reload.** [Proposal 083](./083-hot-reload-feature.md) added `KafkaProxy.reconfigure()`, which nothing in the shipped binary calls.
Once something calls it, the identity names the last configuration the instance accepted and moves when a reconfigure is committed.
A reconfigure can leave a virtual cluster failed: the identity still names the configuration the instance is attempting.
An instance whose digest matches its peers and that is not ready has not finished applying the configuration or has been taken out of service, and one whose digest differs runs something else.
`metadata.revision` is carried and not compared, which requires exempting it from proposal 083's rejection of out of scope changes: a reconfigure that differs only in the revision applies nothing and the identity takes the new revision.
`metadata.digestKeyFile` is not exempted: a reconfigure that names another key file is rejected.

**Configuration controller.** Design PR 117 would split the configuration into a process part, read once at startup, and a virtual cluster part that a controller delivers as a snapshot.
The digest covers both, the key file sits in the process part, and the revision has to travel with the snapshot to move with each delivery.

**Configuration rework.** Design PR 96 would add `version` at the top level of `proxy.yaml`, where `metadata` sits beside it, and give each plugin instance a file of its own.
It would also bring binary resources such as key stores, and their passwords, into the configuration snapshot, with a generation number for each plugin instance.
Binary resources, passwords and generation numbers stay outside the digest: two equivalent key stores can differ byte for byte, and a generation taken from a file modification time does not compare between hosts.

## Security considerations

Three measures protect the identity, and they do not cover the same ground.
Leaving out every `PasswordProvider` value covers the passwords the configuration declares as such, whoever holds the key.
The key keeps a reader without it from confirming a guess about any other field, on the port and in stored copies.
Restricting the port at the network, which design#158 leaves to whoever deploys the proxy, covers the port only: past it the key is the only barrier this proposal adds, so the stores of metrics and logs keep their own access control.

Whoever holds the key can still confirm guesses, about every digest published under it, past ones included.
A key is therefore shared by one tier only, used for nothing else, never logged, given to no one who cannot already read the configuration, and rotated when a holder leaves or is compromised.
The permission check only catches a key file left open on its host: it does not see the other holders, who on Kubernetes are every reader of the Secret, the operator included.
The identity is what an instance says of itself: it detects drift and failed deliveries, and it proves nothing against whoever controls an instance, who can publish the digest of its peers.

A credential that differs between instances in a way that matters fails in operation and shows in readiness and in the connection metrics, so the identity does not need to carry secrets to catch it.
`metadata.revision` is published verbatim in labels and logs, under no key, so no producer stamps a secret into it, nor a plain hash of the configuration, which would be the oracle again.
A third party plugin that holds a secret as a plain string puts it into the digest input, where the key is its only protection until the redaction hook under Future work lets the plugin take it out.
This proposal accepts no configuration over the network, and the security model of receiving one belongs to the transport.

## Affected/not affected projects

Affected:

- `kroxylicious-runtime`: the `metadata` key, the canonical form and the keyed digest, the info metric and the log line.
- `kroxylicious-kubernetes/kroxylicious-kubernetes-api`: with the keyed digest, one optional field on the `KafkaProxy` custom resource that names the Secret holding the key.
- `kroxylicious-kubernetes/kroxylicious-operator`: stamping the revision under the image rule, and with the keyed digest the mount of the key, its watch and its place in the referent checksum.
- `kroxylicious-kubernetes/kroxylicious-admission`: stamping the revision under the same rule.
- `kroxylicious-docs`: the `metadata` key, the metric and the query in the monitoring chapter with a tier label in its scrape examples, the upgrade order, and a changelog entry.

Not affected:

- `kroxylicious-api`: no Java API changes.
- `kroxylicious-filters`.
- Existing metrics and routes.

## Compatibility

### Upgrading

An existing configuration parses unchanged and runs as before, with the revision `UNKNOWN` and, without a key, the digest `unavailable`.
`metadata` is a new top level key and the parser rejects unknown keys, so a proxy that predates this change fails at startup on a configuration that carries it, including after a downgrade.
The operator and the webhook therefore write `metadata` under the same image rule as design#158: with an overridden proxy image, no `metadata`, a warning, and an explicit setting to opt in.
The old and the new pods of a rollout share one ConfigMap, so a pod of the previous image that starts during the rollout that brings this change reads the stamped configuration and fails until the rollout replaces it.
Outside Kubernetes the same order applies by hand: upgrade the instances, then stamp the configuration, and remove `metadata` again before a downgrade.

### Mixed versions

The change is additive: an upgraded instance gains one metric and one log line, and an older one does not emit them.

## Future work

**Safe rollout across a tier.** Rolling a configuration change through a tier without a window in which two configurations serve is the same problem whatever triggers it, and deserves its own proposal, which would build on the identity.

**Authenticating the management port.** It would add a layer in front of the identity, and design#159 lists it for its administrative routes.

**Plugin redaction hook.** A way for a plugin configuration to mark a plain string field as secret, so that it leaves the canonical form as a `PasswordProvider` value does.

## Rejected alternatives

### Two identities, intended and applied

An earlier draft reported two digests, one for the configuration an instance was given and one for that configuration minus the virtual clusters that failed to apply.
Rejected because the second folds the success of an apply into the identity: an instance with a failed cluster would report a digest that differs from its peers, and a divergence query would fire on what is an apply failure, which readiness already reports.

### A post quantum signature as the digest

[Proposal 144](./144-pqc-support.md) brings post quantum key exchange and certificates to TLS, so a post quantum signature of the canonical form was considered.
Rejected because a signature is verifiable by anyone who holds the public key, which is the confirmation oracle again, and because signing is randomised by default, so equal configurations would not compare equal.
A keyed hash is symmetric: a quantum search for its key is at best quadratically faster, so a key of 256 bits or more keeps a wide margin.

### A digest of the effective model

Deriving the canonical form from the model the proxy builds from its configuration, with defaults applied, would also tell apart two instances that interpret one input differently.
That holds only if the model is a pure function of the input and the version, and it is not: building it reads key stores and trust stores, takes TLS defaults from the JDK and runs plugin initialisation, and it changes when a watched TLS file changes.
The digest therefore follows the declared configuration.

### The operator's referent checksum as the identity

Rejected because it detects a change and triggers a rollout, as Current situation describes: identical configurations in two namespaces have different checksums, and a recreated Secret changes it.
It is what triggers the rollout of operator managed instances, so `metadata.revision` carries it.

### An endpoint for the identity

An earlier draft added `GET /configz`.
Rejected for the reason design#158 gives against putting detail on its endpoint: nothing that routes traffic reads a body, and the metric already has a consumer.

### Instances comparing themselves with each other

Rejected because proxy instances are independent processes that do not know about each other, as the project README states, and an estate can span failure domains where no instance can reach another.
