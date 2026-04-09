# Tendril v0.1 — Normative Specification

> Peer Agent Transport — A Typed Envelope Standard for Symmetric Bidirectional Agent Channels

**Status:** Draft
**Version:** 0.1
**Date:** 2026-04-09
**License:** [Apache 2.0](LICENSE)
**Repository:** https://github.com/zenprocess/tendril
**Part of:** [standra.ai](https://standra.ai) — open standards for AI-assisted engineering

---

## Abstract

Tendril defines a wire-level protocol for long-lived, symmetric, bidirectional communication between autonomous agent processes. Two processes open a single peer channel; either side emits typed envelopes at any time; routing is by caller-declared namespace; payloads are typed via protocol buffers `Any`. Tendril makes no assumption about the language, framework, or underlying large language model of either peer. It is positioned as a transport primitive that higher-level standards (task delegation, tool calling, identity, content schemas) may layer on top of.

---

## 1. Introduction

### 1.1 Motivation

Existing agent communication standards assume asymmetry between the two ends of a connection. Google's A2A protocol models "client agents" delegating tasks to "remote agents" and streams responses server→client only via Server-Sent Events, with unsolicited updates dispatched through HTTP webhooks on a separate side channel. Anthropic's Model Context Protocol (MCP) models an LLM client calling a tool server. Generic message brokers such as Kafka and NATS provide transport but no agent-specific envelope. None of these cleanly express the case where two autonomous agent processes — potentially running different LLMs, on different hosts, governed by different teams — need a single long-lived connection where either side can push typed events to the other whenever something happens.

Tendril addresses this specific gap. It is not a competitor to A2A, MCP, or CloudEvents; it is a layer beneath them that any of them may adopt as a transport.

### 1.2 Non-goals

Tendril does NOT define:

- Agent discovery, naming, or identity (see ANP and DID-based approaches)
- Task lifecycle, state machines, or delegation semantics (see A2A)
- Tool-calling contracts or prompt formats (see MCP)
- Content schemas for specific agent domains (see CACP for the coding domain)
- Message persistence, durability, or replay guarantees (use a broker beneath Tendril if needed)
- Billing, quota, rate limiting, or tenancy

By keeping these concerns out of scope, Tendril remains a thin transport primitive that composes cleanly with the other layers rather than competing with them.

### 1.3 Design principles

1. **Symmetric at the protocol layer.** Neither peer is privileged. Any asymmetry (one side is "dispatcher" and the other is "worker") is a policy concern of the namespace, not of Tendril.
2. **Narrow core, owned extensions.** The envelope has exactly seven fields. Every new domain registers its own namespace, its own schema, and its own auth token — the Tendril core never evolves when a new use case appears.
3. **Typed payloads, opaque to the core.** Payloads are protobuf `Any`, validated at the namespace boundary by the receiving implementation. The core never inspects payload contents.
4. **Load-bearing silence.** What Tendril deliberately does NOT standardize is as important as what it does. Fields are added only when a real use case cannot be expressed without them.

---

## 2. Terminology

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY, and OPTIONAL in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174).

- **Peer** — an agent process that participates in a Tendril channel. Either side of a Tendril connection is a peer. Neither is privileged as "client" or "server" at the protocol level.
- **Channel** — a single long-lived bidirectional transport connection between two peers.
- **Envelope** — the wire-level message container defined in §3.1.
- **Namespace** — a caller-chosen string that identifies a logical routing domain within a channel. Handlers register against a namespace. Envelopes are routed by namespace only.
- **Kind** — a namespace-defined event or call type string within an envelope. Opaque to the Tendril core.
- **Correlation ID** — a string that pairs related envelopes (e.g., a request and its response, or successive envelopes in a logical thread). Opaque to the Tendril core.
- **Handler** — a receiver-side registered callable that processes envelopes in a specific namespace.

---

## 3. Wire contract (normative)

### 3.1 The Envelope message

A Tendril envelope is a protocol buffers v3 message with exactly seven fields. The normative definition is in [envelope.proto](envelope.proto). For clarity, it is reproduced here:

```protobuf
message Envelope {
  string envelope_id = 1;
  google.protobuf.Timestamp ts = 2;
  string namespace = 3;
  string kind = 4;
  string correlation_id = 5;
  google.protobuf.Any payload = 6;
  map<string, string> metadata = 7;
}
```

Field semantics:

