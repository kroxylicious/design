# 154 - Metrics for negotiated TLS parameters

Administrators can configure which TLS protocols, cipher suites and named groups the proxy allows, but they cannot see what is actually negotiated on each connection.
This proposal adds two counters of opened connections, labelled with each connection's TLS parameters, on the client side per gateway and on the server side per target cluster.
They replace the existing connection counters, which are deprecated.
It also adds a per-connection log line that identifies the clients behind each count.
It addresses [kroxylicious#5197](https://github.com/kroxylicious/kroxylicious/issues/5197).

## Current situation

A client's traffic through the proxy passes over at least two separate connections, and each can use its own TLS settings:

- **Client to proxy:** the client connects to a *gateway*, a network entry point of a virtual cluster.
  The proxy acts as the TLS server.
  The settings come from the gateway's `tls`.
- **Proxy to server:** the proxy connects to the real Kafka cluster named in the virtual cluster's `target.cluster`.
  The proxy acts as the TLS client.
  The settings come from that cluster's `tls`.
  When the virtual cluster uses a router, the proxy may connect to several target clusters, each with its own `tls`.

```yaml
clusters:
  - name: demo-cluster
    bootstrapServers: kafka:9093
    tls: ...          # connection 2 (proxy → server)
virtualClusters:
  - name: demo
    target:
      cluster: demo-cluster
    gateways:
      - name: external
        sniHostIdentifiesNode: ...
        tls: ...      # connection 1 (client → proxy)
```

A virtual cluster can have several gateways, for example a plain-text one for internal clients and a TLS one for external clients, each with its own TLS settings.

The existing connection metrics, `kroxylicious_client_to_proxy_connections_total` and `kroxylicious_proxy_to_server_connections_total`, count connections by `virtual_cluster` and `node_id` (the broker the connection is for, or `bootstrap`).
They count connection attempts, including ones that later fail, and record nothing about TLS and nothing about the gateway.

The proxy does not log the negotiated TLS parameters either, and by default it logs nothing for each connection.
Today, the only way to see them is to raise the TLS debug level and read the trace output.

## Motivation

Administrators who plan to tighten their TLS configuration, for example by dropping TLS 1.2 or an old cipher suite, need to know the impact before making the change:

- Which protocols, cipher suites and named groups are clients and brokers actually using?
- Which allowed settings are no longer used, and can be removed?
- Which applications still rely on a setting that is about to be removed, so that their owners can be asked to upgrade?

[Proposal 144](https://github.com/kroxylicious/design/blob/main/proposals/144-pqc-support.md) (post-quantum cryptography support) makes this more important, as administrators move towards stricter protocols, cipher suites and named groups.
Metrics make this visible on a dashboard or in an alert, without debug logging.

The metrics only see connections that were established; for TLS, that means the handshake succeeded.
A client rejected because it shares no protocol or cipher suite with the proxy does not appear, so the metrics show what is in use among the allowed settings, not which clients are failing.
Failed connections are out of scope for this proposal.

## Proposal

### Metrics

Two counters of opened connections, each incremented once a connection is established:

| Metric | Labels |
|---|---|
| `kroxylicious_client_to_proxy_opened_connections_total` | `virtual_cluster`, `gateway`, `tls_protocol`, `tls_ciphersuite`, `tls_named_group` |
| `kroxylicious_proxy_to_server_opened_connections_total` | `virtual_cluster`, `target_cluster`, `tls_protocol`, `tls_ciphersuite`, `tls_named_group` |

A TLS connection is established once its handshake succeeds; a plain-text connection, as soon as it is active.
Plain-text connections are counted too, with empty `tls_*` labels, so one metric describes every connection.

The counters are named `opened` because they count connections that were opened, not connection attempts.
They replace the existing `kroxylicious_client_to_proxy_connections_total` and `kroxylicious_proxy_to_server_connections_total`, which are deprecated.

`tls_protocol`, `tls_ciphersuite` and `tls_named_group` use the standard JDK names, such as `TLSv1.3`, `TLS_AES_256_GCM_SHA384` and `X25519MLKEM768`.
These are the same names administrators use in the proxy's TLS configuration, so a value can be compared directly with the configured one.

### Label choices

Each metric is labelled with where its TLS settings come from.

- `gateway` (client side): TLS is configured per gateway, so this points to the configuration that produced the result.
- `target_cluster` (server side): upstream TLS comes from the `clusters` entry, not from the gateway.
  The value is the cluster's `name`.
  This also covers a virtual cluster that uses a router to reach several clusters with different TLS settings, and a cluster shared by several virtual clusters.
- `virtual_cluster` (both): matches every existing proxy metric and lets administrators filter by virtual cluster.

`node_id` is not used.
All brokers behind one gateway or cluster share the same TLS settings, so a per-broker breakdown adds series without adding information.
Per-broker visibility remains available from the `..._active_connections` gauges, which keep `node_id`.

### What is counted

Only established connections are counted.
A connection that fails before it is established, including one whose TLS handshake fails, is not.
Failed connections are left to a follow-up proposal.

Plain-text and TLS connections are both counted; plain-text connections have empty `tls_*` labels.

Cardinality is bounded but not necessarily small.
Label values come from configured names and from the protocol, cipher suite and named group names the JDK can negotiate.
With the default JDK 21 settings there are more than a hundred valid combinations of these for each gateway or target cluster, and several hundred if every supported setting is enabled.
In practice a deployment sees far fewer, because clients use a limited number of libraries and configurations, but the number of series grows with that variety.
As in the issue, the client address and the authenticated subject are deliberately left out of the metrics.
The log line below provides them instead.

### Named group

The named group is the key exchange algorithm of the handshake, such as `X25519MLKEM768`.
Reading it needs `ExtendedSSLSession.getNamedGroup()`, which JDK 28 adds ([JDK-8388519](https://bugs.openjdk.org/browse/JDK-8388519)) and which is currently in the JDK 28 early-access builds.
The project's runtime baseline is OpenJDK 21, with 25 preferred (see proposal 144), and neither has it.

The `tls_named_group` label is always present, as is the `tlsNamedGroup` field on TLS connection log lines, so the labels of a metric are the same on every JDK.
The proxy checks once, at startup, whether the running JDK provides this method:

- If it does, the value is the negotiated named group, or `none` if the handshake negotiated no named group.
- If it does not, the value is `not_available`.

An explicit `not_available` value is clearer in queries and aggregations than a missing label.
For plain-text connections the label is empty, like the other `tls_*` labels.

The named group is part of this design, but reading it is deferred.
The first implementation can report `not_available` for every connection; detecting the API and reporting the real group can be added later, by any contributor, without a new proposal.
This is tracked by [kroxylicious#5491](https://github.com/kroxylicious/kroxylicious/issues/5491).

### Identifying clients

The metrics show that some connections use, say, TLS 1.2, but not which clients made them.
For that, the proxy logs one line for every connection once it is established, whether or not it uses TLS:

- Logger: `kroxylicious.proxy.connection`.
- Level: `INFO` by default, set explicitly for this logger in the proxy's default Log4j2 configuration, which otherwise only sets `INFO` for `io.kroxylicious`.
  The level can be changed with the `KROXYLICIOUS_CONNECTION_LOG_LEVEL` environment variable; if that is not set, it follows `KROXYLICIOUS_APP_LOG_LEVEL`, like the rest of the proxy.
- When: after the TLS handshake for a TLS connection, or as soon as the connection is established for a plain-text one.
- Client side fields: `sessionId`, `virtualCluster`, `gateway`, `clientAddress`, and for TLS connections `clientCertificateSubject` (when the client presents a certificate), `tlsProtocol`, `tlsCipherSuite` and `tlsNamedGroup`.
- Server side fields: `sessionId`, `virtualCluster`, `targetCluster`, `serverAddress`, and for TLS connections `tlsProtocol`, `tlsCipherSuite` and `tlsNamedGroup`.

Using one logger for both kinds of connection keeps connection logging consistent; the TLS fields are simply absent when TLS is not used.

The logger name deliberately does not look like a class name.
It is a documented, user-facing name, so it should not change when code is refactored, and its form makes clear to anyone changing the code that the documentation depends on it.
The logger name, the message and its fields are treated as public API, because users will build filters, alerts and log parsing on them.

Examples, using the default text log format:

```
INFO  kroxylicious.proxy.connection - Client connection established {clientAddress=10.0.4.17:51432, gateway=external, sessionId=7f3c..., tlsCipherSuite=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, tlsNamedGroup=not_available, tlsProtocol=TLSv1.2, virtualCluster=demo}
INFO  kroxylicious.proxy.connection - Client connection established {clientAddress=10.0.7.3:40118, gateway=internal, sessionId=9a1e..., virtualCluster=demo}
```

`clientAddress` is the client's own address: when the gateway uses the PROXY protocol, it is the source address reported by the load balancer, which the proxy receives at the start of the connection.

The level is `INFO` because Kafka client connections are long-lived.
By the time an administrator sees an unexpected value in the metrics, the connection has usually already been established, so a line logged at a lower level would be missed until the client reconnects.

The line is written once, when a connection is established, so the logs only show clients that connected within the log retention window.
Metrics are usually kept for longer, and Kafka connections can stay open for weeks, so a counted connection may no longer have a matching log line.
Keeping these lines for longer, for example in their own file, reduces this gap.

By default, the lines go to standard output with the other proxy logs, including on Kubernetes.
On bare metal, setting the `KROXYLICIOUS_CONNECTION_LOG_FILE` environment variable writes them to that file instead: a separate file, as nginx allows for its `access.log`, but in the proxy's normal log format (text or JSON).
This works like the existing `KROXYLICIOUS_LOG_FORMAT` setting of the proxy's default Log4j2 configuration.
Because the lines have their own logger, they can also be filtered or turned off without affecting other proxy logs, for example with `KROXYLICIOUS_CONNECTION_LOG_LEVEL=OFF`, which also works on Kubernetes.

Other details that identify a client only become known later in the connection.
The `sessionId` field links the connection log line to the proxy's later log lines for the same connection, such as the SASL identity logged when a SASL filter is configured.
The proxy does not currently log the Kafka client ID.
The documentation will explain how to trace a connection back to the application that made it.

This overlaps with the audit logging proposal ([design#85](https://github.com/kroxylicious/design/pull/85)), whose `ClientConnect` and `ServerConnect` actions cover the same events.
This proposal does not depend on it; the connection logging can be revised to fit audit logging when that lands.

## Future extensions

Once the project's minimum Java version provides `ExtendedSSLSession.getNamedGroup()`, the startup check can be removed and `not_available` will no longer be reported.

A broader `KROXYLICIOUS_OPERATIONAL_LOG_LEVEL`, covering all operational loggers under `kroxylicious.*`, could later replace `KROXYLICIOUS_CONNECTION_LOG_LEVEL`; that belongs in a separate proposal.

Failed connections, and an `authentication` label, are left to a follow-up proposal.
Failures happen at different stages (before the ClientHello, unknown SNI, TLS handshake, authentication), and each stage knows different labels.
The follow-up should reuse the label shape of the opened counters.

## Testing

- Unit tests for the new metrics and the connection log line, for both TLS and plain-text connections.
- Integration tests that make TLS and plain-text connections, with known protocol and cipher suite settings on both sides, and check the reported metric values, labels and log fields.
- Tests that the deprecated connection counters keep working until they are removed.
- Named group tests check for `not_available` on JDKs without the API, and for the negotiated group on JDKs that provide it.

## Affected/not affected projects

**Affected:**

- `kroxylicious` proxy runtime: the two opened-connection counters, the deprecation of the existing connection counters, the connection log line, and the opt-in log file setting and the connection logger's level in the default Log4j2 configuration.
- Proxy documentation: the metrics reference, including the deprecation, and how to find the clients behind a metric using the log line.

**Not affected:**

- The proxy configuration format.
- The Kubernetes Operator and its custom resources.
- The filter API.
- Existing metrics other than the two deprecated connection counters.

## Compatibility

The new counters, the log line and the optional logging environment variables are additive, and there are no proxy configuration changes.
The connection log line's logger name and fields become public API, so later changes to them need the same care as changes to metrics.

The existing `kroxylicious_client_to_proxy_connections_total` and `kroxylicious_proxy_to_server_connections_total` counters are deprecated.
They keep working unchanged, are documented as deprecated, and will be removed in a later release.
Users should move dashboards and alerts to the opened counters before then.
The new counters differ in two ways: they count established connections rather than attempts, and they have no `node_id` label.
Per-broker visibility remains available from the `..._active_connections` gauges.
The `tls_named_group` label is always present; its value is `not_available` until the proxy runs on a JDK that provides the API and the named group is implemented.

## Rejected alternatives

### A `node_id` label

This would match the existing connection metrics.
It was rejected because every broker behind a gateway or cluster uses the same TLS settings, so it adds series without adding information.

### A `gateway` label on the proxy-to-server metric

The issue suggests `virtual_cluster` and `gateway` on both metrics.
It was rejected for the server side because the gateway does not determine upstream TLS settings; the target cluster does.

### `_info` metric names

The issue names the metrics `kroxylicious_client_to_proxy_tls_connection_info` and `kroxylicious_proxy_to_server_tls_connection_info`.
By convention, an `_info` metric has a constant value of 1, but these are counters, so they follow the `_total` naming of the existing connection counters.

### Separate TLS-only metrics

An earlier version of this proposal added `kroxylicious_client_to_proxy_tls_connections_total` and `kroxylicious_proxy_to_server_tls_connections_total` alongside the existing connection counters.
It was rejected because the names were close to the existing counters while counting something different, which would confuse users looking for connection counts.

### TLS labels on the existing connection counters

This would keep a single metric name and avoid a deprecation.
It was rejected because the existing counters count connection attempts and are incremented before the TLS parameters are known.
Adding the labels would change what they count while keeping the same name, and their `node_id` label would multiply the series.

### An `authentication` label

This would show how each client authenticated.
It was rejected for now because a counter's labels are fixed when it is incremented, and SASL authentication completes several requests after the connection is established, and is only known when a SASL filter is configured.
SASL outcomes are also already counted by `kroxylicious_client_auth_total`.
It is left to the follow-up proposal on failed connections.

### Client identity as metric labels

Labelling the metrics with the client address, client ID or authenticated subject would identify clients directly.
It was rejected because these values are unbounded and would cause a cardinality explosion; the log line provides them instead.

### Logging connections at `DEBUG`

This would keep the default logs quieter.
It was rejected because long-lived connections would already have been established before an administrator raised the level, so the clients to upgrade would not appear.

### Logging only TLS connections

This would keep the log line focused on TLS.
It was rejected because connection logging should be consistent whether or not TLS is used.

### Writing a separate log file by default

Like an nginx `access.log`, this would keep connection lines apart from other logs.
It was rejected as a default because on Kubernetes there is no suitable filesystem to write to.
Bare-metal users can opt in to a separate file instead.

### Omitting `tls_named_group` when the JDK lacks the API

This would avoid a label whose value is `not_available` on every runtime the project supports today.
It was rejected because a missing label shows up as an empty value in aggregations, and the metric's labels would then differ between JDKs; an explicit `not_available` is clearer.

### Other ways to get the named group on Java 21

- **Read the group from the handshake bytes** (the ServerHello `key_share` in TLS 1.3, or the ServerKeyExchange in TLS 1.2): possible, but it adds TLS-parsing code the project must maintain, on the setup path of every TLS connection.
- **Reflection into JDK internals (`sun.security.ssl`):** needs `--add-opens` and may break with any JDK update.
- **JDK Flight Recorder (`jdk.TLSHandshake` event):** on JDK 21 the event has no named group field.
  JDK 28 adds one, but the event is off by default, cannot be linked to a gateway or virtual cluster, and is a diagnostics tool rather than a metrics source.
- **Switching to the OpenSSL TLS provider:** OpenSSL can report the group, but changing the proxy's TLS provider is far too large a change for a metrics feature.
