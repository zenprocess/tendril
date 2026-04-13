# Tendril v0.2 Addendum — Hub Topology, Persistence, and MCP Bridge

> Additions to the Tendril v0.1 specification based on production deployment of the reference implementation (parley v0.5.x, April 2026). All additions are backward-compatible; v0.1 conformance remains valid.

**Status:** Draft
**Version:** 0.2
**Date:** 2026-04-13
**Builds on:** [Tendril v0.1 Specification](spec.md)

---

## Abstract

Tendril v0.1 defined the envelope, the Channel service, and the peer-symmetric semantics. Deployment of the reference implementation (parley) across a multi-project, multi-session fleet revealed three gaps that the v0.1 spec was silent on: hub-mediated multi-peer topologies, durable envelope persistence for offline peers, and integration with IDE-embedded agent runtimes via MCP channel notifications. This addendum specifies normative extensions for each, preserving the seven-field envelope, the two-RPC service surface, and the namespace-only routing invariant.

---

## 11. Hub Topology (normative extension)

### 11.1 Motivation

Tendril v0.1 describes point-to-point channels between two peers. In practice, agent fleets require a many-to-many topology: a dispatcher coordinates N coding agents, a knowledge service broadcasts to all listeners, an orchestrator sends cancellation signals to a subset of peers. Establishing O(N²) point-to-point channels is operationally impractical and creates quadratic connection counts.

A **hub** is a Tendril-conformant peer that terminates `Open` streams from multiple remote peers and routes envelopes between them based on destination metadata. The hub is NOT a broker in the Kafka/NATS sense — it has no topic model, no consumer groups, no offset tracking. It is a routing switch that preserves the peer-symmetric envelope semantics of §4.1 while multiplexing N peers over N connections instead of N².

### 11.2 Destination routing

A hub implementation MUST support envelope routing via the `metadata["destination"]` key. When present and non-empty, the hub MUST attempt to deliver the envelope to the peer identified by the destination value. Delivery semantics:

1. If the destination peer has an active `Open` stream, the hub MUST place the envelope on the peer's outbound stream within the same ordering guarantees as §4.3.
2. If the destination peer is not currently connected, the hub MUST store the envelope in a persistent mailbox (§12) if one is configured, or reject the envelope with a structured log event if no mailbox is available.
3. If the destination peer is unknown (has never connected), the hub MAY store the envelope or MAY reject it; this is implementation-defined.

The `destination` key is a transport-level routing hint carried in `metadata`, not a new envelope field. This preserves the seven-field envelope invariant. Implementations that do not operate in hub mode MAY ignore this key.

### 11.3 Namespace-as-peer fallback