- **envelope_id** (REQUIRED) — globally unique identifier for this envelope. Implementations SHOULD use UUIDv4 or an equivalent collision-resistant scheme. Used for logging, deduplication, and as a correlation target for responses.
- **ts** (REQUIRED) — wall-clock timestamp when the envelope was constructed by the sender, UTC. Used for latency measurement and cross-reconnect ordering diagnostics.
- **namespace** (REQUIRED) — non-empty caller-chosen routing key. Receivers MUST route envelopes solely on this field. Examples: `"build_alerts"`, `"dispatch_failures"`, `"config_recommendations"`.
- **kind** (REQUIRED) — namespace-defined event type. The semantics of `kind` are owned entirely by the namespace; the Tendril core MUST NOT interpret it for routing or validation purposes.
- **correlation_id** (OPTIONAL) — MAY be empty. When present, pairs this envelope with a prior envelope. Opaque to the Tendril core; namespaces define their own correlation semantics.
- **payload** (OPTIONAL) — a `google.protobuf.Any` carrying a namespace-owned schema. MAY be unset for envelopes that carry no body (acks, heartbeats, close signals).
- **metadata** (OPTIONAL) — string-to-string map for transport-level concerns (tracing identifiers, auth context, hop counts). MUST NOT be used for domain semantics. Keys MUST be ASCII identifiers: letters, digits, underscores, and hyphens only.

### 3.2 The Channel service

Tendril defines a single gRPC service with two RPCs:

```protobuf
service Channel {
  rpc Open(stream Envelope) returns (stream Envelope);
  rpc Call(Envelope) returns (Envelope);
}
```

**`Open`** is a bidirectional stream. Either peer MAY emit envelopes at any time, in any order. There is no request/response structure at the transport level — the stream is a pipe in both directions. Peers MAY use `correlation_id` to thread request/response patterns on top of the stream. A conformant Tendril implementation MUST support `Open`.

**`Call`** is a unary convenience RPC for request/response patterns. The response envelope's `correlation_id` MUST equal the request envelope's `envelope_id`. A conformant Tendril implementation SHOULD support `Call`.

### 3.3 Namespace routing

Receivers MUST route incoming envelopes by `namespace` only. Receivers MUST NOT inspect `kind`, `payload`, `metadata`, or any other field to make routing decisions. A receiver that has no handler registered for the incoming `namespace` MUST reject the envelope with an Unknown Namespace error (gRPC status `NOT_FOUND` on `Call`; structured log event on `Open`) and MUST log the rejection with the envelope_id, the offending namespace, and the caller identity.

This constraint is load-bearing. It allows new agent domains to be added to a Tendril deployment without modifying the Tendril core: callers register their own handlers, schemas, and auth tokens against namespaces they choose. The Tendril core itself never evolves when a new use case appears. Violating this principle (routing on `kind` or on payload content) creates hidden coupling between the core and individual domains and is the single most common anti-pattern to guard against.

### 3.4 Correlation threading

Correlation IDs are opaque to Tendril. Namespaces define their own correlation semantics. Two common patterns:

**Request/response.** The response envelope's `correlation_id` equals the request's `envelope_id`. This is the convention used by `Call`. Namespaces that expose request/response flows over `Open` SHOULD use this convention.

**Thread.** Multiple envelopes sharing the same `correlation_id` form a logical thread (e.g., progressive status updates on the same long-running task). The initiator picks the correlation ID.

A peer that does not recognize a correlation ID on an incoming envelope MUST NOT treat this as an error; the envelope may belong to a thread the peer is not tracking, or to a response whose request has already been resolved.

### 3.5 Duplicate envelopes

Implementations MAY deduplicate envelopes by `envelope_id` within a single channel. Implementations MUST NOT silently drop duplicates across channels; such behavior is a namespace-level concern and SHOULD be logged if applied.

---

## 4. Semantics

### 4.1 Peer symmetry

A Tendril channel is symmetric at the protocol level. Any asymmetry (one side is the "dispatcher" and the other is the "worker"; one side is the "orchestrator" and the other is a "coding agent") is a policy concern of the namespace, not of Tendril. Implementations MUST NOT bake asymmetric roles into the transport layer itself.

In practice, the peer that initiates the transport connection is typically the peer that has a configured endpoint to dial; this is an addressing concern, not a semantic one. Once the channel is established, both peers are first-class and may emit envelopes with equal freedom.

### 4.2 Connection lifecycle

A Tendril channel is established when one peer dials the other's `Open` endpoint and completes the transport handshake (including TLS and per-namespace authentication as defined in §5). The channel remains open until:

1. Either peer closes it cleanly by ending its send stream and waiting for the remote to do the same;
2. The underlying transport fails (connection reset, timeout, TLS error);
3. An unrecoverable authorization failure occurs (token revocation mid-stream);
4. The implementation exceeds a configured maximum lifetime (OPTIONAL, implementation-specific).

