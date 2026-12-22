---
type: docs
title: "Actor app-initiated gRPC event streams (Alpha)"
linkTitle: "App-initiated streams (Alpha)"
weight: 55
description: "Receive actor callbacks over an app-initiated gRPC stream without exposing a server port"
---

{{% alert title="Alpha" color="warning" %}}
`SubscribeActorEventsAlpha1` is in alpha. The API shape may change in a future release.
{{% /alert %}}

By default, Dapr delivers actor callbacks — method invocations, reminders, timers, and deactivations — by calling **inbound** HTTP endpoints on the application. Each actor-hosting pod must expose a server port that the Dapr sidecar can reach.

Starting with Dapr v1.18, actor hosts can instead open a **single bidirectional gRPC stream from the app to the sidecar** (`SubscribeActorEventsAlpha1`) and receive all four callback types over that connection. The app is the gRPC _client_: it dials daprd, opens the stream, and waits for callbacks. No inbound port is required.

This aligns actor callback delivery with how Dapr handles pub/sub streaming subscriptions (`SubscribeTopicEventsAlpha1`), configuration watch streams, and scheduler job streams.

The [Go SDK](https://github.com/dapr/go-sdk) provides a high-level helper for this API ([`client.SubscribeActorEvents`](https://github.com/dapr/go-sdk/tree/main/examples/actor-grpc)). Other Dapr SDKs currently expose `SubscribeActorEventsAlpha1` only through their generated gRPC client. See [SDK support](#sdk-support) for details.

## Why app-initiated streams?

The app-initiated approach is useful when NetworkPolicies restrict inbound traffic to application pods, when actors run in restricted-networking environments, or when you want a single connection-management surface instead of per-callback HTTP/gRPC routes.

| | Traditional callbacks | App-initiated stream |
|---|---|---|
| **Connection direction** | sidecar → app | app → sidecar |
| **App server port required** | Yes | No |
| **NetworkPolicy / firewall** | Must allow sidecar→app inbound | Only app→sidecar outbound needed |
| **Callback types** | Separate endpoints per type | All four types on one stream |
| **SDK support** | All SDKs | Go SDK helper; other SDKs via generated gRPC client |
| **Stability** | Stable | Alpha (v1.18+) |

## How it works

The protocol follows a request–response pairing over a bidirectional gRPC stream:

1. **App opens the stream.** The app calls `SubscribeActorEventsAlpha1` on the Dapr gRPC service and sends an initial registration message (`SubscribeActorEventsRequestInitialAlpha1`) listing the actor types it hosts, together with optional runtime configuration overrides (idle timeout, drain settings, reentrancy).

2. **Dapr acknowledges registration.** daprd responds with a `SubscribeActorEventsResponseInitialAlpha1` on the stream. An empty message body signals success; errors surface as a gRPC stream error.

3. **Dapr sends callbacks.** Whenever an actor method is invoked, a reminder or timer fires, or an actor is deactivated, daprd sends a `SubscribeActorEventsResponseAlpha1` message down the stream. Each message carries a unique correlation `id`.

4. **App responds.** The app processes the callback and sends back a `SubscribeActorEventsRequestAlpha1` message containing the matching `id`. The response type determines the action:

   | Callback received | App sends back |
   |---|---|
   | `invoke_request` (method call) | `invoke_response` with response payload |
   | `reminder_request` | `reminder_response` |
   | `timer_request` | `timer_response` |
   | `deactivate_request` | `deactivate_response` (ack only, no payload) |

   In Dapr 1.19, the `cancel` field of `reminder_response` and `timer_response` does not stop a repeating reminder or timer. Delete it with the [Actors API]({{% ref "actors_api" %}}) instead.

5. **Error signaling.** If the app cannot handle a callback (for example, the actor method does not exist), it sends a `request_failed` message with the originating `id`, a gRPC status code, and an optional message. For method invocations, daprd maps `codes.NotFound` to a permanent non-retryable failure.

### Reconnection and rolling restarts

Dapr supports multiple concurrent streams from the same app process. This enables zero-downtime rolling restarts:

- When a new pod opens a stream, daprd routes all **new** callbacks to the newest connection.
- The **older** connection continues to receive responses for callbacks it already sent; it drains naturally.
- Once all in-flight work on an older connection completes, that connection can be closed safely.

Apps should reconnect with exponential back-off if the stream is interrupted.

## NetworkPolicy and firewall considerations

Because the app **initiates** the connection, the traffic direction is:

```
app pod → daprd sidecar (gRPC port, default 50001)
```

On Kubernetes, the app and its injected sidecar share one pod. A NetworkPolicy applies to the whole pod and does not filter the traffic between its containers, so the stream does not need an ingress or egress rule.

{{% alert title="Operator note" color="primary" %}}
If you previously locked down actor-hosting pods by denying all inbound traffic from the sidecar, you can remove that inbound rule for pods that use `SubscribeActorEventsAlpha1`. Keep the rule in place for pods that still use traditional HTTP actor callbacks. One sidecar uses only one mode: daprd accepts the stream only when it has no app port, or when the app protocol is `grpc`. Pods in different modes can coexist during migration.

The daprd gRPC port is configurable via the `dapr.io/grpc-port` annotation (default: `50001`).
{{% /alert %}}

### Example NetworkPolicy (Kubernetes)

The following policy denies ingress to the app port of actor-hosting pods. It allows only the Dapr internal gRPC port, which sidecars in other pods use to call actors on this pod. Adjust the port if you set `dapr.io/internal-grpc-port` to a non-default value. The policy does not restrict egress, because the sidecar must reach DNS, the Dapr control plane, the state store, and other sidecars.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: actor-app-initiated-stream
spec:
  podSelector:
    matchLabels:
      app: my-actor-service
  policyTypes:
    - Ingress
  ingress:
    - ports:
        - protocol: TCP
          port: 50002   # daprd internal gRPC port (adjust if changed via annotation)
```

## SDK support

The [Go SDK](https://github.com/dapr/go-sdk) provides a high-level helper, [`client.SubscribeActorEvents`](https://github.com/dapr/go-sdk/tree/main/examples/actor-grpc), that manages the stream lifecycle, callback dispatch, and reconnection for you. Other Dapr SDKs currently expose `SubscribeActorEventsAlpha1` only through their generated gRPC client; call it directly as shown in the [how-to guide]({{% ref "howto-actors-app-initiated-streams" %}}).

## Related links

- [How-to: Use actor app-initiated gRPC streams]({{% ref "howto-actors-app-initiated-streams" %}})
- [Actor API reference — SubscribeActorEventsAlpha1]({{% ref "actors_api#subscribeactoreventsalpha1-grpc" %}})
- [Actors overview]({{% ref "actors-overview" %}})
- [Actor runtime configuration]({{% ref "actors-runtime-config" %}})
- [Runtime PR dapr/dapr#9812](https://github.com/dapr/dapr/pull/9812)

