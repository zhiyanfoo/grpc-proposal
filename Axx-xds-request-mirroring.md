Axx: xDS request mirroring with asynchronous mirror workers
----
* Author(s): TBD
* Approver: TBD
* Status: Draft
* Implemented in: Go (prototype)
* Last updated: 2026-12-22
* Discussion at: TBD

## Abstract

This proposal adds xDS request mirroring for unary and streaming RPCs. The
client sends each selected mirror a copy of the request. The primary RPC
can proceed while a mirror connects, writes the request, or waits for a
response.

## Background

The xDS protocol already supports traffic mirroring [specification](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html#envoy-v3-api-msg-config-route-v3-routeaction-requestmirrorpolicy).

Mirroring is best effort. The application receives the primary response.
gRPC discards mirror responses and makes at most one attempt per mirror.

## Proposal

### `RequestMirrorPolicy` configuration

Each entry in `request_mirror_policies` specifies a mirror destination, how
often to select it, how to modify the mirrored request, and an optional timeout.

| Field | Proposed gRPC support | Overview |
| --- | --- | --- |
| [`cluster`](#cluster) | Supported | Names the destination cluster for mirrored RPCs. |
| [`runtime_fraction`](#runtime_fraction) | Partial | Sets the probability of selecting this mirror. Defaults to 100% when omitted. |
| [`timeout`](#timeout) | Partial | Limits the lifetime of a mirrored RPC without extending the primary RPC’s deadline. |
| [`disable_shadow_host_suffix_append`](#disable_shadow_host_suffix_append) | Supported | Disables the default `-shadow` suffix on the mirrored request’s authority. |
| [`host_rewrite_literal`](#host_rewrite_literal) | Supported | Sets the mirrored request’s authority to an exact value. |
| [`request_headers_mutations`](#request_headers_mutations) | Partial | Removes, appends, or overwrites request headers in the configured order. |
| [`cluster_header`](#cluster_header) | Unsupported | Selects a mirror cluster from a request header. |
| [`trace_sampled`](#trace_sampled) | Ignored | Controls trace sampling for the mirrored request in Envoy. |
| [`stat_prefix`](#stat_prefix) | Ignored | Supplies a prefix for Envoy’s per-policy mirror statistics. |

gRPC treats a field marked **Ignored** as if it were absent and still applies
the rest of the mirror policy. gRPC skips a policy that specifies only
`cluster_header` as its destination. If a policy sets both `cluster` and
`cluster_header` or sets neither, gRPC rejects the route configuration.

#### `cluster`

Set `cluster` to the name of the xDS cluster that should receive the mirror.
The route selects the primary cluster independently. If the mirror cluster is
missing from the RPC’s configuration snapshot or has a discovery error, gRPC
skips that mirror and the primary RPC proceeds.

#### `runtime_fraction`

gRPC uses `runtime_fraction.default_value` to select the mirror. For example,
a `numerator` of `10` and a `denominator` of `HUNDRED` give each eligible RPC a
10% chance of selection. Omitting `runtime_fraction` selects every eligible
RPC. gRPC ignores `runtime_fraction.runtime_key`.

The policies on a logical RPC [share one random draw](#mirror-policies-share-one-random-draw).
Each policy compares that draw with its own fraction. The selection applies
to the entire stream. Primary retries reuse it without starting more mirrors.

#### `timeout`

Set `timeout` to limit how long a mirrored RPC can remain active. The mirror
must finish before its timeout expires or the primary RPC’s deadline passes,
whichever comes first. For example, if the primary RPC has 10 seconds
remaining and the mirror timeout is 2 seconds, the mirror has 2 seconds to
complete.

Omitting `timeout` or setting it to zero preserves the primary RPC’s deadline.
In either case, if the primary has no deadline, the mirror has none either.
A negative or invalid duration causes gRPC to reject the route configuration.

When the timeout expires, gRPC cancels that mirror. The primary RPC and other
mirrors continue unaffected.

gRPC follows [Envoy’s timeout semantics](https://github.com/envoyproxy/envoy/pull/49153)
with one exception. If the primary RPC has an earlier deadline, the mirror
respects that deadline. A mirror policy cannot extend or disable the primary
RPC’s deadline.

#### `disable_shadow_host_suffix_append`

By default, gRPC appends `-shadow` to the host portion of the request
authority, preserving the port. For example, `payments:443` becomes
`payments-shadow:443`. When this field is `true` and the mirror policy has
no `host_rewrite_literal`, the mirror preserves the request authority.
The source value is the channel authority, including an override such as
Go's `grpc.WithAuthority`, after any literal rewrite on the primary route.

#### `host_rewrite_literal`

Set this field when the mirror destination expects a specific authority. For
example, `host_rewrite_literal: payments-test` sets the mirror's authority
to `payments-test` before transport selection. A literal rewrite implicitly
disables the shadow suffix. The `cluster` field still determines the
destination.
[Envoy field definition](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html#envoy-v3-api-field-config-route-v3-routeaction-requestmirrorpolicy-host-rewrite-literal)

#### `request_headers_mutations`

After the request filters run, gRPC applies the supported mutations in order
to each mirror’s copy of the outgoing request metadata.

| Mutation | Effect on the mirror’s outgoing metadata |
| --- | --- |
| `remove` | Removes all values of the named header. |
| `append` with `APPEND_IF_EXISTS_OR_ADD` | Appends the configured value, or creates the header if absent. This is the [default when `append_action` is omitted](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/core/v3/base.proto.html#envoy-v3-api-field-config-core-v3-headervalueoption-append-action). |
| `append` with `OVERWRITE_IF_EXISTS_OR_ADD` | Replaces all existing values with the configured value, or creates the header if absent. |

Other providers may modify the metadata later. For example, a load balancer
may add headers for the selected backend, and a credential provider may add an
`authorization` header even if a mirror mutation removed it.

For now, mirror header writes support only `header.raw_value`.

gRPC skips unsupported entries, including `remove_on_match` and other
`append_action` values. The policy stays active and gRPC applies the remaining
supported entries in order.
[Envoy header mutations](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/common/mutation_rules/v3/mutation_rules.proto.html#envoy-v3-api-msg-config-common-mutation-rules-v3-headermutation)

For supported entries, gRPC applies A102’s header validation rules. Each
header name and value has a 32,768-byte limit. Protected names include `host`,
names beginning with `grpc-`, and pseudo-headers such as `:authority`.
A validation failure in a supported entry causes gRPC to reject (NACK)
the xDS resource.
[A102 header representation](A102-xds-grpc-service.md#header-representation)

#### `cluster_header`

Envoy can read the mirror cluster name from the request header named by this
field. gRPC supports only a statically named mirror destination via `cluster`.

#### `trace_sampled`

gRPC ignores this field. When creating a mirror attempt span, gRPC sets
`grpc.client.is_mirror=true` so the configured trace sampler can identify it.
[Existing RPC metrics and tracing](#existing-rpc-metrics-and-tracing)

#### `stat_prefix`

gRPC ignores `stat_prefix` and uses fixed names for its mirror metrics. Two
earlier gRFCs establish this precedent. A93 ignores `stat_prefix` in the xDS
external processing filter, and A102 ignores `google_grpc.stat_prefix` in
`GrpcService`. [A93 top-level configuration](A93-xds-ext-proc.md#top-level-configuration)
and [A102 proto validation](A102-xds-grpc-service.md#grpcservice-proto-validation).

Applications can group mirror metrics by destination using the
`grpc.mirror.cluster` label. [Mirror lifecycle metrics](#mirror-lifecycle-metrics)

### Configuring the streaming mirror queue in grpc-go

The grpc-go prototype allows **eight pending messages per mirror stream**,
in addition to the message being written. This limit is fixed. Unary and
server-streaming RPCs send a single request message, so they use at most
one queue slot.

The proposed `WithMaxPendingMessagesPerMirrorStream` channel option would
let applications adjust this limit. The public API is deferred pending
feedback from grpc-go maintainers. A nonpositive value would use the
default. See the [streaming queue experiment](#addendum-streaming-queue-experiment)
for the tradeoff between burst capacity and memory use.

With the proposed API, an application could allow 16 pending messages per
mirror stream on a channel.

```go
conn, err := grpc.NewClient("xds:///payments",
    grpc.WithTransportCredentials(creds),
    grpc.WithMaxPendingMessagesPerMirrorStream(16),
)
```

### Example xDS configuration

This route selects 10% of RPCs to `primary-cluster` for mirroring to
`shadow-cluster`. Each mirrored request preserves the request authority
and receives the three listed header mutations.

```yaml
name: service-routes
virtual_hosts:
  - name: service
    domains: ["*"]
    routes:
      - match:
          prefix: "/"
        route:
          cluster: primary-cluster
          request_mirror_policies:
            - cluster: shadow-cluster
              runtime_fraction:
                default_value:
                  numerator: 10
                  denominator: HUNDRED
              disable_shadow_host_suffix_append: true
              request_headers_mutations:
                - append:
                    header:
                      key: x-mirrored-request
                      raw_value: "dHJ1ZQ==" # Base64 for "true".
                    append_action: OVERWRITE_IF_EXISTS_OR_ADD
                - append:
                    header:
                      key: x-mirror-tag
                      raw_value: "c2hhZG93" # Base64 for "shadow".
                    append_action: APPEND_IF_EXISTS_OR_ADD
                - remove: x-primary-only
```

## Design principles

* The primary can send each message as soon as its own transport is ready.
* A slow or failed mirror does not block the primary or consume capacity
  in other mirror clusters.
* Mirror delivery is best effort.

## Design decisions

### The resolver skips mirrors without a usable cluster

gRPC checks discovery once, using the configuration snapshot for the RPC. If
the mirror cluster is still being discovered or discovery has failed, gRPC
skips that destination for this RPC. A later update can make it eligible for
subsequent RPCs. Once the cluster configuration is available, a mirror can
start even if it still needs to establish a connection.

### Mirror writes run independently

The primary hands each serialized message to each active mirror worker
and continues with its own send. For a unary RPC, the worker holds the
single request until it can write it.

### Streaming mirrors queue pending messages

A caller can send its next message while a mirror is still writing the previous
one. A queue absorbs short delays so the worker can catch up and deliver the
pending messages in order. In the
[streaming queue experiment](#addendum-streaming-queue-experiment), allowing one
message to wait increased the number of mirrors that received every message
from 214 to 248 out of 300.

The queue limit applies separately to each mirror stream.
A larger queue can absorb a longer burst. A smaller queue limits how many
messages a lagging mirror can retain. If another message arrives when the
mirror's queue is full, gRPC drops the new message. The worker keeps
sending queued messages and accepts new messages as slots open up. The mirror
backend may see gaps in the message sequence and still receive a normal end
of stream.

The limit counts messages waiting to be written. As soon as the mirror worker
takes a message, another can use its slot. Closing the request stream needs
no slot, so the worker can send the remaining messages in order and then
close the mirror’s send side.

### Limiting concurrent mirror RPCs per cluster

The queue limits how many messages can wait on one mirror. If a backend
never responds, each new primary RPC can still leave another mirror worker
waiting indefinitely. To limit how many workers accumulate, each grpc-go
channel uses a `ClusterLimiter` to decide which mirrors can start.

All routes and policies on the channel that mirror to the same xDS cluster
share a pool of slots. Each cluster starts with **32 slots** to accommodate
mirrors that take longer than their primaries. Each policy that passes
sampling for that cluster adds **2 slots** until its primary RPC finishes,
even if discovery is still pending. The grpc-go prototype hardcodes both
values for now.

For example, suppose two active primary RPCs select mirrors for the same
cluster. Two policies pass sampling on the first RPC and one on the second.
The three selections raise the limit to 38 slots. Each mirror uses one
slot. When the first primary finishes, the limit drops to 34.

Before starting a worker, gRPC tries to reserve a slot. At capacity, gRPC
skips the new mirror without waiting or retrying. The primary and mirrors
to other clusters continue independently. Each worker holds its slot until
cleanup, even if its primary finishes first.

### A mirror can finish independently after the request ends

gRPC propagates caller cancellation to mirrors on a best-effort basis. When
gRPC observes cancellation for a mirror, it skips the mirror if it has yet to
launch or cancels it if gRPC has yet to queue the end of the request. Once
gRPC queues the end of the request, the mirror may finish independently, even
if it is still waiting for a connection.

Because gRPC observes cancellation asynchronously, a mirror may start after
the caller cancels. If the end of the request is queued before gRPC observes
cancellation for that mirror, the worker may still send its queued messages
and finish.

**Unary RPCs.** Once the mirror has its copy of the single request message,
it can finish even if the caller cancels while waiting for a response or the
primary returns first.

**Streaming RPCs.** On a bidirectional stream, the caller can send one message,
wait for a response, and then send more messages. If gRPC observes caller
cancellation or primary completion before the caller finishes sending, it
cancels the mirror. Once the caller finishes sending (for example, with
`CloseSend()` in Go) and gRPC queues that end-of-stream signal for the mirror,
the mirror may finish independently.

Each mirror inherits the primary RPC’s deadline, if any. A [mirror timeout](#timeout)
can impose an earlier deadline. Closing the channel cancels every unfinished mirror.

Envoy also uses request completion to decide which mirrors to cancel. Its
router stops tracking a shadow after forwarding the end of the request. If
the downstream stream ends earlier, the router cancels the shadows it still
tracks.

### Mirror policies share one random draw

For each logical RPC, gRPC draws a single integer uniformly from 0 through
999,999 and selects every policy whose fraction in millionths exceeds that
value. Policies with equal fractions select the same RPCs. For example,
if one policy selects 10% of RPCs and another selects 50%, every RPC
selected by the first also passes sampling for the second. Each selected
policy can start a separate mirror, even when both target the same cluster.

If all policies specify 0% or 100%, gRPC needs no random draw.

### Each mirror gets at most one attempt

Each selected mirror gets at most one attempt. Retrying the primary RPC
neither launches another mirror nor replays messages into an existing one.

### Mirror authority follows Envoy's rewrite semantics

The mirror policy applies to the channel authority after any primary route
literal rewrite. This follows Envoy's mirror authority rules.
[Envoy mirror policy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html#envoy-v3-api-msg-config-route-v3-routeaction-requestmirrorpolicy)

For `xds:///my-server` with no primary route rewrite, the mirror sends these
HTTP `:authority` values.

| Mirror policy | Channel default | `grpc.WithAuthority("my-custom-authority")` |
| --- | --- | --- |
| Default suffix | `my-server-shadow` | `my-custom-authority-shadow` |
| Suffix disabled | `my-server` | `my-custom-authority` |
| Literal rewrite | `my-server-experiment` | `my-server-experiment` |

The **Literal rewrite** row sets `host_rewrite_literal: my-server-experiment`
on the mirror policy, which automatically disables the shadow suffix. With
the default channel settings above, the primary receives `my-server` and
the mirror receives `my-server-experiment`.

With `host_rewrite_literal: my-routed-server` on the primary route, the
default mirror policy sends `my-routed-server-shadow`.

`CallAuthority` is ignored for mirror policies.

### Memory usage during failures

gRPC checks discovery and the
[per-cluster limit](#limiting-concurrent-mirror-rpcs-per-cluster) before
starting a worker. If discovery has no usable cluster configuration or
the cluster has no free slot, gRPC skips the mirror without retaining any
request payload for it. Once a mirror starts, where it stalls determines
what it keeps in memory.

- **Waiting to connect or write.** A mirror can keep the serialized payload
  alive after the primary finishes. The primary and its mirrors share those
  bytes. A stalled unary mirror can hold its single request. A streaming
  mirror can hold several messages, including the one currently being written.
  A stalled worker can keep its queued messages while gRPC drops newer ones.
  When the mirror fails, it releases queued payloads and the writer releases
  its reference when the write returns.
- **Waiting for a response.** Once the request has been written, the mirror
  releases its references to the request payloads. Its worker, context, and
  transport stream can remain active. If the mirror has no deadline, a
  backend that never finishes responding can keep that state alive until the
  channel closes or the transport fails.

The per-cluster limit is best effort. The limiter checks capacity only
when reserving a slot. A primary can finish immediately afterward, lowering
the limit. The limiter never cancels existing mirrors, so a stalled cluster
can remain above its limit indefinitely.

For example, suppose a burst leaves 40 mirrors running. Four active
primaries each selected one mirror for the cluster. When three primaries
finish, the limit drops from 40 to 34. All 40 mirrors keep their slots.
While the limit stays at 34, gRPC skips new mirrors to that cluster until
fewer than 34 slots are in use.

These limits cannot guarantee a fixed memory bound. Message sizes vary,
and each channel tracks its own set of mirror clusters. A
[mirror timeout](#timeout) limits how long a stalled mirror can hold its
slot and resources.

## Implementation overview

The xDS client parses the mirror policies from the route configuration. The
resolver stores the effective policies on each route in its config selector.
It subscribes dynamically to mirror-only clusters and includes their load
balancer entries in the generated service config.

For each outgoing RPC, the resolver evaluates the matched route's mirror
policies using a shared draw. A sampled destination is eligible if the RPC's xDS
snapshot contains a usable cluster configuration and the resolver has an
active entry for that cluster. The resolver puts the eligible destinations
and the number of sampled policies per cluster in `RPCConfig.Mirroring`.
If no policy passes sampling, the resolver omits the plan and the primary
bypasses the limiter.

Before request filters run, the stream wrapper calls `TrackPrimaryRPC` with
the selection counts. The returned `PrimaryRPCTracker` tracks the primary's
contribution to each cluster's limit. When the primary finishes, the wrapper
calls the tracker's `Finish` method to remove those contributions, even if
a filter ended the RPC before creating the primary `clientStream`.

When the filter chain creates the primary `clientStream`, the stream claims
the pending plan if it is still available. It starts one worker for each
destination that obtains a slot. A `mirroring.Fanout` distributes each
serialized request message to the active mirrors. The primary continues
with its own send while each worker writes independently.

## Implementation details

### Parsing mirror policies

In grpc-go, `xdsresource.RouteConfigUpdate`, `xdsresource.VirtualHost`, and
`xdsresource.Route` each store a list of parsed mirror policies. These
lists come from `request_mirror_policies` on `RouteConfiguration`,
`VirtualHost`, and `RouteAction`, respectively.

```go
type RequestMirrorPolicy struct {
    Cluster string
    // Sampling fraction normalized to the range [0, 1,000,000].
    FractionPerMillion uint32

    DisableShadowHostSuffixAppend bool
    HostRewriteLiteral            string

    // Supported header mutations in configuration order.
    RequestHeaderMutations []mirroring.HeaderMutation

    // Zero preserves the primary deadline, if any.
    Timeout time.Duration
}

type RouteConfigUpdate struct {
    // Existing fields...
    RequestMirrorPolicies []*RequestMirrorPolicy
}

type VirtualHost struct {
    // Existing fields...
    RequestMirrorPolicies []*RequestMirrorPolicy
}

type Route struct {
    // Existing fields...
    RequestMirrorPolicies []*RequestMirrorPolicy
}
```

#### Sampling fraction rules

The parser normalizes `runtime_fraction.default_value` to millionths,
which represents all three Envoy fractional-percent denominators exactly.
Omitting `runtime_fraction` selects 100% (1,000,000 millionths). If
`runtime_fraction` is present, the parser requires `default_value` and
rejects the route configuration (NACK) if it is missing. An explicitly
empty `default_value` has a zero numerator and selects 0%.
[Envoy runtime fraction](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/core/v3/base.proto.html#envoy-v3-api-field-config-core-v3-runtimefractionalpercent-default-value)

Before converting to millionths, the parser caps the numerator at the
denominator. For example, `101/HUNDRED` selects 100%.
[Envoy fractional percentage](https://www.envoyproxy.io/docs/envoy/latest/api-v3/type/v3/percent.proto.html#envoy-v3-api-field-type-v3-fractionalpercent-denominator)

### Selecting mirror destinations

The resolver uses the most specific nonempty `request_mirror_policies` list
in the xDS configuration. It checks the route's `RouteAction` first, then
the `VirtualHost`, then the `RouteConfiguration`. If all three lists are
empty, the route has no mirrors. If the chosen list contains only unsupported
`cluster_header` policies, the route also has no mirrors. That list still
overrides its parent. The resolver stores the effective policies on the route.
[Envoy policy inheritance](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route.proto.html#envoy-v3-api-field-config-route-v3-routeconfiguration-request-mirror-policies)

`SelectConfig` selects the primary cluster using the route's existing
selection logic. Mirror sampling is independent of the primary cluster
choice. The resolver checks each sampled destination against this RPC's
discovery snapshot and the resolver's active cluster entries.

When at least one policy passes sampling, the resolver passes a
`*mirroring.Plan` to the RPC layer in `RPCConfig.Mirroring`.
`SelectionsByCluster` counts how many policies passed sampling for each
cluster before discovery checks. For each eligible destination, the plan
also includes a cluster reference, authority settings, ordered header
mutations, and an optional timeout.
Primary retries reuse the original selection. Configuration updates apply
to subsequent RPCs.
[A31 config selector](A31-xds-timeout-support-and-config-selector.md)

### Tracking mirror clusters

Mirror destinations use the existing cluster and endpoint configuration
types. The resolver tracks mirror-only clusters through `SubscribeToCluster`
and can publish a route while their discovery is pending. A cluster also
named as a primary destination keeps its usual role as a prerequisite for
publication.

### Channel connectivity and reporting

A channel can report `READY` even when the cluster selected for a particular
RPC is unavailable. For example, xDS routes can direct RPCs on the same
channel to different clusters based on the request path or headers. As
described in [gRFC A28](https://github.com/grpc/proposal/blob/master/A28-xds-traffic-splitting-and-routing.md#L291-L294),
the channel aggregates connectivity across child policies. A single ready
cluster is enough for the channel to report `READY`.

For simplicity, the grpc-go prototype includes mirror-only clusters in this
aggregation. Excluding them would require the xDS cluster manager to track
which children serve primary traffic as routes change and count only those
children when reporting channel connectivity.

As a result, a ready mirror can cause a blocking dial to return successfully
before any primary cluster is ready. In grpc-go, `grpc.Dial`, `grpc.DialContext`,
and the `grpc.WithBlock()` option are deprecated. Per-RPC wait-for-ready
behavior is unchanged.

### Per-RPC mirror state

While the route’s request filters run, gRPC holds a cluster reference for each
eligible mirror. If a filter finishes the RPC before creating the primary
stream, gRPC releases those references. Caller cancellation or channel shutdown
can also release them before the mirrors start.

When the primary stream is created, `PrimaryRPCTracker.TryNewStream` tries
to reserve a slot for each eligible mirror. If the primary has already
finished or the cluster is at capacity, gRPC releases the cluster reference.
Only a rejection due to capacity increments
[`grpc.client.mirror.admission_rejected`](#mirror-lifecycle-metrics).
Each admitted mirror starts a worker using the context passed through the
filters. It gets its own copy of the outgoing metadata, its own write queue,
and independent cancellation. The primary queues messages and the end of
the request before retry handling, so primary retries cannot duplicate
mirrored messages.

Each mirror uses the primary’s call settings but makes a single fail-fast
attempt even when the primary uses wait-for-ready. The load balancer can
still supply an explicit `:authority`. The worker writes queued messages
in order while a reader discards responses. Together they use one mirror
RPC slot. Once both finish, cleanup releases the cluster reference and
the slot.

## Observability

### Mirror lifecycle metrics

These metrics are experimental and off by default.

| Name | Type | Unit | Description |
| ---- | ---- | ---- | ----------- |
| `grpc.client.mirror.sampled` | Counter | `{mirror}` | Increments once per mirror policy per logical RPC when the policy passes sampling, before the resolver checks discovery. |
| `grpc.client.mirror.no_usable_cluster` | Counter | `{mirror}` | Sampled mirrors that the resolver could not start because it lacked a usable cluster. |
| `grpc.client.mirror.admission_rejected` | Counter | `{mirror}` | Increments once per sampled mirror skipped because the cluster has no free mirror RPC slot. |
| `grpc.client.mirror.started` | Counter | `{mirror}` | Mirror executions launched, including executions that fail before creating an RPC attempt or transport stream. |
| `grpc.client.mirror.messages_dropped` | Counter | `{message}` | Increments for each request message dropped because its mirror queue is full. |
| `grpc.client.mirror.duration` | Histogram | `s` | Time from worker launch through attempt completion and release of the destination reference. |
| `grpc.client.mirror.queue_peak_bytes` | Histogram | `By` | Peak total size of framed messages waiting for the mirror worker, recorded when the mirror finishes. A message stops counting when the worker takes it for writing. |

`sampled` and `started` follow [Envoy’s mirror policy statistics](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter.html#config-http-filters-router-mirror-stats)
and gRPC’s [`grpc.client.attempt.started`](A66-otel-stats.md#client-per-attempt-instruments).

A policy that passes sampling increments `sampled` once. What happens next
determines which other counters increment.

- If discovery has no usable cluster, gRPC increments `no_usable_cluster`.
- If the [per-cluster limit](#limiting-concurrent-mirror-rpcs-per-cluster)
  prevents the mirror from starting, gRPC increments `admission_rejected`.
  Two policies rejected for the same cluster count as two rejections.
- If a filter finishes the primary RPC before gRPC attempts to reserve a
  slot, only `sampled` increments for an eligible mirror.
- If the mirror starts, gRPC increments `started` and reports duration and
  peak queue bytes when it finishes.

`messages_dropped` counts individual messages dropped by a running mirror
because its queue is full. If two mirrors drop the same request message,
each drop counts separately. A rejected mirror never creates a queue.

#### Metric labels

- **All mirror lifecycle metrics**
  - `grpc.target` is required and identifies the client channel's target.
  - `grpc.mirror.cluster` is required and identifies the configured mirror
    cluster by its xDS resource name.
- **`grpc.client.mirror.duration`**
  - `grpc.status` is required and records the terminal RPC status. It can be
    `OK` even when gRPC dropped messages.
  - `grpc.mirror.result` is required. Its value is `buffer_limit` if the mirror
    dropped at least one message because its queue was full, or `completed`
    otherwise.
- **`grpc.client.mirror.no_usable_cluster`** requires `grpc.mirror.skip_reason`.
  - `discovery_pending` means the configuration snapshot has no cluster
    result or no cluster configuration yet.
  - `discovery_error` means the cluster result contains a discovery error.
  - `cluster_unavailable` means cluster configuration exists, but the resolver
    cannot find the corresponding active cluster entry.

### Existing RPC metrics and tracing

For mirrored requests, gRPC sets `grpc.client.is_mirror=true` on OpenTelemetry
client attempt metrics. Mirror attempt spans carry the same attribute at
creation and retain the primary call's trace context. Each mirror tracks its
own attempt count, so its activity leaves the primary's retry count unchanged.
Custom grpc-go stats handlers can identify mirrors through `stats.RPCTagInfo.IsMirror`.

## Addendum: Streaming queue experiment

Consider a client uploading a file in chunks. It sends the next chunk as soon
as the primary acknowledges the previous one. Each server processes and
acknowledges a chunk before reading the next. If the primary acknowledges
quickly while the mirror is still processing a chunk, the client can send
more data before the mirror reads again. Normal variation in processing times
can create enough of a backlog to fill the mirror's HTTP/2 receive window and
stall the worker's writes. The queue gives new chunks somewhere to wait
while the primary continues.

We tested this pattern with a bidirectional RPC carrying 128 chunks of 128 KiB
each. The primary and mirror ran on separate gRPC servers over loopback with
grpc-go’s default HTTP/2 settings. Both servers independently drew each
chunk’s processing delay from the same lognormal distribution (median 1.5 ms,
95th percentile about 5 ms), capped at 20 ms. Either server could finish a
given chunk first. The client waited 5 ms after opening each stream before
sending its first chunk. We ran three trials of 100 streams per setting,
using the same generated delays across settings.

| Mirror behavior | Complete mirror streams |
|---|---:|
| Direct handoff (no pending messages) | 214 of 300 (71.3%) |
| Allow one message to wait | 248 of 300 (82.7%) |
| Allow up to four messages to wait | 292 of 300 (97.3%) |

A mirror counted as complete only if it received every chunk in order and
the RPC finished successfully. All 900 primary uploads completed. The
earlier prototype used for these trials canceled a mirror at the first
overflow. The current prototype drops the new message and keeps the
stream open.

In this experiment, four waiting slots could retain up to 512 KiB of chunk
payloads per stream, in addition to the chunk being written. The current
eight-slot queue could retain up to 1 MiB of pending payloads at the same
chunk size. The experiment did not measure delivery with eight slots.