Implementations SHOULD reconnect automatically on transient transport failures. Implementations MUST NOT silently drop envelopes on reconnect; if an envelope cannot be delivered because the channel is in a reconnect state, the implementation MUST raise a structured error to the emitting handler so the namespace owner can decide how to recover.

### 4.3 Ordering

Envelopes emitted on a single `Open` stream MUST be delivered to the receiving handler in the order they were emitted by the sender. This is the ordering guarantee of the underlying gRPC transport and Tendril preserves it.

No ordering guarantee is made across:

- Multiple channels (e.g., two separate `Open` streams between the same peers);
- Reconnects (envelopes emitted on a prior connection MAY be interleaved with envelopes on a new connection);
- Different namespaces on the same channel (namespaces are independent logical substreams).

### 4.4 Error propagation

When a handler rejects an envelope (unknown namespace, schema mismatch, handler internal error), the rejection MUST be logged with structured fields identifying the `envelope_id`, `namespace`, `kind`, and error class. The channel itself SHOULD remain open; a single bad envelope MUST NOT tear down the stream for a well-behaved peer.

On `Call`, rejection translates to a gRPC error status:

| Condition | gRPC status |
|---|---|
| Unknown namespace | `NOT_FOUND` |
| Schema mismatch or malformed envelope | `INVALID_ARGUMENT` |
| Handler internal error | `INTERNAL` |
| Missing or invalid auth token | `UNAUTHENTICATED` |
| Token valid but not authorized for namespace | `PERMISSION_DENIED` |

On `Open`, rejection is logged and the offending envelope is discarded, but the stream continues.

---

## 5. Security

### 5.1 Per-namespace bearer tokens

Tendril implementations MUST support per-namespace bearer token authentication. When a peer opens a channel, it presents a bearer token via gRPC metadata under the key `tendril-token`, and declares the namespace it intends to emit on via the key `tendril-namespace`.

The token MUST be scoped to a specific namespace. A token authorized for namespace A MUST NOT be accepted for envelopes in namespace B. Implementations MUST reject cross-namespace token use with `PERMISSION_DENIED`.

This scoping is load-bearing. It allows a single Tendril endpoint to host multiple independent caller domains with independent security boundaries.

Token issuance, rotation, and revocation are OUT OF SCOPE for Tendril v0.1 and are left to the deployment.

### 5.2 Transport security

Tendril channels MUST be carried over an encrypted transport (TLS 1.3 or later) in any non-local deployment. Plaintext transport (gRPC `h2c`) MAY be used only for local development and testing, and implementations MUST refuse plaintext channels whose remote address is non-loopback unless explicitly configured to allow it.

### 5.3 Schema validation

Receivers MUST validate inbound envelope payloads against the schema registered for the target namespace. Specifically:

- The `payload.type_url` field MUST match a schema registered by a handler in the target namespace;
- The payload bytes MUST be parseable as an instance of that schema;
- Payloads that fail either check MUST be rejected with `INVALID_ARGUMENT` and MUST be logged.

This protects against namespace confusion, schema drift, and malformed payloads that would otherwise propagate deep into handler logic before failing.

### 5.4 Prompt injection and content safety

Tendril does not inspect payload contents and therefore cannot defend against prompt injection, malicious tool calls, or other content-layer attacks. Implementations MUST treat envelope payloads as untrusted input and apply content-layer safety policies at the handler boundary. This is a namespace concern, not a transport concern.

---

## 6. Transport bindings

### 6.1 gRPC (canonical)

The canonical Tendril binding is gRPC over HTTP/2. The service definition in §3.2 is the normative gRPC contract. Implementations MUST support this binding for v0.1 interoperability.

Implementations MUST use:

- A gRPC stack compatible with mainstream gRPC ecosystems (grpc-python, grpc-go, grpc-java, `@grpc/grpc-js`, or equivalent);
- HTTP/2 with TLS 1.3+ in non-local deployments;
- Protocol buffers v3 for message encoding.

### 6.2 Future bindings