When an envelope arrives with no `destination` metadata and handler dispatch fails (no registered handler for the envelope's namespace), the hub SHOULD check whether the `namespace` value matches the identity of a connected or known peer. If a match is found, the hub SHOULD deliver the envelope to that peer using the same semantics as §11.2.

This fallback addresses a common operational failure mode where senders use `namespace` as an addressing mechanism (intending to reach a peer named by that namespace) rather than setting `destination` explicitly. The fallback MUST NOT match the sender's own identity (preventing echo loops). The fallback MUST NOT override registered handler dispatch — if a handler exists for the namespace, the handler takes precedence.

Resolution order for envelopes without an explicit destination:

1. Handler dispatch (namespace → registered handler)
2. Namespace-as-peer match (namespace → connected or known peer, excluding sender)
3. Passthrough (no handler, no peer match — log and acknowledge)

### 11.4 Multi-connection fan-out

A single peer identity MAY maintain multiple concurrent `Open` streams to the same hub (e.g., multiple IDE sessions in the same project directory). The hub MUST deliver inbound envelopes to ALL active connections for the target peer, not just the most recent. This is fan-out, not load balancing.

Implementations MUST track connections individually (e.g., by connection ID) so that disconnection of one stream does not affect delivery to the peer's remaining streams.

### 11.5 Observer streams

A hub MAY support **observer** peers that receive copies of envelopes flowing through the hub without participating in routing. An observer connects with a reserved namespace (e.g., `_observe`) and receives a filtered or unfiltered copy of all hub traffic. Observer streams are read-only; envelopes emitted by an observer MUST NOT be routed to other peers.

Observers are useful for dashboards, audit logging, and debugging. Implementations SHOULD support per-observer filters (by namespace, origin, destination, kind, or status) to limit traffic volume.

---

## 12. Persistent Mailbox (normative extension)

### 12.1 Motivation

Tendril v0.1 §1.2 explicitly listed persistence as a non-goal: "use a broker beneath Tendril if needed." Deployment experience showed that lightweight envelope persistence is essential for offline peers in hub topologies. When a coding agent reconnects after a crash or a network interruption, it needs the envelopes that arrived while it was down. Requiring a full Kafka/NATS deployment for this simple case is architecturally disproportionate.

### 12.2 Mailbox semantics

A hub with a persistent mailbox MUST implement the following contract:

- **Store**: when the destination peer is not connected, the hub stores the envelope in a durable medium (SQLite WAL, append-only log, or equivalent).
- **Drain**: when the destination peer reconnects, the hub delivers all stored envelopes for that peer in storage order before delivering new envelopes from the live stream. This is a two-phase operation: envelopes are **claimed** (marked as in-delivery) and then **confirmed** (removed) after the peer acknowledges receipt. Envelopes claimed but not confirmed within a timeout MUST be **released** back to the store for redelivery on the next connection.
- **Depth**: the mailbox exposes a per-peer depth counter for monitoring.
- **Eviction**: the mailbox SHOULD support a maximum size per peer and a time-to-live per envelope. Envelopes that exceed either limit are evicted and logged.

### 12.3 Claim/confirm/release

The two-phase drain protocol guards against lost envelopes during reconnection:

1. On peer connect: `claim(peer)` → returns all stored envelopes, marks them as claimed with a timestamp.
2. If the peer's stream remains healthy for a confirmation window: `confirm(peer)` → deletes claimed envelopes.
3. If the peer disconnects before confirmation: `release(peer)` → un-claims envelopes, making them available for the next connection.

This is analogous to a message queue's visibility timeout. The confirmation window is implementation-defined; a reasonable default is 30 seconds.

### 12.4 Passthrough logging

Envelopes that cannot be delivered (no handler, no matching peer, no mailbox configured) SHOULD be logged to a dead letter store with the envelope contents, the rejection reason, and a timestamp. The dead letter store enables operational visibility into routing failures and SHOULD be queryable via an administrative interface.

---

## 13. MCP Channel Bridge (informative extension)

### 13.1 Motivation

Claude Code (Anthropic), and potentially other IDE-embedded agent runtimes, support inbound push notifications via a channel notification mechanism: an MCP server emits a JSON-RPC notification with method `notifications/claude/channel`, and the runtime surfaces it as a tagged XML element in the agent's conversation context. This is the only real-time push path into a running agent session — all other paths require polling or user interaction.

Bridging a Tendril hub stream into this notification channel enables real-time agent-to-agent communication within IDE sessions. This section describes the bridge pattern as implemented and validated, not as a normative requirement.

### 13.2 Architecture

```
Tendril Hub ←→ gRPC bidi stream ←→ Bridge Process ←→ MCP stdio ←→ IDE Runtime
                                     (Python)
```

The bridge is a single process that holds both connections:
- **Inbound**: gRPC stream delivers envelopes from the hub → bridge serializes as JSON → emits MCP channel notification → runtime surfaces as `<channel>` tag in conversation.
- **Outbound**: runtime calls `parley_send` MCP tool → bridge puts Envelope in asyncio.Queue → gRPC stream yields it → hub routes to destination peer.

Both directions share a single gRPC bidirectional stream. No separate connections, no polling.

### 13.3 Notification format

The bridge emits a JSON-RPC notification conforming to the runtime's channel schema:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/claude/channel",
  "params": {
    "content": "<JSON-serialized Tendril envelope>",
    "meta": {
      "namespace": "...",
      "kind": "...",
      "envelope_id": "...",
      "sender": "..."
    }
  }
}
```

The `meta` field carries envelope metadata as string key-value pairs for the runtime to render as XML attributes. Keys MUST match `[a-zA-Z_][a-zA-Z0-9_]*`; values are normalized to the same alphabet (hyphens and dots become underscores).

### 13.4 Write stream pattern

The bridge sends notifications by writing directly to the MCP stdio transport's write stream, NOT through the MCP server's `request_context`. The `request_context` is a ContextVar scoped to MCP request handling; accessing it from the gRPC stream callback (a different async context) raises `LookupError`. This is a critical implementation detail that is not documented in the MCP SDK and was discovered empirically.

### 13.5 Startup buffer

The gRPC stream connects before the MCP session is established. Envelopes arriving in this window MUST be buffered (with a configurable cap to prevent OOM) and flushed when the write stream becomes available. The buffer MUST reset if the MCP session disconnects, re-entering buffering mode for the next connection.

### 13.6 Tool surface

A conformant MCP channel bridge SHOULD expose the following tools:

| Tool | Semantics |
|------|-----------|
| `send` | Enqueue an outbound envelope with destination, kind, payload, and optional namespace. Fire-and-forget; delivery confirmation arrives as an inbound notification. |
| `peers` | Query the hub's administrative API for connected peers, routing statistics, and mailbox depth. Returns the bridge's own identity alongside the peer list. |

---

## 14. Security extensions

### 14.1 Prefix wildcard token scoping

Tendril v0.1 §5.1 requires per-namespace token scoping. Hub deployments with many dynamic namespaces (one per project, one per session) need a more flexible scoping mechanism. Implementations MAY support prefix wildcard tokens: a token scoped to `myproject.*` authorizes any namespace starting with `myproject.` (e.g., `myproject.frontend`, `myproject.backend`). A token scoped to `*` authorizes all namespaces (administrative use only).

Implementations supporting wildcard tokens MUST match the longest prefix first and MUST log which wildcard pattern matched each authentication decision.

### 14.2 Admin API binding

Hub implementations SHOULD expose an administrative HTTP API for operational concerns that do not belong on the gRPC stream:

| Endpoint | Semantics |
|----------|-----------|
| `GET /health` | Liveness check |
| `GET /peers` | Connected peers with routing statistics and mailbox depth |
| `GET /activity` | Recent envelope activity with counts by status |
| `GET /rejected` | Dead letter queue contents |
| `POST /route` | Manually route an envelope to a peer (administrative intervention) |
| `GET /envelope/{id}` | Full envelope detail with audit trail |

The admin API MUST be bound to a separate port from the gRPC service and SHOULD be restricted to localhost or authenticated access.

---

## Appendix D: Conformance checklist (v0.2 additions)

A v0.2-conformant hub implementation additionally:

8. Supports `metadata["destination"]` routing as specified in §11.2;
9. Implements namespace-as-peer fallback (§11.3) with sender exclusion;
10. Delivers to all active connections for a multi-connection peer (§11.4);
11. Provides persistent mailbox with claim/confirm/release semantics (§12.2-§12.3);
12. Logs undeliverable envelopes to a dead letter store (§12.4).

Items 8-12 apply only to hub-mode implementations. Point-to-point peers MAY ignore them and remain v0.1 conformant.

---

## Appendix E: Reference implementation notes

The reference implementation is [parley](https://github.com/zenprocess/parley) (Python, Apache 2.0). As of v0.5.8:

- 194 tests, 7 hub routing tests, 14 bridge tests
- Hub: SQLite WAL mailbox, peer-name namespace routing, multi-connection fan-out, observer streams, dead letter queue, administrative HTTP API
- Bridge: bidirectional MCP channel server, write stream pattern, startup buffer, `send` and `peers` tools
- Deployed at internal-host with 4 concurrent peers across 3 projects

---

## Appendix F: Change log

- **v0.2 (2026-04-13)** — Hub topology (§11), persistent mailbox (§12), MCP channel bridge (§13), security extensions (§14). All backward-compatible with v0.1.
- **v0.1 (2026-04-09)** — Initial draft. Seven-field envelope, gRPC Open+Call, per-namespace bearer auth, schema validation at the boundary.
