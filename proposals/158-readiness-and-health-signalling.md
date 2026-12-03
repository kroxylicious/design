# 158 - Readiness and health signalling

Today the proxy's only health signal is `GET /livez`, which answers 200 from the management bind until the management event loops shut down after the drain.
A probe on it cannot tell a starting, draining or broken instance from a serving one.
This proposal adds a readiness verdict computed from the lifecycle state machines, failing closed, as the status code of `GET /readyz` and as the metric `kroxylicious_proxy_ready`, and keeps the detail behind the verdict on metrics.
It lists the health facts the proxy exports and the gaps, adds the instance state and a failed upstream connection counter, and moves the Kubernetes readiness probes to `/readyz`.
It is one of three proposals answering the discussion on [kroxylicious#4705](https://github.com/kroxylicious/kroxylicious/issues/4705): the controlled drain ([design#159](https://github.com/kroxylicious/design/pull/159)) adds the instance states readiness needs while an instance is replaced, and the configuration identity ([design#160](https://github.com/kroxylicious/design/pull/160)) names the configuration an instance runs, while this verdict says whether the instance serves every virtual cluster of it.

## Current situation

The management HTTP server is optional: `management.bindAddress` defaults to `0.0.0.0`, `management.port` to `9190`, and `endpoints.prometheus: {}` enables `GET /metrics`.
`ManagementInitializer` registers two routes: `/livez`, undocumented, answering 200 `OK` without consulting any state, and `/metrics` when configured.
`RoutingHttpServer` serves GET only, matches paths exactly, answers 500 when a handler throws, and has neither TLS nor authentication.

Startup is all or nothing: `KafkaProxy.doStartup()` creates the meter registries, issues the management bind, binds every gateway, waits for all, then marks every cluster `serving` and the proxy `STARTED`.
If any bind fails, every cluster is marked failed and `startup()` fails.
A startup failure exits 1 whatever its cause ([proposal 098](./098-kafkaproxy-threading-and-lifecycle.md) requires a non zero status, and an invalid command line exits 2), and under the operator the pod's termination message carries the last log lines.
`doShutdown()` unbinds every gateway port, drains every serving cluster, then shuts the Netty event loops down, management included, and `/livez` answers 200 throughout.

The [proposal 016](./016-virtual-cluster-lifecycle.md) lifecycle is implemented per virtual cluster: states `initializing`, `serving`, `draining`, `failed`, `stopped`, and the three metrics in the gap analysis below.
The gauge is registered on a cluster's first transition, so `state="initializing"` never reads 1.
`VirtualClusterRegistry.initializationFailed()` moves a cluster to `failed` and at once to `stopped` in one task, so the documented `state="failed"` alert is never scraped.

The proxy's own `LifecycleState` (`NEW`, `STARTING`, `STARTED`, `STOPPING`, `STOPPED`) has no metric.
Hot reload ([proposal 083](./083-hot-reload-feature.md)) replaces a modified cluster by removing and re-adding it, and one whose new configuration fails ends `stopped` while the others keep serving.
`ConfigurationReloadOrchestrator` records the submitted configuration as current regardless, exposes no accessor for it, and never retries that cluster until its section changes.
Nothing in the shipped binary calls `reconfigure()`: the controllers that would are proposed in https://github.com/kroxylicious/design/pull/117, and the operator rolls pods instead.

`kroxylicious_proxy_to_server_connections_total{virtual_cluster,node_id}` counts upstream attempts, and `kroxylicious_proxy_to_server_errors_total{virtual_cluster,node_id}` is incremented in `ServerConnectionStateMachine.onServerException()` for a failed connect, a TLS failure or any exception on an established channel, with no `cause` label.
[Proposal 154](./154-tls-connection-metrics.md) deprecates the attempts counter in favour of a counter of opened connections labelled by target cluster and negotiated TLS parameters, and leaves failed connections to a follow-up proposal.
The proxy connects upstream only when a client connects, has no active probe and does not retry or fail over ([proposal 137](./137-configurable-upstream-connect-timeout.md)), so an idle instance shows no upstream fact.
`VirtualClusterModel` reloads each gateway's TLS files when they change, and a failed reload keeps the previous context with a WARN and no metric.

The operator's Deployment points both probes (readiness `periodSeconds` 1, `failureThreshold` 3) at `GET /livez` on the `management` port, and every generated `Service` selects every pod.
The sidecar webhook (`PodMutator`) injects startup, liveness and readiness probes that all read `/livez`.
The operator never reads pods or scrapes the proxy, writes `KafkaProxy` `Ready=True` on every successful reconcile, and https://github.com/kroxylicious/design/pull/153 proposes `Programmed` while leaving `Ready` to [kroxylicious#4906](https://github.com/kroxylicious/kroxylicious/issues/4906).

Outside Kubernetes there is no health guidance: the `compose/` example at the repository root has no `healthcheck`, and the ubi9-micro image ([proposal 149](./149-use-ubi9-micro-as-base-image.md)) has no `curl`.
The PROXY protocol documentation advises "a health check mechanism that does not connect to the gateway ports", and [proposal 147](./147-per-gateway-proxy-protocol.md) names the management endpoint without saying what to call there.

## Motivation

The risk is a naive liveness check that stays green while the proxy cannot serve.
Today that holds while gateways bind, during the shutdown drain, and after a hot reload that failed for one virtual cluster.
In each window the pod stays Ready and an HAProxy check on `/livez` keeps the server UP.
The discussion asked for a signal distinguishing starting, ready, degraded and dead, and that a failing instance not be trusted to report its own health.
Liveness is therefore read by absence, and the finer states are self reported from the state machines that gate traffic, failing closed.
Because the routing decision may be made in another failure domain, the verdict exists as a status code and as a metric computed from one rule.

## Proposal

### Scope

This proposal guards against that risk, not against silent failure, where an instance believes it is healthy while every request through it fails.
No signal the instance emits can catch that, and external active checking with a synthetic Kafka client is a different proposal.
Cross site routing and global load balancing belong to the external layer, and there is no single `degraded` verdict: the proxy reports facts, the consumer aggregates.
The issue's four states map as follows: starting is 503, ready is 200, degraded is the set of facts below, and dead is no answer, with the reason in the exit status and the last log lines.
Kubernetes, Podman, systemd, HAProxy and Ansible behaviour is described as their documentation states it (Kubernetes "Pod Lifecycle", "Sidecar Containers" and "Deployments", podman-run(1), podman-systemd.unit(5), the HAProxy Configuration Manual), not verified here.

### Surfaces and their consumers

Each surface has one kind of consumer.
Whatever routes traffic and can reach the instance reads a status code and never a body: the kubelet, a load balancer health check, a Podman health check.
People, alerts and collation across sites read metrics, which Prometheus and Alertmanager already consume and keep the history of.
So the status code of `GET /readyz` carries the verdict, and the reasons behind it are metrics.
Routing never depends on the metrics pipeline: losing the scraper changes what people see, not where traffic goes.

### Endpoints

Both paths live on the existing management server, GET only, with no new configuration key.
`GET /livez` is unchanged, and liveness is never derived from serving state: a cluster `stopped` by a bad configuration needs a corrected configuration, not a restart.

`GET /readyz` answers 200 when the instance is ready and 503 otherwise, and that status code is the whole contract.
The verdict is computed on every request from the proxy and virtual cluster lifecycles, never from a flag set on a happy path.
A 500 from `RoutingHttpServer` or no answer at all reads as not ready too: the signal fails closed.

The response body is a diagnostic for a person with `curl` on a host that is not scraped, not a contract, and nothing should parse it.
It is `ready`, or `not ready` followed by one instance level reason: `proxy: starting`, `proxy: stopping`, `virtual clusters: not all serving`, or one of the drain proposal's two states.
It names no virtual cluster, counts none and carries no failure detail, so it says nothing about what the instance fronts.
Which cluster, and why, is read from the metrics and the logs.

### The readiness verdict

An instance is ready when all of the following hold:

- the proxy has finished starting, which after an all or nothing startup means the management port and every gateway are bound,
- the instance is not cordoned, draining or stopping, the first two being the drain proposal's states, and
- every configured virtual cluster is serving.

On its own this proposal reports `stopping` from the `shutdown()` call until the management server goes, so the 503 is observable through the whole drain.
Once the drain proposal lands, `draining` covers its hold, the unbind and the drain, and `stopping` the Netty shutdown and registry close, so the not ready span does not change.

The configured virtual clusters are those of the last configuration the instance accepted, the one the identity proposal reports.
When that set changes at runtime, a cluster being removed or replaced counts as not serving until the change is committed, a newly added one counts only once committed, and a removed one no longer counts.
Upstream reachability, error rates and throughput never enter the verdict.

The third condition is strict.
Pod readiness is binary and pod wide, so an instance level rule has to be chosen, and the strict one never claims readiness for a cluster that is not serving.
The cost is blast radius: one cluster that cannot serve takes the instance out for the clusters that could, and a replaced cluster takes it out for its drain and restart.
The identity proposal composes with the strict rule: an instance that does not serve every virtual cluster of the configuration it reports is not ready, which is what makes a partially applied configuration visible.
Looser thresholds are discussed under Rejected alternatives.

Computing the verdict needs two things the runtime does not offer today: the management server must be able to read the proxy and virtual cluster lifecycles, and the reload orchestrator must expose the configuration it last committed, which it keeps private.

### Gap analysis

There is no `degraded` verdict: the proxy exports facts and the consumer aggregates them under its own policy.
The table sets the facts the discussion lists against what the proxy exports today.

| Fact | Today | Status |
|---|---|---|
| Virtual cluster lifecycle state | `kroxylicious_virtual_cluster_state{virtual_cluster,state}` (proposal 016) | Exists, registered at startup by this proposal |
| Lifecycle failure history | `kroxylicious_virtual_cluster_transitions_total{virtual_cluster,from,to}`, `kroxylicious_virtual_cluster_state_duration_seconds{virtual_cluster,state}` (proposal 016) | Exists: `from="failed",to="stopped"` traces a failure |
| Gateway bound | none | Not exported separately: a started instance has every gateway bound |
| Gateway TLS material reload | none | Missing, see Future work |
| Upstream connection failures | `kroxylicious_proxy_to_server_errors_total{virtual_cluster,node_id}`, without a stage or a cause | Partial: new, see New metrics |
| Reconfigure outcome | `kroxylicious_reconfigure_total{outcome}`, `kroxylicious_reconfigure_clusters_affected_total{operation,outcome}`, `kroxylicious_reconfigure_duration_seconds` (proposal 083) | Exists |
| Instance lifecycle state | none (asked for by proposal 098) | Missing: new, see New metrics |
| Instance readiness verdict | none | Missing: new, see New metrics |

A failed TLS reload, the mutual TLS side of the discussion, leaves the instance serving the previous material: the verdict ignores it, since the instance still serves, but the consumer needs to see it.
Throughput, latency and per connection health are judgements against a baseline the proxy does not hold.
The startup duration proposal 098 asked for is already recorded by `kroxylicious_virtual_cluster_state_duration_seconds{state="initializing"}`.

### New metrics

| Metric | Type | Labels | Description |
|---|---|---|---|
| `kroxylicious_proxy_state` | StateSet gauge | `state` | 1 for the current state, 0 otherwise: `starting`, `serving`, `stopping`, plus the drain proposal's `cordoned` and `draining` |
| `kroxylicious_proxy_ready` | Gauge, 0 or 1 | none | The readiness verdict, evaluated at scrape time by the function that answers `/readyz` |
| `kroxylicious_proxy_to_server_failed_connections_total` | Counter | `virtual_cluster`, `target_cluster`, `stage`, `tls_protocol`, `tls_ciphersuite`, `tls_named_group` | Upstream connections that failed before they were established, by the stage that failed: `connect` or `tls_handshake` |

The two instance metrics do not duplicate each other: `kroxylicious_proxy_state` is the instance's own lifecycle, and ready means `state="serving"` and every configured virtual cluster serving.
An instance can therefore read `serving` and not ready once a cluster stops while the others serve.
In the shipped binary the two always agree, because startup is all or nothing and nothing changes the set of clusters at runtime, so the distinct value of `kroxylicious_proxy_ready` is forward looking.
It exists so that there is one authoritative verdict, identical to the probe's, and nobody re-derives the rule in PromQL and lets it drift from `/readyz`.

`kroxylicious_proxy_state` is the gauge proposal 098 asked for, with `started` renamed `serving` to match the cluster vocabulary.
There is no `stopped`: the management server and the meter registries close before the proxy reaches it, so a stopped instance reads as absent, like a dead one.
Both instance series and every configured cluster's `kroxylicious_virtual_cluster_state` series are registered at startup, before any bind, so `starting` and `initializing` are observable.

The failed connection counter is the follow-up proposal 154 leaves open, for the proxy to server direction, and takes the label shape of its `kroxylicious_proxy_to_server_opened_connections_total` plus `stage`.
`target_cluster` replaces `node_id` as it does there, and failures per broker stay visible on the unchanged `kroxylicious_proxy_to_server_errors_total`.
The `tls_*` labels are empty at both stages, since the parameters are only known once a handshake completes, and are carried so that a later stage can report them, since `MeterRegistries` rejects an existing name with a different label set.
`stage` has the two values the proxy can tell apart on every transport.
`connect` covers name resolution, timeouts and refusals alike, since refused, unreachable and no route are not distinct exception types everywhere, and the finer cause stays in the log line.
The counter moves only when client traffic drives connections, and if a wider follow-up to proposal 154 defines it first, this proposal adopts that definition unchanged.

### Kubernetes

The operator moves the readiness probe of the `proxy` container to `GET /readyz`, keeps its timings (`periodSeconds` 1, `failureThreshold` 3), and leaves the liveness probe on `/livez`.
The kubelet treats a status outside 200 to 399 as failed and removes the pod from `Service` endpoints without restarting it.
So a pod joins the `Services` only once every gateway is bound and every cluster serves, and leaves after three failures a second apart.

The sidecar webhook moves its readiness and startup probes to `/readyz` and keeps liveness on `/livez`, so an application pod becomes Ready only once its sidecar serves the bootstrap address it injects, as intended.
The startup probe honours `starting`, and for a native sidecar it also gates the start of the application containers.
Both move the probe only for a proxy image known to serve `/readyz` (see Upgrading).
The `KafkaProxy` `Ready` condition is not redefined here: design PR 153 adds `Programmed` and leaves `Ready` to kroxylicious#4906.

### Load balancers and Podman hosts

Podman has a health check but no readiness concept: liveness lives in Podman and systemd, readiness in HAProxy.
Each Kubernetes mechanism has a counterpart:

| Kubernetes | Proxy signal | Podman host |
|---|---|---|
| `livenessProbe`, the kubelet restarts the container | `GET /livez` | Podman health check (`--health-cmd` or Quadlet `HealthCmd=`) with `--health-on-failure=kill` or `HealthOnFailure=kill`, so that systemd `Restart=` owns the restart (podman-run(1)) |
| `startupProbe` | `GET /readyz` 503, then 200 | Podman startup health check (`--health-startup-cmd` or `HealthStartupCmd=`) with `Notify=healthy`, so systemd reports the unit started once it passes |
| `readinessProbe`, `Service` endpoints follow it | `GET /readyz`, `kroxylicious_proxy_ready` | HAProxy `option httpchk` on the management port |
| `PodMonitor` | `GET /metrics` | static Prometheus targets on the management port |
| Deployment rolling update gated on readiness | `/readyz` 200 on the new instance before the next is replaced | Ansible play with `serial: 1` waiting for `/readyz` 200 on each host (drain proposal) |

The image has no HTTP client, so the distribution and the image gain `bin/kroxylicious-probe.sh <path>`, which issues `GET <path>` to the local management port and fails unless the status is 200.
It uses the bash the start scripts already need and its `/dev/tcp` redirection, a Red Hat build time feature to confirm during implementation, with a probe binary as the fallback, a package that proposal 149 shrank the image to avoid.
The management port is published on the host's operations address only (`PublishPort=10.0.1.11:9190:9190`), so HAProxy and Prometheus reach it and clients of the published Kafka address do not.
HAProxy checks the management port, never a gateway port (see Rejected alternatives):

```
backend kafka
    mode tcp
    option httpchk GET /readyz
    http-check expect status 200
    default-server check port 9190 inter 2s fall 2 rise 2
    server b1 10.0.1.11:9292
    server b2 10.0.1.12:9292
    server b3 10.0.1.13:9292
```

HAProxy marks a server DOWN after `fall` failed checks `inter` apart, so at least `fall` times `inter` plus the time to answer is the latency the drain proposal's hold covers.

### Collation per failure domain

Readiness is computed and consumed inside one failure domain.
Each domain's collator sees only its own instances, the verdict in one domain never depends on another's, and no proxy to proxy signalling exists or is needed.
That is what collating on metrics buys: every domain reads the same signals from its own scraper, and nothing has to cross the boundary between them.

For example, a bank runs the applications and a proxy tier (tier A) on Kubernetes, and a brokerage runs the Kafka brokers and a proxy tier (tier B) on Podman hosts behind HAProxy, at the address tier A targets.
Neither can reach the other's platform, management ports or Prometheus.
Tier A cannot become not ready because tier B is unhealthy, since upstream facts never enter the verdict, and the bank learns nothing about what stands behind that address beyond its own upstream facts.

Each side runs the same queries against its own scraper, with a tier label from the scrape configuration or the existing `micrometer` `CommonTagsHook`.
`max_over_time(kroxylicious_proxy_ready[5m]) == 0` finds an instance that has not been ready for five minutes, and the two StateSets say why.
`sum by (tier) (kroxylicious_proxy_ready) < 2` finds a tier that has lost its redundancy, the condition to alert on when the tier is sized to lose one instance.

## Security considerations

The management port is an operations interface: the kubelet, a load balancer's health check and the metrics scraper reach it, and nothing else should.
It is plain HTTP without authentication, which this proposal leaves as it is, so restricting who can reach it is the first layer of defence.
That means `management.bindAddress` or an address published on the operations network only, a host firewall on Podman hosts, and a `NetworkPolicy` such as [proposal 138](./138-kubernetes-network-policies.md) provides once implemented.
The design does not rest on that layer alone.
`GET /readyz` discloses whether the instance is ready, and its diagnostic body adds one instance level reason from a closed list: no virtual cluster name, no count, no configuration value and no failure detail.
The route is read only and takes no input, so a caller who reaches the port learns the instance's state and can change nothing.
Names appear only on `GET /metrics`, which already carries virtual cluster names and gains target cluster names with the new counter.
A hand written configuration opts into that endpoint and the operator always enables it, and whoever reaches the port for the probe can read it too, so the two share one trust boundary.
Separating them, or authenticating the port, is left to a hardening proposal.
The probe script talks only to the local management port.

## Affected/not affected projects

Affected:

- `kroxylicious-runtime`: the `/readyz` route and verdict, the three new metrics, the startup registration of the lifecycle series, read access to the proxy and virtual cluster lifecycles for the management server, and the committed configuration exposed by the reload orchestrator, with tests.
- `kroxylicious-app`: `bin/kroxylicious-probe.sh` in the binary distribution and the image.
- The `compose/` example at the repository root: a `healthcheck` for the proxy service.
- `kroxylicious-kubernetes/kroxylicious-operator`: the readiness probe path in `ProxyDeploymentDependentResource` and the image rule of Upgrading, with unit tests and golden files.
- `kroxylicious-kubernetes/kroxylicious-admission`: the startup and readiness probe paths in `PodMutator`, under the same rule.
- `kroxylicious-docs`: both guides (the two endpoints, the new metrics, corrected `initializing` and `failed` alert descriptions, the upgrade order, a HAProxy and Podman health check section), the release notes and a changelog entry.

Not affected:

- `kroxylicious-api`, the filters and the KMS modules: nothing in the plugin APIs changes.
- The `KafkaProxy` CRD and the generated `Services`: no schema change and no selector change.
- The per connection drain and the per cluster lifecycle model of proposal 016, which are reused as implemented.

## Compatibility

### Upgrading

This proposal changes what Ready means, a change of behaviour to state plainly in the release notes and the documentation, not an additive one.
Today a pod is Ready once its management port answers, whether or not the instance serves, and after the upgrade it is Ready only while the instance serves.
An instance that serves is unaffected: the ones that change are still binding their gateways, shutting down, or have a virtual cluster that is not serving.
A rollout therefore waits for each new pod to serve, and a pod that never does stalls it while the pods not yet replaced keep serving, which the Deployment reports through its `Progressing` condition.
So the upgrade takes out of rotation only instances that were not serving, and a failure shows as a stalled rollout, not as an outage.

The probe needs a proxy that serves `/readyz`: an older one answers 404, which a probe reads as not ready.
The operator runs the proxy image it was released with unless `KROXYLICIOUS_IMAGE` overrides it, and a `KroxyliciousSidecarConfig` can override the sidecar's image through `spec.proxyImage`.
With an override neither can know what the image serves, so each keeps the readiness probe on `/livez` and logs a warning naming the image and the probe path.
Each moves to `/readyz` only through an explicit setting, whose name is left to the implementation.
An operator upgraded ahead of a pinned proxy image therefore behaves as today, where it would otherwise create pods that never become Ready.

Outside Kubernetes the same order applies by hand: upgrade every instance, then point the load balancer's health check at `/readyz`, because a check moved first reads 404 from every old instance and takes the whole pool out.
The `Services` of a new `KafkaProxy` are reconciled only once `DeploymentReadyCondition` is met, so they now appear once every pod serves, not once every pod has bound its management port.

### Mixed versions

The new route and metrics are additive.
An instance that predates this change does not serve `/readyz` and does not emit the new series, and `/livez` and every existing metric name, label set and value are unchanged, including `kroxylicious_proxy_to_server_errors_total`.
A fleet can therefore run both versions while it is upgraded, and a query over `kroxylicious_proxy_ready` covers only the upgraded instances until it finishes.
`kroxylicious_virtual_cluster_state` series now appear at startup, not at the first transition, so a dashboard that read an absent series as starting sees `initializing` instead.
The new counter does not replace `kroxylicious_proxy_to_server_connections_total`, whose deprecation is proposal 154's.

## Future work

**Readiness per zone.** Some deployments keep usages apart as separate virtual clusters, for example an administration zone and a production zone behind SNI gateways on one port.
A load balancer that selects its backend by SNI could then take one zone out on an instance without the other.
That check adds nothing until a virtual cluster can stop while the others serve, which design PR 117 would allow, and its key must keep cluster names off an unauthenticated surface.
Until then one proxy fleet per zone gives independent readiness.

**A configurable aggregation rule.** Naming the clusters that must be serving, or a minimum number, waits until deployment patterns show the strict verdict removing instances users would rather keep.

**Gateway TLS reload outcome.** A counter for reloads of gateway TLS files is left for later: the identity proposal keeps the files a configuration points at outside the identity, so a change in them needs a signal of its own.

**Exit status per startup stage.** A distinct status for an unusable configuration and for a listener that cannot be bound would tell a supervisor and a developer why an instance is dead without reading logs.
It would let systemd skip a restart that cannot help, and refines how the entry point uses the non zero status of proposal 098.

## Rejected alternatives

### A single degraded verdict computed by the proxy

Rejected because "degraded" has no single definition: a bind failure, an unreachable Kafka broker and a falling throughput are different kinds of fact, the last a judgement against a baseline the proxy lacks.
With one of three Kafka brokers down some users would drain the instance and others keep serving, and the proxy cannot choose for them.
Proposal 016 rejected `healthy` and `degraded` as lifecycle states for the same reason.

### An upstream reachability state or an active upstream probe

Rejected because the proxy has no upstream connection a client did not drive and does not retry or fail over, so a reachability gauge would restate the last client driven attempt, stale on an idle instance.
Probing the target cluster from the proxy would cost the Kafka brokers a connection per instance and prove nothing about the data path.

### At least one virtual cluster serving as the instance verdict

Proposal 016 named "all clusters must be serving" and "at least one cluster must not be stopped" as thresholds a probe could apply, and left the choice open because "per-cluster independence has value even when all clusters are failed".
The looser one is rejected as the default because it claims readiness on behalf of clusters that are not serving.
A client of the stopped cluster is routed there and refused, and the partially applied configuration stays invisible to the external layer.
A configurable rule is Future work.

### Detail on the endpoint

An earlier draft answered 503 with one reason per line, naming each virtual cluster that was not serving and the class of its failure, and added `GET /readyz/virtual-clusters/<name>` for load balancers that route per virtual cluster.
Proposal 016 also asks for a management endpoint returning the state of every virtual cluster.
Rejected because nothing that routes reads a body, so the detail would sit on a surface without a consumer while metrics already have one.
Cluster names do not belong on an unauthenticated endpoint either, the per cluster path let a caller tell a known name from an unknown one, and in the shipped binary its answer always equals `GET /readyz`.
The StateSet carries every cluster's state, the logs carry the failure, and the per zone use case is kept under Future work.

### A readiness flag set at the end of startup

Rejected because a flag set on the happy path keeps saying ready after the state it described has gone.
Computing it on every request costs a few reads and cannot keep asserting readiness for a stopped cluster or a begun shutdown.

### Failing `/livez` when the instance cannot serve

Rejected because a restart cures none of the conditions that make an instance not ready: a configuration a cluster cannot apply, a drain in progress, or a startup still binding.
Liveness stays by absence, and a kubelet or Podman restart is reserved for a process that cannot answer at all.

### Health checks on the gateway ports

Rejected because a TCP accept on a Kafka port proves only that the port is bound: a draining cluster accepts and closes, and a gateway with PROXY protocol `required` rejects a check without a header, with a WARN from `ProxyProtocolMessageHandler`.
The management port is the documented target, as proposal 147 says.

### Adding `curl` or a JVM based probe to the image

Rejected because `curl` means adding a package that proposal 149 shrank the image to avoid, and a JVM per health check beside the one already running spends memory and time every few seconds for one request.
