# 000 - Readiness and health signalling

Today the proxy's only health signal is `GET /livez`, which answers 200 from the management bind until the management event loops shut down after the drain.
A probe on it cannot tell a starting, draining or broken instance from a serving one.
This proposal adds a readiness verdict computed from the lifecycle state machines, failing closed, as `GET /readyz`, as `GET /readyz/virtual-clusters/<name>`, and as the metrics `kroxylicious_proxy_ready` and `kroxylicious_proxy_state`.
It inventories the health facts the proxy already exports, adds the missing upstream fact, and moves the Kubernetes readiness probes to `/readyz`.
It is one of three proposals answering the discussion on [kroxylicious#4705](https://github.com/kroxylicious/kroxylicious/issues/4705): the controlled drain ([design#PR_DRAIN](https://github.com/kroxylicious/design/pull/PR_DRAIN)) adds the instance states readiness needs while an instance is replaced, and the applied configuration identity ([design#PR_CONFIG_IDENTITY](https://github.com/kroxylicious/design/pull/PR_CONFIG_IDENTITY)) relies on this verdict to fail closed.

## Current situation

The management HTTP server is optional: `management.bindAddress` defaults to `0.0.0.0`, `management.port` to `9190`, and `endpoints.prometheus: {}` enables `GET /metrics`.
`ManagementInitializer` registers two routes: `/livez`, undocumented, answering 200 `OK` without consulting any state, and `/metrics` when configured.
`RoutingHttpServer` serves GET only, matches paths exactly, answers 500 when a handler throws, and has neither TLS nor authentication.

Startup is all or nothing: `KafkaProxy.doStartup()` creates the meter registries, issues the management bind, binds every gateway, waits for all, then marks every cluster `serving` and the proxy `STARTED`.
If any bind fails, every cluster is marked failed and `startup()` fails, so the process exits 1 ([proposal 098](./098-kafkaproxy-threading-and-lifecycle.md) requires a non zero status).
`doShutdown()` unbinds every gateway port, drains every serving cluster, then shuts the Netty event loops down, management included, and `/livez` answers 200 throughout.

The [proposal 016](./016-virtual-cluster-lifecycle.md) lifecycle is implemented per virtual cluster: states `initializing`, `serving`, `draining`, `failed`, `stopped`, and the three metrics in the inventory below.
The gauge is registered on a cluster's first transition, so `state="initializing"` never reads 1.
`VirtualClusterRegistry.initializationFailed()` moves a cluster to `failed` and at once to `stopped` in one task, so the documented `state="failed"` alert is never scraped.
The registry is append only: a removed cluster stays `stopped` for the life of the process, and only `Stopped.priorFailureCause` tells failure from removal.

The proxy's own `LifecycleState` (`NEW`, `STARTING`, `STARTED`, `STOPPING`, `STOPPED`) has no metric.
Hot reload ([proposal 083](./083-hot-reload-feature.md)) replaces a modified cluster by removing and re-adding it.
One whose new configuration fails ends `stopped` while the others keep serving.
`ConfigurationReloadOrchestrator` records the submitted configuration as current regardless, exposes no accessor for it, and never retries that cluster until its section changes.
Nothing in the shipped binary calls `reconfigure()`: the controllers that would are proposed in https://github.com/kroxylicious/design/pull/117, and the operator rolls pods instead.

`kroxylicious_proxy_to_server_connections_total{virtual_cluster,node_id}` counts upstream attempts, and `kroxylicious_proxy_to_server_errors_total{virtual_cluster,node_id}` is incremented in `ServerConnectionStateMachine.onServerException()` for a failed connect, a TLS failure or any exception on an established channel, with no `cause` label.
The proxy connects upstream only when a client connects, has no active probe and does not retry or fail over ([proposal 137](./137-configurable-upstream-connect-timeout.md)).
An idle instance shows no upstream fact.
`VirtualClusterModel` watches each gateway's TLS key, certificate, key store and trust store files and rebuilds its `SslContext` on change.
A failed rebuild keeps the previous context and logs a WARN, with no metric.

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
Because the routing decision may be made in another failure domain, the instance verdict exists as an endpoint and as a metric computed from one rule.

## Proposal

### Scope

This proposal guards against that risk, not against silent failure, where an instance believes it is healthy while every request through it fails.
No signal the instance emits can catch that, and external active checking with a synthetic Kafka client is a different proposal.
Cross site routing and global load balancing belong to the external layer, and there is no single `degraded` verdict: the proxy reports facts, the consumer aggregates.
The issue's four states map as follows: starting is 503 with `proxy: starting`, ready is 200, degraded is the set of facts below, and dead is no answer.
Kubernetes, Podman, systemd, HAProxy and Ansible behaviour is described as their documentation states it (Kubernetes "Pod Lifecycle", "Sidecar Containers" and "Deployments", podman-run(1), podman-systemd.unit(5), the HAProxy Configuration Manual), not verified here.

### Endpoints

All paths live on the existing management server, GET only, `text/plain`, with no new configuration key.
`GET /livez` is unchanged, and liveness is never derived from serving state: a cluster `stopped` by a bad configuration needs a corrected configuration, not a restart.

`GET /readyz` answers 200 with the body `ready` when the instance is ready.
Otherwise it answers 503 with a first line `not ready` and one reason per line, such as `proxy: starting`, `proxy: stopping`, `virtual cluster "payments": initializing` or `virtual cluster "payments": stopped after failure: BindException`.
The verdict is computed on every request from the proxy and virtual cluster lifecycles, never from a flag set on a happy path.
It can be no more optimistic than those state machines and inspects no channel, so an instance failing every request still reads `serving`: the silent failure left to external checking.
A 500 from `RoutingHttpServer` or no answer at all reads as not ready too: the signal fails closed.

`GET /readyz/virtual-clusters/<name>` answers 200 when the instance is `STARTED`, neither cordoned, draining nor stopping, and that cluster is `serving`, 503 otherwise, and 404 for an unknown name.
It serves a load balancer that routes per virtual cluster.

### The readiness verdict

An instance is ready when all of the following hold:

- the proxy lifecycle is `STARTED`, which after an all or nothing startup means the management port and every gateway are bound,
- the instance is not cordoned, draining or stopping, the first two being the drain proposal's states, and
- every virtual cluster of the intended configuration is `serving`.

On its own this proposal reports `stopping` from the `shutdown()` call until the management server goes, so the 503 is observable through the whole drain.
Once the drain proposal lands, `draining` covers its hold, the unbind and the drain, and `stopping` the Netty shutdown and registry close, so the not ready span does not change.

The intended configuration is the startup file or the argument of the last `reconfigure()` the orchestrator committed, as the identity proposal defines it.
So during a `reconfigure()` a cluster being removed or replaced counts as not serving until the commit, and one being added counts only once committed.
The verdict iterates that configuration, not the append only registry, and a committed removal does not count.
The reason for a cluster `stopped` after a failure carries the class name of `Stopped.priorFailureCause`, never its message.
Upstream reachability, error rates and throughput never enter the verdict: those facts go to metrics and the consumer decides (see Rejected alternatives).

The third condition is strict, but after startup it equals "startup finished", since startup is all or nothing.
The only way to a partially serving instance is a `reconfigure()` that failed for one cluster, never retried until its section changes, so the instance needs intervention anyway.
Removing it from rotation also makes the partially applied configuration visible, which the identity proposal relies on for payload transforming filters.
Pod readiness is binary and pod wide, so some instance level rule has to be chosen, and the strict one never claims readiness for a cluster that is not serving.
One virtual cluster per `KafkaProxy` gives Kubernetes users per cluster readiness.
The cost is blast radius: one cluster that cannot serve removes the instance for the clusters that could, and a replaced cluster removes it for its drain and restart.
Proposal 016 named "all clusters must be serving" and "at least one cluster must not be stopped" as thresholds a probe could apply.
It left the choice open because "per-cluster independence has value even when all clusters are failed", and other rules are discussed under Rejected alternatives and Future work.

### Facts rather than a degraded verdict

The table maps the facts the discussion lists onto what exists.

| Fact | Existing metric | Status |
|---|---|---|
| Virtual cluster lifecycle state | `kroxylicious_virtual_cluster_state{virtual_cluster,state}` (proposal 016) | Exists, registered at startup by this proposal |
| Lifecycle failure history | `kroxylicious_virtual_cluster_transitions_total{virtual_cluster,from,to}`, `kroxylicious_virtual_cluster_state_duration_seconds{virtual_cluster,state}` (proposal 016) | Exists: `from="failed",to="stopped"` traces a failed reload |
| Gateway bound | none | No source: `EndpointRegistry` has no query. `STARTED` means every gateway is bound |
| Gateway TLS material reload | none | Missing, see Future work |
| Upstream connection failures | `kroxylicious_proxy_to_server_errors_total{virtual_cluster,node_id}` and `kroxylicious_proxy_to_server_connections_total` ([proposal 003](./003-metric-improvements.md)), and the later `kroxylicious_proxy_to_server_active_connections` gauge | Partial, no cause: `kroxylicious_proxy_to_server_connection_failures_total` is added |
| Reconfigure outcome | `kroxylicious_reconfigure_total{outcome}`, `kroxylicious_reconfigure_clusters_affected_total{operation,outcome}`, `kroxylicious_reconfigure_duration_seconds` (proposal 083) | Exists |
| Instance lifecycle state | none (asked for by proposal 098) | Missing: `kroxylicious_proxy_state` is added |
| Instance readiness verdict | none | Missing: `kroxylicious_proxy_ready` is added |

A failed TLS reload, the mutual TLS side of the discussion, leaves the instance serving the previous material: the verdict ignores it, since the instance still serves, but the consumer needs to see it.
Throughput, latency and per connection health are judgements against a baseline the proxy does not hold, and `kroxylicious_virtual_cluster_state_duration_seconds{state="initializing"}` already records startup duration.

### New metrics

| Metric | Type | Labels | Description |
|---|---|---|---|
| `kroxylicious_proxy_state` | StateSet gauge | `state` | 1 for the current state, 0 otherwise: `starting`, `serving`, `stopping`, plus the drain proposal's `cordoned` and `draining` |
| `kroxylicious_proxy_ready` | Gauge, 0 or 1 | none | The `/readyz` verdict, evaluated at scrape time by the function that serves the endpoint |
| `kroxylicious_proxy_to_server_connection_failures_total` | Counter | `virtual_cluster`, `node_id`, `cause` | Upstream connection attempts that failed before becoming usable, `cause` one of `connect_timeout`, `connection_refused`, `unresolved_address`, `tls_handshake`, `other` |

`kroxylicious_proxy_state` is the gauge proposal 098 asked for, with `started` renamed `serving` to match the cluster vocabulary once the drain proposal's states exist within `STARTED`.
It is derived from the proxy lifecycle and the drain proposal's instance state together, not from `LifecycleState` alone.
There is no `stopped`: the management server and the meter registries close before the proxy reaches it, so a stopped instance reads as absent, like a dead one.

The failure counter is incremented in `onServerException()` only while the server connection is still `Connecting`, which for a TLS upstream includes the handshake, since `KafkaProxyBackendHandler` calls `onServerActive()` only on a successful `SslHandshakeCompletionEvent`.
Exceptions on an established connection keep incrementing only `kroxylicious_proxy_to_server_errors_total`, unchanged, and the new name is needed because `MeterRegistries` rejects an existing name with a different tag set.
It moves only when client traffic drives connections: an idle standby shows nothing.
Both instance level series and every configured cluster's `kroxylicious_virtual_cluster_state` series are registered in `doStartup()` once the meter registries exist, before any bind, since the constructor has no registries.

### Kubernetes

The operator moves the readiness probe of the `proxy` container to `GET /readyz`, keeps its timings (`periodSeconds` 1, `failureThreshold` 3), and leaves the liveness probe on `/livez`.
The kubelet treats a status outside 200 to 399 as failed and removes the pod from `Service` endpoints without restarting it.
So a pod joins the `Services` only once every gateway is bound and every cluster serves, and leaves after three failures a second apart.

The sidecar webhook moves its readiness and startup probes to `/readyz` and keeps liveness on `/livez`, so an application pod becomes Ready only once its sidecar serves the bootstrap address it injects, as intended.
The startup probe honours `starting`, and for a native sidecar it also gates the start of the application containers.
The `KafkaProxy` `Ready` condition is not redefined here (design PR 153 adds `Programmed` and leaves `Ready` to kroxylicious#4906), and the never written `KafkaProxy.status.clusters[]` is the natural home for per cluster facts if the operator ever reads pods or metrics.

### Load balancers and Podman hosts

Podman has a health check but no readiness concept: liveness lives in Podman and systemd, readiness in HAProxy.
Each Kubernetes mechanism has a counterpart:

| Kubernetes | Proxy signal | Podman host |
|---|---|---|
| `livenessProbe`, the kubelet restarts the container | `GET /livez` | Podman health check (`--health-cmd` or Quadlet `HealthCmd=`) with `--health-on-failure=kill` or `HealthOnFailure=kill`, so that systemd `Restart=` owns the restart (podman-run(1)) |
| `startupProbe` | `GET /readyz` 503 `proxy: starting`, then 200 | Podman startup health check (`--health-startup-cmd` or `HealthStartupCmd=`) with `Notify=healthy`, so systemd reports the unit started once it passes |
| `readinessProbe`, `Service` endpoints follow it | `GET /readyz`, `GET /readyz/virtual-clusters/<name>`, `kroxylicious_proxy_ready` | HAProxy `option httpchk` on the management port, one backend per bootstrap address using the per cluster path |
| `PodMonitor` | `GET /metrics` | static Prometheus targets on the management port |
| Deployment rolling update gated on readiness | `/readyz` 200 on the new instance before the next is replaced | Ansible play with `serial: 1` waiting for `/readyz` 200 on each host (drain proposal) |

The image has no HTTP client for a Podman health check.
The distribution and the image gain `bin/kroxylicious-probe.sh <path>`, which issues `GET <path>` to the local management port and fails unless the status is 200.
The image has bash (the start scripts use it), and the script can use bash's `/dev/tcp` redirection, a Red Hat build time feature to be confirmed during implementation.
The fallback is a probe binary, a package that proposal 149 shrank the image to avoid.
A startup check that never passes does not restart the container unless `HealthStartupRetries=` is set, so `TimeoutStartSec=` bounds the wait for `Notify=healthy`, and `StopTimeout=` takes the drain proposal's sum.
The management port is published on the host's operations address only (`PublishPort=10.0.1.11:9190:9190`), the container still binding `0.0.0.0`, so HAProxy and Prometheus reach it and the published Kafka address does not.
HAProxy checks the management port, never a gateway port (see Rejected alternatives), with the per cluster path or `GET /readyz` for one verdict per instance:

```
backend payments-bootstrap
    mode tcp
    option httpchk GET /readyz/virtual-clusters/payments
    http-check expect status 200
    default-server check port 9190 inter 2s fall 2 rise 2
    server b1 10.0.1.11:9292
    server b2 10.0.1.12:9292
    server b3 10.0.1.13:9292
```

HAProxy marks a server DOWN after `fall` failed checks `inter` apart, so at least `fall` times `inter` plus the time to answer is the latency the drain proposal's hold covers.

### Collation across two failure domains

The proxy emits and the collator aggregates: `instance` and `job` labels come from the scraper, a tier label from `PodMonitor` relabelling or the existing `micrometer` `CommonTagsHook`, and no proxy to proxy signalling is proposed.
`max_over_time(kroxylicious_proxy_ready[5m]) == 0` alerts on an instance not ready for five minutes, `count by (tier) (kroxylicious_proxy_ready == 0)` counts them per tier, and the two StateSets say why.

The bank runs the producing and consuming applications and a proxy tier (tier A) in its own Kubernetes cluster, managed by the operator.
The brokerage runs the Kafka brokers and a proxy tier (tier B) on Podman hosts managed with Ansible behind HAProxy in TCP mode.
Tier A's target cluster bootstrap is the HAProxy address tier B advertises, and neither organisation can reach the other's platform, management ports or Prometheus, so each reads only its own instances, with the same metrics on both platforms.
Tier A cannot become not ready because tier B is unhealthy, since upstream facts never enter the verdict.
The bank's only view of the brokerage is the data path, visible in tier A's upstream facts towards the published address, and its policy decides what to do.

### Implementation notes

`ManagementInitializer` is built with `MeterRegistries` and `ManagementConfiguration` only, so the `VirtualClusterRegistry`, a view of the proxy state and the committed configuration (which the orchestrator must expose) are handed to it too.
`RoutingHttpServer` gains a prefix match for `/readyz/virtual-clusters/<name>` accepting one path segment, 404 otherwise, and until the orchestrator exists the handler answers `proxy: starting`.
The `cause` label is derived from the throwable reaching `onServerException()` while `Connecting`: `ConnectTimeoutException` before `ConnectException`, which it extends, and `UnknownHostException` as `unresolved_address`, since the proxy connects by host name through Netty's default resolver.
TLS handshake failures map to `tls_handshake`, the rest to `other`, and the label values are the contract, the mapping implementation.

## Security considerations

The management server is plain HTTP without authentication, and this proposal leaves that as it is.
`GET /readyz` reveals the instance state, the configured virtual clusters' names and states, and the class name of a failure, never a secret, a configuration value or an exception message.
Without the Prometheus endpoint the names are new on the port, and the per cluster path confirms a name exists through 404 against 503.
Exposure of the management port is unchanged: the kubelet already reaches it for `/livez`, [proposal 138](./138-kubernetes-network-policies.md) opens port 9190 to the metric scraper once implemented, and `management.bindAddress` controls access.
The probe script talks only to the local management port.

## Affected/not affected projects

Affected:

- `kroxylicious-runtime`: the `/readyz` routes and verdict, the three new metrics, the startup registration of the lifecycle series, with tests.
- `kroxylicious-app`: `bin/kroxylicious-probe.sh` in the binary distribution and the image.
- The `compose/` example at the repository root: a `healthcheck` for the proxy service.
- `kroxylicious-kubernetes/kroxylicious-operator`: the readiness probe path in `ProxyDeploymentDependentResource`, with its unit tests and golden files.
- `kroxylicious-kubernetes/kroxylicious-admission`: the startup and readiness probe paths in `PodMutator`.
- `kroxylicious-docs`: both guides (`/livez`, `/readyz`, the new metrics, corrected `initializing` and `failed` alert descriptions, the probe change, a HAProxy and Podman health check section) and a changelog entry.

Not affected:

- `kroxylicious-api`, the filters and the KMS modules: nothing in the plugin APIs changes.
- The `KafkaProxy` CRD and the generated `Services`: no schema change and no selector change.
- The per connection drain and the per cluster lifecycle model of proposal 016, which are reused as implemented.

## Compatibility

The new routes and metrics are additive, and `/livez` and every existing metric name, label set and value are unchanged, including `kroxylicious_proxy_to_server_errors_total`.
`kroxylicious_virtual_cluster_state` series now appear at startup rather than at the first transition.
A dashboard that read an absent series as "starting" sees `initializing` instead.

Pods become Ready later: when every gateway is bound and every cluster serves, instead of when the management port is bound.
Pods report not Ready as soon as shutdown starts, where today they stay Ready until the management event loops stop.
That changes little for a deleted pod, whose endpoint removal follows the deletion timestamp rather than the probe, but a stop that is not a deletion now leaves the `Services`.
A cluster that ends `stopped` after a failed `reconfigure()` removes the pod from every `Service`, which today only an embedder can trigger, and later the controllers of design PR 117.
The probe path requires an operand image that serves `/readyz`: with a `KROXYLICIOUS_IMAGE` override to an older proxy every new pod answers 404, stays not Ready, and stalls the rollout at its first replacement.
The operator and the proxy ship together, and the release notes say the operand must carry this change.
The `Services` are reconciled only once `DeploymentReadyCondition` is met, so a new `KafkaProxy` now gets them once every pod serves rather than once every pod has bound its management port.

## Future work

A configurable aggregation rule, naming the clusters that must be serving or a minimum number, waits until deployment patterns show the strict verdict removing instances users would rather keep.
Proposal 016 noted that the right aggregation may depend on the deployment model.
A reload outcome counter for gateway TLS files belongs with extending the configuration identity to the files plugins read, since the same watcher would hash their content.

## Rejected alternatives

### A single degraded verdict computed by the proxy

Rejected because "degraded" has no single definition: a bind failure, an unreachable Kafka broker and a falling throughput are different kinds of fact, the last a judgement against a baseline the proxy lacks.
With one of three Kafka brokers down some users would drain the instance and others keep serving, and the proxy cannot choose for them.
Proposal 016 rejected `healthy` and `degraded` as lifecycle states for the same reason.

### An upstream reachability state or an active upstream probe

Rejected because the proxy has no upstream connection a client did not drive and does not retry or fail over, so a reachability gauge would restate the last client driven attempt, stale on an idle instance.
Probing the target cluster from the proxy would open connections with the virtual cluster's own TLS configuration, cost the Kafka brokers one connection per instance per tier, and prove nothing about the data path.

### At least one virtual cluster serving as the instance verdict

Rejected as the default because it claims readiness on behalf of clusters that are not serving.
A client of the stopped cluster is routed there and refused, and the partially applied configuration stays invisible to the external layer.
A configurable rule is Future work.

### A readiness flag set at the end of startup

Rejected because a flag set on the happy path keeps saying ready after the state it described has gone.
Computing it on every request costs a few reads and cannot keep asserting readiness for a stopped cluster or a begun shutdown.

### Failing `/livez` when the instance cannot serve

Rejected because a restart cures none of the conditions that make an instance not ready: a configuration a cluster cannot apply, a drain in progress, or a startup still binding.
Liveness stays by absence, and a kubelet or Podman restart is reserved for a process that cannot answer at all.

### Health checks on the gateway ports

Rejected because a TCP accept on a Kafka port proves only that the port is bound: a draining cluster accepts and closes, and a gateway with PROXY protocol `required` rejects a check without a header, with a WARN from `ProxyProtocolMessageHandler`.
A PROXY LOCAL health check is logged at WARN as well, as proposal 147 describes, and the management port is the documented target.

### A status document instead of a probe

Proposal 016 asks for a management endpoint returning the state and failure reason of every virtual cluster.
Deferred: `GET /readyz` is a probe with a short list of reasons, the StateSet carries every cluster's state, and a richer inspection endpoint can come later without touching the probe.

### Adding `curl` or a JVM based probe to the image

Rejected because `curl` means adding a package that proposal 149 shrank the image to avoid, and a JVM per health check beside the one already running spends memory and time every few seconds for one request.
