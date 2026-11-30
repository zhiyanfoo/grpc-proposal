Axx: xDS request mirroring
----
* Author(s): TBD
* Approver: TBD
* Status: Draft
* Implemented in: Go (prototype)
* Last updated: 2026-11-30
* Discussion at: TBD

## Abstract

We are adding support for traffic-mirroring via xDS. We propose supporting mirroring for both
unary RPCs and bidirectional streaming RPCs.

## Background

The xDS protocol already supports traffic mirroring [specification](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html#envoy-v3-api-msg-config-route-v3-routeaction-requestmirrorpolicy).

The mirroring policy is best-effort. The mirrored requests are fire-and-forget and not retried.
Mirrored responses are not returned to the application. This limits the impact of mirroring on
the primary request path,

## Proposal

### `RequestMirrorPolicy` configuration

Each entry in `request_mirror_policies` specifies a mirror destination, how
often to select it, and how to modify the mirrored request.

| Field | Proposed gRPC support | Overview |
| --- | --- | --- |
| [`cluster`](#cluster) | Supported | Names the destination cluster for mirrored RPCs. |
| [`runtime_fraction`](#runtime_fraction) | Partial | Sets the probability of selecting this mirror. Defaults to 100% when omitted. |
| [`disable_shadow_host_suffix_append`](#disable_shadow_host_suffix_append) | Supported | Disables the default `-shadow` suffix on the mirrored request’s authority. |
| [`host_rewrite_literal`](#host_rewrite_literal) | Supported | Sets the mirrored request’s authority to an exact value. |
| [`request_headers_mutations`](#request_headers_mutations) | Partial | Removes, appends, or overwrites request headers in the configured order. |
| [`cluster_header`](#cluster_header) | Unsupported | Selects a mirror cluster from a request header. |
| [`trace_sampled`](#trace_sampled) | Ignored | Controls trace sampling for the mirrored request in Envoy. |
| [`stat_prefix`](#stat_prefix) | Ignored | Supplies a prefix for Envoy’s per-policy mirror statistics. |

gRPC skips individual fields marked **Ignored** and skips the entire mirror policy when it uses an **Unsupported** destination such as `cluster_header`.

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

gRPC evaluates each policy independently, once per logical RPC. The decision
applies to the entire stream. Primary retries reuse the decision without
starting additional mirrors.

#### `disable_shadow_host_suffix_append`

By default, gRPC appends `-shadow` to the host portion of the request
authority, preserving the port. For example, `payments:443` becomes
`payments-shadow:443`. Setting this field to `true` preserves `payments:443`
unless the mirror policy also specifies a literal rewrite.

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
header name and value has a 32,768-byte limit. Protected names include `host`
and pseudo-headers such as `:authority`. A validation failure in a supported
entry causes gRPC to reject (NACK) the xDS resource.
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

Applications can group mirror metrics by destination using the optional
`grpc.mirror.cluster` label. [Mirror lifecycle metrics](#mirror-lifecycle-metrics)

### Example configuration

This route selects 10% of RPCs to `primary-cluster` for mirroring to
`shadow-cluster`. Each mirrored request keeps the original authority and
receives the three listed header mutations. The virtual host sets a 2 MiB
limit for each mirror’s write queue. This route overrides it with 256 KiB.

```yaml
name: service-routes
virtual_hosts:
  - name: service
    domains: ["*"]
    request_body_buffer_limit: 2097152 # 2 MiB
    routes:
      - match:
          prefix: "/"
        request_body_buffer_limit: 262144 # 256 KiB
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

The design decisions are based on the following principles:

* Faults on the mirrored path should not affect primary requests
* Mirror destinations are isolated for one another. If one mirror is slow,
  unavailable, or exceeds its buffer budget, the other selected mirrors should continue
  independently
* Requests on the mirrored path are best effort. It is ok to drop requests if it means lower
  resource usage.


## Design decisions

### The resolver skips mirrors without a usable cluster

gRPC checks discovery once, using the configuration snapshot for the RPC. If
the mirror cluster is still being discovered or discovery has failed, gRPC
skips that destination for this RPC. A later update can make it eligible for
subsequent RPCs. Once the cluster configuration is available, a mirror can
start even if it still needs to establish a connection.

I chose this because buffering during discovery could accumulate requests
across many RPCs, each with its own queue and byte limit.

In prototype testing, when the primary and mirror cluster configurations
were available alongside the route configuration, we saw no requests
dropped due to discovery.

I'm open to revisiting this decision. Once a mirror is selected, its queue
already allows for temporary delays in writing the request.

### Each mirror has its own bounded write queue

On a streaming RPC, the caller can send the next message while the mirror is
still connecting or writing an earlier message. For example, if the mirror
backend reads requests slowly, transport flow control can stall that write.
Writing to the mirror inline would make the primary send wait too.

The primary queues each message for its mirrors and proceeds with its own
send. Each mirror has a worker that writes queued messages in order. If the
next message would exceed a mirror's byte limit, gRPC cancels only that
mirror. A unary mirror uses the same queue so its single message can wait
for a connection. [Mirror queue memory](#mirror-queue-memory)

I also considered changing the transport writer to support non-blocking
writes and drop a mirror when its buffers fill. Both approaches need a byte
limit. Keeping the queue with each mirror lets the existing transport writer
serve primary and mirror streams without changes.


#### `request_body_buffer_limit` sets the queue limit

I'm open to modifiying the xds protocol to include a different field for modifying the streaming
queue buffers, but given the current spec, utilizing `request_body_buffer_limit`. I'm also open
to starting with a hardcoded value, with non-xds configuration for overriding (or even starting
with a large buffer size with no overrides).

The `Route` value overrides the `VirtualHost` value, including when the route
explicitly sets zero. If both omit `request_body_buffer_limit`, each mirror
gets a 1 MiB limit. A zero limit leaves no room for even the 5-byte gRPC
message prefix.

### A mirror with the full request can finish after cancellation

gRPC propagates caller cancellation to mirrors on a best-effort basis. When
gRPC observes cancellation for a mirror, it skips the mirror if it has yet to
launch or cancels it if its request is still incomplete. A mirror that already
has the complete request may finish independently, even if it is still waiting
for a connection.

Because gRPC observes cancellation asynchronously, a mirror may start after
the caller cancels. If the mirror queues the complete request before gRPC
observes cancellation for that mirror, it may still send the request and
finish. Both outcomes are permitted.

**Unary RPCs.** Once the mirror has its copy of the single request message,
it can finish even if the caller cancels while waiting for a response or the
primary returns first.

**Streaming RPCs.** On a bidirectional stream, the caller can send one message,
wait for a response, and then send more messages. If gRPC observes caller
cancellation or primary completion while the mirror's request is still
incomplete, it cancels the mirror. Ending the request stream normally at that
point could make the mirror server accept a partial request as complete. Once the caller
finishes sending (for example, with `CloseSend()` in Go) and the mirror has
the complete request, it can finish independently.

Each mirror keeps the original RPC's absolute deadline. If the RPC has no
deadline, the mirror has none either. Closing the channel cancels every
unfinished mirror.

As a note this behaviour is similar to Envoy's implementation. Envoy uses request completion to
make the same cancellation decision. Its router stops tracking a shadow after forwarding the end
of the request. If the downstream stream is destroyed earlier, the router cancels the shadows it
still tracks.


### Each mirror policy is sampled independently

Unlike the envoy implementation, we sample whether or not a request should hit a mirror
independently. There's an [open issue](https://github.com/envoyproxy/envoy/issues/49342) discussing whether this is desirable behaviour in envoy.

### Each mirror gets at most one attempt

Each selected mirror gets at most one attempt. Retrying the primary RPC
neither launches another mirror nor replays messages into an existing one.

## Implementation overview

The xDS client parses the mirror policies from the route configuration. The
resolver stores the effective policies on each route in its config selector.
It subscribes dynamically to mirror-only clusters and includes their load
balancer entries in the generated service config.

For each outgoing RPC, the resolver samples each mirror policy on the matched
route independently. A sampled destination is eligible if the RPC's xDS
snapshot contains a usable cluster configuration and the resolver has an
active entry for that cluster. The resolver puts all eligible destinations
in one plan in `RPCConfig.Mirroring`. If none qualify, the field is nil.

After route selection, the stream wrapper holds the plan
while the selected route's request filters run. If a filter finishes the RPC
before creating the primary `clientStream`, the wrapper releases the pending
cluster references.

When the filter chain creates the primary `clientStream`, the stream claims
the pending plan if it is still available. It starts one worker per
destination and owns one controller for all active mirrors.

The primary stream uses this controller to hand off messages to the mirror
workers asynchronously. If the mirror buffers are exceeded the requests are dropped.

## Implementation details

This section describes the grpc-go prototype. An addendum is planned for
any substantial differences in C-core.

### Parsing mirror policies

In grpc-go, `xdsresource.RouteConfigUpdate`, `xdsresource.VirtualHost`, and
`xdsresource.Route` each store a list of parsed mirror policies. These
lists come from `request_mirror_policies` on `RouteConfiguration`,
`VirtualHost`, and `RouteAction`, respectively. The virtual host and route
also retain the optional request body buffer limit.

```go
type RequestMirrorPolicy struct {
    Cluster string
    // Sampling fraction normalized to the range [0, 1,000,000].
    FractionPerMillion uint32

    DisableShadowHostSuffixAppend bool
    HostRewriteLiteral            string

    // Supported header mutations in configuration order.
    RequestHeadersMutations []mirroring.HeaderMutation
}

type RouteConfigUpdate struct {
    // Existing fields...
    RequestMirrorPolicies []*RequestMirrorPolicy
}

type VirtualHost struct {
    // Existing fields...
    RequestMirrorPolicies  []*RequestMirrorPolicy
    RequestBodyBufferLimit *uint64
}

type Route struct {
    // Existing fields...
    RequestMirrorPolicies  []*RequestMirrorPolicy
    RequestBodyBufferLimit *uint64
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
overrides its parent. The resolver stores the effective policies and the
independently resolved buffer limit on the route.
[Envoy policy inheritance](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route.proto.html#envoy-v3-api-field-config-route-v3-routeconfiguration-request-mirror-policies)

`SelectConfig` picks the primary cluster using the route's existing weighted
selector. It then samples each mirror policy independently of that choice
and checks the sampled destination against this RPC's discovery snapshot
and the resolver's active cluster entries.

The resolver passes a `*mirroring.Plan` to the RPC layer in
`RPCConfig.Mirroring`. The plan contains the per-mirror byte limit and, for
each admitted destination, a cluster reference, authority settings, and
ordered header mutations. If no destination is admitted, the plan is nil.
Primary retries reuse the original selection. Configuration updates apply
to subsequent RPCs.
[A31 config selector](A31-xds-timeout-support-and-config-selector.md)

### Tracking mirror clusters

Mirror destinations use the existing cluster and endpoint configuration
types. The resolver tracks mirror-only clusters through `SubscribeToCluster`
and can publish a route while their discovery is pending. A cluster also
named as a primary destination keeps its usual role as a prerequisite for
publication.

### Per-RPC mirror state

For an RPC with a mirror plan, `clientStreamWrapper` calls `Plan.Prepare` and
holds the resulting `*mirroring.Pending` while the selected route's filters run.
If a filter finishes the RPC before creating the primary `clientStream`, the
wrapper calls `Abandon` to release the pending references. Caller cancellation
and channel shutdown can also abandon the plan.

During construction, the primary `clientStream` calls `Pending.Start` with
the context passed through the filters. If the plan was abandoned, `Start`
returns nil. Otherwise it starts each destination once with its own copy of
the outgoing metadata and returns one `*mirroring.Controller` to the primary
stream. Each `mirroring.Stream` in `internal/mirroring` owns one mirror's request queue,
cancellation state, and destination reference. The primary forwards messages
and the end of its request stream to the controller before entering its retry
path, so replaying a primary attempt cannot duplicate a mirrored message.

The top-level `grpc` package copies the primary's call settings and launches
one worker per destination. It applies the mirror policy to the request
authority before picking a transport. The mirror uses that value as an xDS
host rewrite and disables the primary route's `auto_host_rewrite`. A load
balancer that explicitly supplies `:authority` during the mirror pick can
still override it.

Each worker uses a single `csAttempt` to pick a transport and open a stream.
Mirrors use fail-fast picking even when the primary enables wait-for-ready.
The worker writes queued messages through the existing client send path while
a concurrent reader drains responses with a discard codec. When the attempt
and reader finish, the worker releases the destination reference.

#### Mirror queue memory

Each mirror starts with an empty queue. The 1 MiB default is a limit on
pending bytes. The queue allocates entries as messages arrive. A unary mirror
queues its single request, marked as the last message. A streaming mirror can
queue several messages while an earlier write is pending.

The primary and its mirrors share the same serialized payload bytes,
including when compression is enabled. Each mirror counts the payload's
wire length plus the 5-byte gRPC prefix while the message waits in its
queue. Removing a message for writing immediately makes that space
available. The writer keeps its payload reference until the write returns.
Discarding a queued message releases its reference immediately.

Each mirror has one writer, so it can hold one message in addition to a
full queue. With the default limit, up to 1 MiB of framed messages can
wait behind a single write of up to 1 MiB. A single message must still
fit the queue limit to be admitted. Transport buffers are outside this
budget.

## Observability

### Mirror lifecycle metrics

All five metrics are experimental and off by default.

Every metric will have the required label `grpc.target`, identifying the client
channel's target. The optional label `grpc.mirror.cluster` will identify the
configured mirror cluster. Applications must explicitly enable that label to
expose cluster resource names and their associated cardinality.

| Name | Type | Unit | Description |
| ---- | ---- | ---- | ----------- |
| `grpc.client.mirror.sampled` | Counter | `{mirror}` | Increments once per mirror policy per logical RPC when the policy passes sampling, before the resolver checks discovery. |
| `grpc.client.mirror.no_usable_cluster` | Counter | `{mirror}` | Sampled mirrors that the resolver could not start because it lacked a usable cluster. The required label `grpc.mirror.skip_reason` identifies why. |
| `grpc.client.mirror.started` | Counter | `{mirror}` | Mirror executions launched, including executions that fail before creating an RPC attempt or transport stream. |
| `grpc.client.mirror.duration` | Histogram | `s` | Time from worker launch through attempt completion and release of the destination reference. Includes the required labels `grpc.status` and `grpc.mirror.result`. |
| `grpc.client.mirror.queue_peak_bytes` | Histogram | `By` | Largest total size of framed messages waiting in the mirror queue, recorded when the mirror finishes. A message stops counting when the writer removes it. |

The counter names follow [Envoy’s mirror policy statistics](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter.html#config-http-filters-router-mirror-stats)
and gRPC’s [`grpc.client.attempt.started`](A66-otel-stats.md#client-per-attempt-instruments).

A policy that misses sampling contributes to none of these counters. A policy
that passes sampling while discovery is pending increments both `sampled` and
`no_usable_cluster`. If discovery succeeds but a filter finishes the primary
RPC before the mirror launches, only `sampled` increments. A mirror that
starts reports duration and peak queue bytes when it finishes.

For the duration histogram, `grpc.mirror.result` is `buffer_limit` when the
local queue limit ends the mirror. All other outcomes use `completed`,
including RPC failures. The `grpc.status` label records the terminal status.

The `grpc.mirror.skip_reason` label will have these fixed values:

- `discovery_pending`: the configuration snapshot has no cluster result or no
  cluster configuration yet.
- `discovery_error`: the cluster result contains a discovery error.
- `cluster_unavailable`: cluster configuration exists, but the resolver cannot
  find the corresponding active cluster entry.

### Existing RPC metrics and tracing

For mirrored requests, gRPC sets `grpc.client.is_mirror=true` on OpenTelemetry
client attempt metrics. Mirror attempt spans carry the same attribute at
creation and retain the primary call's trace context. Each mirror tracks its
own attempt count, so its activity leaves the primary's retry count unchanged.
Custom grpc-go stats handlers can identify mirrors through `stats.RPCTagInfo.IsMirror`.
