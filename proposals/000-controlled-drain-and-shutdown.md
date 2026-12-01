# 000 - Controlled drain and shutdown

Today a stop signal makes the proxy unbind its gateway ports at once, and nothing lets an administrator take an instance out of a pool without stopping it.
This proposal orders the shutdown as not ready, hold, unbind, bounded drain, exit, and adds the instance states `cordoned` and `draining` with opt-in `POST /admin/cordon`, `POST /admin/uncordon` and `POST /admin/drain`.
It reuses the per connection draining of [proposal 016](./016-virtual-cluster-lifecycle.md) and [proposal 083](./083-hot-reload-feature.md) unchanged, with one model for Kubernetes and for Podman hosts behind HAProxy.
It is one of three proposals that answer the discussion on [kroxylicious#4705](https://github.com/kroxylicious/kroxylicious/issues/4705): the readiness verdict that carries the new states is defined in [design#PR_READINESS](https://github.com/kroxylicious/design/pull/PR_READINESS) and the applied configuration identity in [design#PR_CONFIG_IDENTITY](https://github.com/kroxylicious/design/pull/PR_CONFIG_IDENTITY).

## Current situation

A stop signal reaches the proxy only through the JVM shutdown hook that `Kroxylicious` registers, which calls `KafkaProxy.close()`.
`KafkaProxy.doShutdown()` unbinds every gateway port, drains every serving virtual cluster in parallel, shuts the Netty event loop groups down, closes the meter registries and closes the virtual cluster registry, which waits up to 15 seconds for its lifecycle executor.
The management server goes down in the Netty step, so `GET /livez` answers 200 throughout, and nothing marks the instance not ready.
The quiet period and `shutdownTimeout` (`network.proxy` and `network.management`, defaults `2s` and `15s`) apply to the event loop groups after the drain, not to the continued acceptance the `shutdownQuietPeriod` documentation describes.

`VirtualClusterLifecycle.startDraining()` moves a cluster from `serving` to `draining` and calls `ClientConnectionStateMachine.drain(timeout)` on a snapshot of its connections.
Each connection stops reading, lets the requests it had admitted before the drain reach the Kafka broker, delivers the responses and closes once nothing is in flight.
A frame already buffered when reading stopped is dropped unanswered, an idle connection closes at once, and a connection still busy at the deadline, `virtualClusters[].drainTimeout` (default `10s`), is closed anyway.
The outcomes are counted on `kroxylicious_client_to_proxy_disconnects_total` as `cause="drain_completed"` and `cause="drain_timeout"`, and `kroxylicious_virtual_cluster_state_duration_seconds{state="draining"}` records the time spent draining.
While a cluster is not `serving`, `VirtualClusterLifecycle.registerConnection()` refuses new connections and `KafkaProxyInitializer` closes the accepted channel at once, logging "Rejecting new connection - virtual cluster is draining".
The in flight count rises for every request read from the client and falls when a response is forwarded.
On the direct path (a virtual cluster without a router) a connection that sent a Produce request with `acks=0`, which has no response, therefore ends its drain with `drain_timeout` although nothing is outstanding.

The management server (`management.port` 9190, `management.bindAddress` `0.0.0.0` by default) serves `GET /livez` and, when `management.endpoints.prometheus` is present, `GET /metrics`, its only endpoint key.
It answers GET only (405 otherwise), matches paths exactly (404 otherwise) and has neither TLS nor authentication.
The operator points both probes of the proxy container at `/livez` and sets no `terminationGracePeriodSeconds`, `preStop` hook or rollout strategy.
With defaults, today's worst case is `drainTimeout` plus `shutdownTimeout` plus the registry close, about 40 seconds, longer than the Kubernetes default grace period of 30 seconds and the Podman default stop timeout of 10 seconds.
Exit codes follow [proposal 098](./098-kafkaproxy-threading-and-lifecycle.md): the entry point exits 0 after a clean shutdown and non zero on a lifecycle failure (1, and 2 for invalid command line input through picocli), and the status after a signal is decided by the JVM.

## Motivation

The motivation is availability across failure domains: the instances that matter may sit in different clusters or data centres run by different teams.
The worked example throughout is a bank that runs the producing and consuming applications and a proxy tier (tier A) in its own Kubernetes cluster, managed by the operator.
A brokerage runs the Kafka brokers and a proxy tier (tier B) on Podman hosts managed with Ansible, behind HAProxy in TCP mode, and only Kafka traffic crosses the boundary.
The brokerage must be able to replace a tier B instance, and the bank a tier A pod, without the other side doing anything.

Kafka has no equivalent of an HTTP/2 GOAWAY, so the proxy cannot tell a client to go elsewhere.
The client reconnects to the addresses it was advertised, as proposal 016 also observes.
So the external layer that owns the decision (kubelet and Service, HAProxy, DNS) must observe not ready before the ports go, otherwise clients bounce back to the leaving instance.
Outside Kubernetes nothing fails a probe or replaces an instance, so each step of a Podman upgrade needs an operation a human or Ansible can call, with `kubectl cordon` and `kubectl drain` as the model.

## Proposal

### Scope

This proposal defines the externally triggered drain and its ordering guarantees, reusing the per connection mechanics of proposals 016 and 083 as implemented and leaving the 016 state model unchanged.
Cross site routing and active checking of the data path are out of scope, as in design#PR_READINESS.
The proposal depends on `GET /readyz` and `kroxylicious_proxy_state` from design#PR_READINESS and adds the instance states and operations on top of them.
Statements about Kubernetes, Podman, systemd, HAProxy, Ansible and Kafka clients follow those platforms' documentation and are not verified in this repository.

### Instance states

The proxy gains an instance level state: design#PR_READINESS defines `kroxylicious_proxy_state{state}` with the values `starting`, `serving` and `stopping`, and this proposal adds `cordoned` and `draining`.
In both new states `GET /readyz` answers 503 with the reason line `proxy: cordoned` or `proxy: draining` under its `not ready` first line, `GET /readyz/virtual-clusters/<name>` answers 503, and `kroxylicious_proxy_ready` reads 0.
On its own design#PR_READINESS reports `stopping` for the whole shutdown, and this proposal narrows it: `shutdown()` enters `draining`, and `stopping` covers only the Netty and registry step.

Both are instance states, not virtual cluster transitions, because the 016 lifecycle has no edge from `draining` back to `serving` (see Rejected alternatives).
`KafkaProxy` holds the state, the readiness verdict reads it, and `KafkaProxyInitializer` consults it when a connection arrives.
The guard rejects only once the hold has elapsed and the connections are being closed, never on entry to `draining`.
It flips before the connection snapshot is taken, as `startDraining()` does.
An administrative drain closes the existing connections through `ClientConnectionStateMachine.requestClose(CloseReason)`, which logs the reason and runs the same `drain(timeout)` the lifecycle uses, bounded by each cluster's `drainTimeout`, with a new `CloseReason.Category` value and no lifecycle transition.
So `kroxylicious_virtual_cluster_state` stays `serving` during a cordon or an administrative drain, and `kroxylicious_proxy_state` says which state the instance is in.

### Three operations

Cordon, drain and shutdown nest from weakest to strongest.

| Operation | Trigger | Readiness | New connections | Existing connections | Gateway ports | Ends in |
| --- | --- | --- | --- | --- | --- | --- |
| cordon | `POST /admin/cordon` | not ready | served | untouched | bound | `cordoned`, reversed by `POST /admin/uncordon` |
| drain | `POST /admin/drain` | not ready | served during the hold, then accepted and closed | drained within `drainTimeout` after the hold | bound | `cordoned` |
| shutdown | SIGTERM, SIGINT or `KafkaProxy.shutdown()` | not ready | served during the hold, then refused | drained within `drainTimeout` after the hold | unbound after the hold | process exit |

Cordon changes nothing but the readiness verdict: it lets the external layer stop sending new connections before anything else happens, and uncordon returns the instance to `serving`.
The state lives in memory only, so a replaced instance starts `serving` once `STARTED`.
design#PR_CONFIG_IDENTITY therefore drains, not only cordons, every old instance before the first new one serves a payload transforming change.

Drain holds for `drain.notReadyDelay` while still serving, then closes every connection.
The ports stay bound and a connection that arrives during the drain is accepted and closed at once, as during a hot reload drain today, so uncordon resumes service without rebinding (see Rejected alternatives).
Uncordon during a drain changes nothing, so a drain ends only in `cordoned` or in a shutdown.

Shutdown is the sequence the issue asks for, with one step inserted:

1. The instance enters `draining`, and `GET /readyz` answers 503 from now until the management server goes down in step 5.
2. The instance holds for `drain.notReadyDelay`, still accepting and serving.
3. Every gateway port is unbound, as today.
4. Every serving virtual cluster drains through its lifecycle as today, bounded by the largest `drainTimeout`.
5. The instance enters `stopping`, the Netty event loop groups shut down with their quiet period and timeout, the registries close, and the process exits with the status it has today.

The hold is measured from the moment the instance became not ready, so a shutdown or a second drain that arrives after the delay has elapsed does not wait again, and a drain in progress is joined rather than restarted.
A stop signal during `starting` skips the hold, because the instance was never ready.
A stop signal during a `reconfigure()` finds no coordination today, which is left to https://github.com/kroxylicious/design/pull/117.

### Why the hold

The external layer acts asynchronously.
On Kubernetes the endpoint controllers, kube-proxy and the load balancers remove a deleted pod while the kubelet delivers the stop signal at once, so a pod can receive new connections for a short time after SIGTERM (Kubernetes documentation, Termination of Pods).
HAProxy marks a server DOWN only after `fall` consecutive failed checks spaced `inter` apart, so the hold must cover `fall` times `inter` plus the time taken to answer 503 (the check timeout applies only to an instance that does not answer).

### Configuration

```yaml
drain:
  notReadyDelay: 5s   # default 0s
```

`drain.notReadyDelay` is a duration, `0s` by default: the time the instance keeps serving after reporting not ready, before unbinding (shutdown) or closing connections (administrative drain).
`drain` is static like `management` and `network`, so changing it needs a restart.

### The guarantee

Every request that expects a response and that the proxy has started processing receives it, and no connection is severed in the middle of a request except at the deadline, the per cluster `drainTimeout`.
Started processing means dispatched into the filter chain before reads were paused, and frames decoded later or still in the client's socket buffers are retried by the client after the reconnect.
The proxy writes the responses it holds and closes, so a client that sent nothing after reads paused sees end of stream and reconnects at once.
A client that kept writing may see a reset, because the operating system answers unread data with one, and the Kafka client treats both as a disconnect.
The guarantee is bounded, not complete: a consumer whose long poll (`fetch.max.wait.ms` of minutes) is waiting on the Kafka broker outlives any reasonable `drainTimeout` and is closed at the deadline with `drain_timeout`.
One accounting detail must be settled with this work: the in flight count must exclude requests that carry no response, or an `acks=0` producer connection waits the full deadline.
`RequestFrame.hasResponse()` already identifies them for decoded and opaque frames alike.

### What clients see

Every pooled instance must advertise the load balancer or Service address, never its own (`advertisedBrokerAddressPattern` in the gateway documentation).
An idempotent producer retries its unacknowledged batches with the same producer id and sequence numbers, and a producer without idempotence may duplicate them, as after any disconnect.
Consumer group membership survives a reconnect shorter than the session timeout, and `acks=0` produce requests carry no response and may be lost on any close.
The target of that reconnect can only be known to look healthy: its readiness is the verdict of design#PR_READINESS, and the proxy has no active upstream probe and no retry ([proposal 137](./137-configurable-upstream-connect-timeout.md)), so upstream facts move only with client traffic.

### Administrative endpoints

| Path | Method | Effect | Response (`text/plain`) |
| --- | --- | --- | --- |
| `/admin/cordon` | POST | state `cordoned`, a no-op when already `cordoned` or `draining` | 200 and the resulting state |
| `/admin/uncordon` | POST | state `serving`, a no-op when already `serving` or `draining` | 200 and the resulting state |
| `/admin/drain` | POST | enter `draining`, hold, close every connection, return to `cordoned` | 200 and `draining` |

The routes exist only when `management.endpoints.admin: {}` is present, accept POST without a body, and a GET to an admin path answers 405 like any other method on the existing routes.
Every operation is idempotent, so a caller that lost a response can repeat it.
While the instance is `starting` or `stopping`, every route answers 409 with the current state.
`POST /admin/drain` answers when the drain has started, and the end is visible when the `/readyz` reason changes from `proxy: draining` to `proxy: cordoned`, within `notReadyDelay` plus the largest `drainTimeout`.
The proxy image ships no curl (ubi9-micro, chosen by [proposal 149](./149-use-ubi9-micro-as-base-image.md) to minimise the attack surface), so on Kubernetes the calls go through `kubectl port-forward`, a sidecar or an operator action, and on a Podman host through curl from the host.

### Kubernetes: the bank's tier A

The operator writes `drain.notReadyDelay: 5s` into the generated configuration and sets `terminationGracePeriodSeconds: 45` on the pod template, with the readiness probe on `/readyz` as design#PR_READINESS moves it.
Three failed probes a second apart mark the pod not ready inside the hold.
With defaults the grace period is `notReadyDelay` plus the largest `drainTimeout` plus the larger `shutdownTimeout` plus the registry close, 5 + 10 + 15 + 15 = 45 seconds, and at least that when any term is raised.
The operator derives the sum from the configured values, and no `preStop` hook is needed, because the proxy holds itself.
The operator does not enable `management.endpoints.admin` in this proposal, so no cordon exists for operator managed pods until the CRD toggle under Future work lands, and a pod leaves a Service only by failing its readiness probe or by deletion.
Until then the Kubernetes way to avoid the overlap window of design#PR_CONFIG_IDENTITY is to set `spec.replicas` to zero around the change, or a `Recreate` strategy once a proposal exposes one.

### Podman, systemd and HAProxy: the brokerage's tier B

HAProxy reads tier B's readiness per virtual cluster on the management port, which stays internal to the brokerage.
The backend is the one in design#PR_READINESS, `option httpchk GET /readyz/virtual-clusters/payments` with `check port 9190 inter 2s fall 2 rise 2` on its `default-server` line, one backend per bootstrap address.
With these values a server that answers 503 promptly is DOWN within four seconds of going not ready, so the brokerage sets `drain.notReadyDelay: 5s` in tier B's configuration, the floor.
`on-marked-down shutdown-sessions` must not be set, because it would reset every Kafka connection the moment the server goes DOWN.
`set server payments-bootstrap/b2 state drain` on the HAProxy runtime API is the load balancer side of cordon, and `state maint` before the stop with `state ready` after the `/configz` check is the hold that outlives a restart.
`podman stop` sends SIGTERM and SIGKILLs after its timeout, 10 seconds by default, shorter than today's worst case.
The stop timeout must cover the same sum as the Kubernetes grace period: `podman stop -t 45`, `--stop-timeout 45` on `podman run`, `stop_grace_period: 45s` in a compose file or `StopTimeout=45` in a Quadlet unit.
`systemctl stop` of the unit is the systemd form of the stop step, and the unit's `TimeoutStopSec=` must leave room for `StopTimeout=`, otherwise systemd kills the stop command before the drain has finished.
The brokerage publishes the management port on the operations network address only, as the `PublishPort=` line in design#PR_READINESS shows, and `management.bindAddress` applies only where the binary runs directly.

### Rolling replacement with Ansible

The Podman equivalent of a Deployment rolling update is a play with `serial: 1`:

```
- hosts: tier_b
  serial: 1
  tasks:
    - ansible.builtin.uri: { url: "http://{{ inventory_hostname }}:9190/admin/drain", method: POST }
    - ansible.builtin.uri: { url: "http://{{ inventory_hostname }}:9190/readyz", status_code: [503], return_content: true }
      register: readyz
      until: "'proxy: cordoned' in readyz.content"
      retries: 20
      delay: 1
    - ansible.builtin.command: podman stop -t 45 kroxylicious
    - containers.podman.podman_container: { name: kroxylicious, image: "{{ proxy_image }}", state: started, recreate: true, stop_timeout: 45 }
    - ansible.builtin.uri: { url: "http://{{ inventory_hostname }}:9190/readyz" }
      register: ready
      until: ready.status == 200
      retries: 30
      delay: 2
    - ansible.builtin.uri: { url: "http://{{ inventory_hostname }}:9190/configz", return_content: true }
      register: configz
      failed_when: "not (configz.content is search('^revision: ' ~ revision ~ '$', multiline=True))"
```

The explicit `podman stop -t 45` precedes the recreate because a container created before this change carries Podman's default of 10 seconds, and the timeout only matters for a stop that arrives mid drain.
The revision check is design#PR_CONFIG_IDENTITY's, and the loop works because every tier B instance advertises the HAProxy address, so clients that reconnect during the drain land on another host.
While host `b2` drains, tier A sees `server_closed` on the upstream connections that ran through it, closes the matching client connections, and the applications reconnect through tier A.
The bank sees one reconnect per affected client connection plus a few retried sends for requests tier A had written after `b2` stopped reading, never zero loss.
A rise in `kroxylicious_client_to_proxy_disconnects_total{cause="server_closed"}` on tier A during a tier B rollout is therefore expected, not a fault, and no coordination crosses the boundary.

### Metrics

| Metric | Type | Labels | Description |
| --- | --- | --- | --- |
| `kroxylicious_client_to_proxy_disconnects_total` | counter | `virtual_cluster`, `node_id`, `cause` | Existing. `drain_completed` and `drain_timeout` count every drain's outcomes. |
| `kroxylicious_virtual_cluster_state_duration_seconds` | timer | `virtual_cluster`, `state` | Existing. `state="draining"` is the per cluster drain duration at shutdown and hot reload. |
| `kroxylicious_proxy_state` | StateSet gauge | `state` | design#PR_READINESS. Adds `cordoned` and `draining`. Time at `draining` is the administrative drain's duration. |
| `kroxylicious_client_to_proxy_rejected_connections_total` | counter | `virtual_cluster`, `cause` | New. Connections accepted and closed because the instance (or, during a hot reload, the virtual cluster) was draining. `cause="draining"`. |

A shutdown drain counts in steps 4 and 5 and `/metrics` disappears with the management event loop, so its outcome is reliably visible only in the logs ("All connections drained successfully", "Drain timeout expired").
That is one more reason to drain administratively before a planned replacement.
The rejected connection counter is the one gap: a connection rejected during an administrative drain is a client that bounced back, the event the hold exists to prevent, visible today only as an INFO log line.
Its rate during an administrative drain tells a user whether `notReadyDelay` covers the external layer, which a shutdown with the same value inherits.
`cordoned` keeps accepting, so `draining` is the only cause today, and the label is kept for future causes, which then need no new metric name.
No new disconnect cause is added: the state that follows `draining` tells the two drains apart.
Proposal 083's two drain metrics were never implemented and are not reintroduced: the existing series above already carry the duration and the forced closes.

## Security considerations

The administrative routes mutate an instance over a server with no TLS or authentication, so they are absent unless `management.endpoints.admin` is present, and the operator does not enable them.
Enabling them means restricting who can reach the management port: `management.bindAddress` or a published address on an operations network, a host firewall on Podman hosts, or a `NetworkPolicy` on Kubernetes.
[Proposal 138](./138-kubernetes-network-policies.md) opens port 9190 to the scrape source, and a `NetworkPolicy` cannot tell `GET /metrics` from `POST /admin/drain`, so enabling the routes trusts the scraping namespace with them.
The routes are POST only, because a mutating GET could be triggered by a scraper, a browser or a misdirected health check.
They refuse a request that carries an `Origin` header, which browsers send on cross origin requests and curl and Ansible never do.
They accept no payload and change no configuration, which stays with design PR 117.
A caller can only take an instance out of its pool, put it back and close its client connections, and repeated drains are the abuse the port restriction prevents.
Every operation is logged at INFO with the caller's address, the operation and the resulting state.
`ProxyCordon`, `ProxyUncordon` and `ProxyDrain` with a `ClientActor` are suggested names for the audit logging design in https://github.com/kroxylicious/design/pull/85, which defines no action for cordon, drain or reconfigure today.

## Affected/not affected projects

Affected:

- `kroxylicious-runtime`: the instance state and shutdown sequence in `KafkaProxy`, the connection guard in `KafkaProxyInitializer`, the POST routes in `ManagementInitializer` and `RoutingHttpServer`, the `drain` section, `management.endpoints.admin`, the rejected connection counter, the in flight accounting fix, and tests.
- `kroxylicious-kubernetes/kroxylicious-operator`: `drain.notReadyDelay` in the generated configuration and `terminationGracePeriodSeconds` on the pod template, with reconciler tests.
- `kroxylicious-docs`: a shutdown and drain section in the proxy guide (sequence, `drainTimeout`, drain causes, administrative routes and their security requirements, Podman, systemd, HAProxy and Ansible guidance), a corrected `shutdownQuietPeriod` description, the operator guide's grace period and a changelog entry.
- `compose/`: a `stop_grace_period` in the example, which has none today.

Not affected:

- `kroxylicious-api`, the filters and the plugin APIs.
- `kroxylicious-kubernetes/kroxylicious-kubernetes-api`: no CRD change, and exposing `drainTimeout` and the hold is Future work.
- `kroxylicious-kubernetes/kroxylicious-admission`: the injected sidecar runs the same sequence with the default `0s` hold, because its only clients are the containers of its own pod, and its probes are design#PR_READINESS's concern.
- `kroxylicious-app`: the shutdown hook and the exit codes are unchanged.

## Compatibility

`drain` and `management.endpoints.admin` are additive and optional: a configuration without them produces today's management server and, with the default hold of `0s`, today's shutdown duration.
Every instance now reports not ready before it unbinds, visible only through the new `/readyz` and `kroxylicious_proxy_state`.
The proxy rejects unknown keys, so a configuration with the new keys needs a proxy that has them, and because the operator writes `drain.notReadyDelay` into every generated configuration, a `KROXYLICIOUS_IMAGE` override to an older proxy gives pods that fail at startup.
The operator guide and release notes say so, and gating the key on the operand image is the fallback, as design#PR_CONFIG_IDENTITY does for `metadata.revision`.
Under the operator, pods stay in Terminating about five seconds longer, the kubelet waits up to 45 seconds instead of 30 before killing one, and the first reconciliation after the upgrade rolls the pods.
The description of `shutdownQuietPeriod` in both guides changes to match the code, the setting's behaviour does not.

## Future work

- `drainTimeout` and the hold on the CRD: `5s` suits ClusterIP Services, and a `loadBalancer` ingress ([proposal 134](./134-shared-loadbalancer-service-config.md)) whose cloud load balancer drops a node only after its own checks may need more.
- An operator driven cordon, for example through a pod annotation, and a CRD toggle for the administrative operations.
- Hardening the administrative listener: a bearer token, TLS reusing the existing `Tls` types, or a loopback or Unix domain socket listener separate from the probe listener.
- Audit events for cordon, uncordon and drain under design PR 85, and coordination between `reconfigure()` and shutdown with design PR 117.
- Synthesised early responses for long polling consumers during a drain, a filter SPI addition that proposal 016 identifies.

## Rejected alternatives

### A `preStop` sleep instead of an in process hold

A `preStop` hook that sleeps is the usual Kubernetes workaround for the endpoint removal race.
Rejected because it exists on one platform only, so Podman and systemd deployments would need a different mechanism for the same step, and because an `httpGet` lifecycle handler only issues GET, so it could not call `POST /admin/drain` either.

### Unbinding the ports during an administrative drain

The shutdown path keeps the issue's literal order of not ready, unbind, drain.
For the administrative drain unbinding is rejected because uncordon would then have to rebind, which can fail when another process has taken the port.

### Cordon and drain as virtual cluster lifecycle transitions

Rejected because the 016 state machine has no way back from `draining`, and adding one would give a published state a second meaning.
A draining cluster is on its way out, while an administrative drain is an instance stepping aside with its configuration intact.
It would also show `draining` on `kroxylicious_virtual_cluster_state` for a cluster whose configuration has not changed, while the external layer reads the instance.
