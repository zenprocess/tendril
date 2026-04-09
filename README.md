<p align="center">
  <img src="docs/og-image.svg" alt="Tendril" width="800" />
</p>

# Tendril

> Peer-agent transport protocol for long-lived, symmetric, typed channels between autonomous agent processes.

**Status:** Draft v0.1 · 2026-04-09
**Part of:** [standra.ai](https://standra.ai) — open standards for AI-assisted engineering
**License:** [Apache 2.0](LICENSE)

Two agent processes open a single long-lived channel. Either side pushes typed envelopes to the other whenever something happens. Neither is privileged as "client" or "server" at the protocol level. Both may be running different underlying large language models.

This is the narrow gap that Google A2A, Anthropic MCP, and generic message brokers don't fill. Tendril is one layer beneath them — a neutral, typed, peer-symmetric transport primitive.

## Why "Tendril"

A tendril is the slender, coiling extension a climbing plant sends out to find and grip a support — a pea vine hooking onto wire, a passionflower wrapping a trellis. Two tendrils meeting each other is a surprisingly precise visual for a symmetric peer channel: organic, purposeful, mutually reaching, neither asking permission.

From Latin _tendere_, "to stretch." We didn't invent the word; we're just using it for the right thing.

## Position in the standra.ai stack

[standra.ai](https://standra.ai) is an open layer for orchestrating AI coding agents. Tendril is the **transport leg** of the standards stack:

| Layer | Standard | Repo | Concern |
|---|---|---|---|
| **Transport** | **Tendril** | _this repo_ | How two agent processes connect and exchange typed envelopes |
| **Content** | **CACP** | [zenprocess/cacp](https://github.com/zenprocess/cacp) | What a coding agent says inside an envelope |
| **Rules** | **Axiom** | [zenprocess/axiom](https://github.com/zenprocess/axiom) | How a repository describes its rules to an agent |
| **Verification** | **PawBench** | [zenprocess/pawbench](https://github.com/zenprocess/pawbench) | How you measure whether it worked |
| **Learning** | **Afterburn** | [zenprocess/afterburn](https://github.com/zenprocess/afterburn) | How yesterday's runs improve tomorrow's dispatch |

All five are engine-agnostic, framework-agnostic, and meant to compose. See the [standra.ai ecosystem overview](https://github.com/zenprocess/standra).

## What Tendril is

- **Peer-symmetric.** Either side of a channel can push envelopes at any time. No client/server asymmetry baked into the transport.
- **Typed.** Protobuf `Any` payloads with namespace-owned schemas, validated at the receiving boundary.
- **Namespace-routed.** Routing is solely by a caller-chosen namespace string. The Tendril core never evolves when a new use case is added — new domains register their own handlers, schemas, and auth tokens.
- **Auth-scoped.** Bearer tokens scoped per namespace, not per channel, so a single endpoint can host multiple independent caller domains with independent security boundaries.
- **Transport-agnostic.** The canonical binding is gRPC bidirectional streaming. Future versions may define WebSocket, Cap'n Proto RPC, or QUIC bindings as profiles that preserve the envelope shape and peer semantics.

## What Tendril is not

Tendril is narrow on purpose. If it were any wider, it would overlap with something that already exists. Specifically:

- Not a task-delegation protocol → see [A2A](https://a2a-protocol.org)
- Not a tool-calling protocol → see [MCP](https://modelcontextprotocol.io)
- Not an identity layer → see [ANP](https://agent-network-protocol.com)
- Not a message broker → Kafka, NATS, Redis Streams
- Not an agent content schema → see [CACP](https://github.com/zenprocess/cacp)
- Not a generic eventing envelope → see [CloudEvents](https://cloudevents.io)

Tendril is deliberately the narrow slice between "raw bytes on a socket" and "structured agent semantics": a wire envelope, a peer-symmetric channel, and nothing else.

## The envelope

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

Seven fields. Not six, not eight. See [spec.md §3.1](spec.md#31-the-envelope-message) for the normative field semantics and [§8.2](spec.md#82-why-exactly-seven-fields) for why every one of them is load-bearing.

## The service

```protobuf
service Channel {
  rpc Open(stream Envelope) returns (stream Envelope);
  rpc Call(Envelope) returns (Envelope);
}
```

`Open` is a bidirectional stream — both peers emit whenever. `Call` is a unary convenience RPC for request/response patterns. See [spec.md §3.2](spec.md#32-the-channel-service).

## Read the docs

- **[spec.md](spec.md)** — normative v0.1 specification
- **[paper.md](paper.md)** — motivation and design white paper
- **[envelope.proto](envelope.proto)** — canonical protobuf wire contract
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — how to contribute, governance, conformance

## Status

**v0.1 DRAFT.** The wire contract is stable. The spec may change in minor ways before v1.0 based on real implementation feedback.

Tendril follows the [JSON:API](https://jsonapi.org) and [JSON Feed](https://jsonfeed.org) precedent: narrow core, strong backward-compatibility guarantees, slow versioning cadence, no feature creep.

## Governance

Tendril is currently maintained as part of the [standra.ai](https://standra.ai) project. If adoption justifies it, governance will move to a neutral foundation (Linux Foundation AI & Data, CNCF) at or before v1.0.

## Why this exists

Every existing agent communication standard assumes one side is asking and the other is doing.

- A2A models a "client agent" delegating tasks to a "remote agent" and streams SSE server→client only.
- MCP models an LLM client calling a tool server.
- Message brokers provide transport but no agent-specific envelope.

None of these express the case where two autonomous agent processes — potentially running different LLMs, on different hosts, governed by different teams — need a single long-lived connection where either side can push typed events to the other whenever something happens. One agent might be Claude-backed, another Qwen-backed, another deterministic Python. All three need a neutral, typed wire between them.

Tendril addresses this specific gap. It is not a competitor to A2A, MCP, or CloudEvents — it is a layer beneath them that any of them may adopt as a transport.

## Related work

- Google [A2A Protocol](https://a2a-protocol.org) — task-delegation between agents
- Anthropic [Model Context Protocol](https://modelcontextprotocol.io) — agent-to-tool calling
- W3C CG [Agent Network Protocol](https://agent-network-protocol.com) — decentralized peer identity
- IETF Internet-Draft — Agent Envelope Exchange (AEE) — JSON envelope for agents
- CNCF [CloudEvents](https://cloudevents.io) — generic eventing envelope
- [JSON:API](https://jsonapi.org) and [JSON Feed](https://jsonfeed.org) — governance precedents for small focused standards

## Contact

Issues and pull requests: [github.com/zenprocess/tendril](https://github.com/zenprocess/tendril/issues).

---
<p align="center">
  <img src="docs/standra-footer.svg" alt="Part of standra.ai" width="400" />
</p>