Tendril v0.1 defines only the gRPC binding. Future versions MAY define additional bindings (WebSocket, Cap'n Proto RPC, QUIC-based transports) as profiles. All future bindings MUST preserve the seven-field envelope shape, the two-RPC service surface, and the peer-symmetric semantics described in §4.

---

## 7. Relationship to other protocols

Tendril is designed to compose with, not compete with, existing agent standards.

### 7.1 vs A2A (Google / Linux Foundation)

A2A is a task-delegation protocol with asymmetric client/server semantics. Its streaming is SSE-based, server→client only, with unsolicited updates sent via HTTP webhooks on a separate side channel. Tendril addresses the case where peers are symmetric and streaming is bidirectional on a single connection.

The two are not in conflict. An A2A implementation MAY use Tendril as a lower-layer transport by mapping A2A Messages onto a single Tendril namespace (e.g., `namespace="a2a"`, with `kind` tracking A2A method names). An A2A gateway MAY translate between A2A HTTP and Tendril gRPC at a protocol boundary.

### 7.2 vs MCP (Anthropic)

MCP is a client-server tool-calling protocol. An MCP client (typically an LLM application) calls an MCP server (typically a tool provider) to read resources, call tools, or render prompts. Tendril is peer-symmetric and has no tool-calling or resource semantics. The two are orthogonal: Tendril describes how two agent processes connect; MCP describes what tools one of them may call.

### 7.3 vs ANP (W3C CG)

ANP (Agent Network Protocol) defines decentralized identity and discovery via DIDs, plus meta-protocol negotiation. Tendril does not define identity or discovery. An ANP deployment MAY use Tendril as the transport beneath its meta-protocol layer once peers have established identity via DIDs.

### 7.4 vs AEE (IETF Internet-Draft)

AEE (Agent Envelope Exchange) defines a JSON envelope for agents with fields covering identity, correlation, tracing, and priority. Tendril defines a binary (protobuf) envelope with 7 fields and adds peer streaming semantics (`Open`, `Call`) that AEE does not address.

The two envelopes are structurally compatible. A Tendril envelope MAY be mapped to an AEE envelope at a gateway by translating field names and encoding the payload as base64 JSON.

### 7.5 vs CloudEvents (CNCF)

CloudEvents is a generic eventing envelope with transport bindings for HTTP, Kafka, NATS, and others. Tendril is narrower (agent-to-agent peer communication) and adds peer streaming. A Tendril envelope can be mapped to a CloudEvent by treating `namespace` as `source`, `kind` as `type`, `envelope_id` as `id`, and `payload` as `data`.

### 7.6 vs CACP and other standra.ai content standards

Tendril is the **transport** leg of the [standra.ai](https://standra.ai) standards stack. The **content** leg — what an agent actually says inside a Tendril envelope — is specified by domain-specific standards such as [CACP](https://github.com/zenprocess/cacp) (Compressed Agent Communication Protocol) for coding agents. CACP defines structured I/O fields (STATUS, FILES_CREATED, TESTS, BUILD, etc.) that MAY be carried as the `payload` of a Tendril envelope in a namespace such as `"cacp"`. Tendril and CACP are orthogonal and complementary — Tendril standardizes how the envelope gets there, CACP standardizes what is inside it.

---

## 8. Design rationale

### 8.1 Why protobuf over JSON?

Tendril chooses protocol buffers because the namespace payload field is `google.protobuf.Any`, which enables strongly typed, versioned payloads with efficient binary encoding. JSON Schema cannot express `Any` with the same strength, and JSON-on-the-wire imposes tokenization and parsing costs that matter at high envelope rates.

Implementations that require JSON on the wire (e.g., for browser clients) MAY use the protobuf canonical JSON mapping, with the understanding that this is a local convenience, not the canonical binding.

### 8.2 Why exactly seven fields?

The envelope is deliberately minimal. Every field is load-bearing:

| Field | Why it exists |
|---|---|
| `envelope_id` | Logging, deduplication, correlation target |
| `ts` | Latency measurement, reconnect ordering diagnostics |
| `namespace` | Routing (the only routing key) |
| `kind` | Handler dispatch within a namespace |
| `correlation_id` | Request/response and thread threading |
| `payload` | The domain-owned typed body |
| `metadata` | Transport-level concerns that must not pollute the payload |

Adding more fields invites scope creep. Removing any breaks a documented use case. We checked.

### 8.3 Why namespace-only routing?

Routing on `kind` or on payload content creates hidden coupling between the Tendril core and individual domains: the core must know about every domain to route correctly, and every new domain requires a core change. Namespace-only routing keeps the core stable forever. Handlers own their namespace; the core owns nothing but the envelope shape.

### 8.4 Why two RPCs instead of one?

`Open` is the primary RPC — it is the thing Tendril exists to provide. `Call` is a pragmatic concession for request/response patterns that are awkward to express on a stream (single shot, linear correlation, clean error propagation). Removing `Call` would push a lot of boilerplate into every namespace. Keeping it as a convenience that MUST share the envelope and SHOULD be supported is the minimum viable redundancy.

### 8.5 Why "Tendril"

A tendril, in botany, is the slender coiling extension a climbing plant sends out when it needs to find a support — a grape vine reaching for a trellis, a pea plant hooking onto wire. Two tendrils meeting each other is a reasonable visual for a symmetric peer channel: organic, purposeful, mutually reaching, neither asking permission.

From Latin _tendere_, "to stretch." The protocol is named for the action, not the plant.

---

## 9. Governance

Tendril v0.1 is maintained as part of the [standra.ai](https://standra.ai) project. The governance model follows the [JSON:API](https://jsonapi.org) and [JSON Feed](https://jsonfeed.org) precedents: a small maintainer group, narrow scope, strong backward-compatibility guarantees, and a slow versioning cadence.

If adoption justifies it, Tendril will move to a neutral foundation (Linux Foundation AI & Data, or CNCF) at or before v1.0. Until then, the specification is maintained in the public [zenprocess/tendril](https://github.com/zenprocess/tendril) repository and changes follow an open GitHub pull request process.

---

## 10. Versioning and extensibility

Tendril follows semantic versioning on the envelope schema and the Channel service:

- **MAJOR** — backward-incompatible changes to the envelope shape or the Channel service. Expected to be extremely rare. If we ever ship one, it will come with a long apology.
- **MINOR** — backward-compatible additions (new optional fields, new transport bindings, new RFC-2119 clarifications).
- **PATCH** — editorial corrections, typos, and non-normative clarifications.

The current version is **0.1**. Implementations SHOULD declare their supported version via the `tendril-version` gRPC metadata key on channel open.

New namespaces, new `kind` values, and new payload schemas are NOT Tendril version changes — they are owned entirely by the namespace and may evolve independently of the Tendril spec.

---

## Appendix A: Conformance checklist

An implementation is conformant with Tendril v0.1 if and only if:

1. It parses and emits the seven-field `Envelope` message as defined in [envelope.proto](envelope.proto);
2. It implements `Open` as a bidirectional gRPC stream, preserving in-stream ordering;
3. It routes incoming envelopes by `namespace` only, with no inspection of other fields for routing purposes;
4. It supports per-namespace bearer token authentication via `tendril-token` and `tendril-namespace` gRPC metadata;
5. It validates inbound payload `type_url` against schemas registered for the target namespace and rejects mismatches loudly;
6. It carries channels over TLS 1.3+ in any non-local deployment;
7. It preserves the peer-symmetric semantics of §4.1 — no asymmetric roles baked into the transport.

Implementing `Call` is RECOMMENDED but not REQUIRED for v0.1 conformance. Implementations that omit `Call` MUST declare this in their documentation and MUST NOT refuse to dial a peer that advertises `Call` support.

---

## Appendix B: Example namespace (non-normative)

Consider a namespace `build_alerts` where a CI peer emits build failure envelopes to a coding-agent peer, and the agent emits acknowledgment envelopes back. Neither side is privileged — this is a symmetric flow.

The namespace defines its payload schemas:

```protobuf
syntax = "proto3";
package example.build_alerts.v1;

message BuildFailure {
  string repo = 1;
  string branch = 2;
  string commit_sha = 3;
  string log_url = 4;
  int64 failed_at_unix = 5;
}

message BuildFailureAck {
  string envelope_id_acked = 1;
  string agent_decision = 2;  // "investigating" | "deferred" | "ignored"
}
```

The CI peer emits:

```
Envelope {
  envelope_id:     "1fb3c...e9"
  ts:              2026-04-09T10:14:22Z
  namespace:       "build_alerts"
  kind:            "failure"
  correlation_id:  ""
  payload:         Any(BuildFailure { repo: "acme/api", branch: "main", ... })
  metadata:        { "trace_id": "7c4..." }
}
```

The agent peer receives it, processes it, and emits on the same stream:

```
Envelope {
  envelope_id:     "8ba94...a1"
  ts:              2026-04-09T10:14:23Z
  namespace:       "build_alerts"
  kind:            "ack"
  correlation_id:  "1fb3c...e9"
  payload:         Any(BuildFailureAck { envelope_id_acked: "1fb3c...e9", agent_decision: "investigating" })
  metadata:        { "trace_id": "7c4..." }
}
```

This is a complete Tendril interaction. Nothing more is needed.

---

## Appendix C: Change log

- **v0.1 (2026-04-09)** — Initial draft. Seven-field envelope, gRPC Open+Call, per-namespace bearer auth, schema validation at the boundary.

---

Tendril v0.1 is a Draft specification. Feedback, issues, and reference implementations are welcome at [https://github.com/zenprocess/tendril](https://github.com/zenprocess/tendril).
