# Tendril: A Peer-Symmetric Typed-Envelope Transport for Heterogeneous Multi-Agent Systems

**V. Vladescu** ([@vvladescu](https://github.com/vvladescu), standra.ai / zenprocess)

_Draft v0.1 · 2026-04-09_

---

## Abstract

Existing agent communication standards assume asymmetry between the two ends of a connection. Google's Agent2Agent (A2A) protocol models task delegation from a "client agent" to a "remote agent" and streams responses server→client only via Server-Sent Events. Anthropic's Model Context Protocol (MCP) models a client calling a tool server. Message brokers provide transport but no agent-specific envelope. None of these cleanly express the case where two autonomous agent processes — potentially running different underlying large language models, on different hosts, governed by different teams — need a single long-lived connection on which either side can push typed events whenever something happens.

We present **Tendril**, a peer-symmetric typed-envelope transport protocol that addresses this specific gap. Tendril defines a seven-field protocol buffers envelope and a two-RPC gRPC service (`Open` bidirectional stream, `Call` unary shorthand) with namespace-only routing, per-namespace bearer token authentication, and schema validation at the receiving boundary. The design is deliberately narrow: Tendril does not define identity, discovery, task lifecycle, tool-calling, content schemas, or persistence, leaving these concerns to composable higher layers (ANP, A2A, MCP, CACP, CloudEvents, message brokers).

This paper motivates the design, surveys the adjacent protocol landscape, and positions Tendril as a transport primitive that existing agent standards may adopt as a lower layer rather than compete with. Tendril v0.1 is a draft specification; empirical validation via reference implementations and deployment experience is planned for v0.2.

---

## 1. Introduction

A tendril, in botany, is the slender coiling extension a climbing plant sends out to find a support — a grape vine reaching for a trellis, a pea plant hooking onto wire. Two tendrils meeting each other is an apt visual for what this paper addresses: the case where two autonomous agent processes need to find each other and establish a symmetric, persistent, typed connection, with neither side asking permission and both free to speak whenever something happens.

Large language model (LLM) agents are increasingly deployed as long-lived processes rather than one-shot tool calls. A coding agent running continuously in a developer's worktree may need to react to build failures pushed by a CI system, deployment events pushed by an infrastructure controller, or configuration recommendations pushed by a second agent observing its behavior. Conversely, a dispatcher agent may need to accept status updates from many agent processes running different underlying models, on different machines, without knowing their identities in advance.

Existing agent communication standards do not cleanly express this pattern. Section 2 surveys the landscape. Sections 3 and 4 present the Tendril design and rationale. Section 5 positions Tendril relative to existing protocols. Section 6 describes the v0.2 validation plan. Section 7 discusses risks and open questions.

### 1.1 Scope

This document covers three things:

1. **A precise characterization of the symmetric peer transport gap.** No current agent standard supports long-lived bidirectional channels where both peers can emit unsolicited typed events over a single connection. The gap is structural rather than accidental.
2. **A minimal protocol design that fills the gap.** Seven fields, two RPCs, namespace-only routing, per-namespace bearer auth. Every element is load-bearing; removing any breaks a documented use case.
3. **Explicit composability with existing standards.** Tendril is positioned as a layer beneath A2A, MCP, ANP, and CloudEvents rather than a competitor. Adapters and mapping rules are sketched in Section 5.

This is a design white paper, not a benchmark paper. Empirical validation via reference implementations and deployment experience is scheduled for the v0.2 release; a companion report with measured results will accompany it.

---

## 2. Related protocols and landscape

### 2.1 Google Agent2Agent (A2A)

A2A is a task-delegation protocol released by Google in April 2025 and donated to the Linux Foundation in June 2025, where it is now governed by 100+ backers including AWS, Cisco, Microsoft, Salesforce, SAP, and ServiceNow. A2A defines a task-centric data model (Task, Message, Artifact, AgentCard) with JSON-RPC/HTTP, gRPC, and HTTP/REST bindings. Streaming is specified as Server-Sent Events initiated by a client via `message/stream`, and unsolicited server-to-client updates arrive via HTTP webhooks on a separate side channel. The model is "client agent delegates to remote agent" — asymmetric by design.

Discussion threads on the A2A GitHub (notably around duplex streams and non-HTTP transports) indicate that true symmetric peer semantics would require substantive changes to the A2A data model, not merely a new binding. A2A and Tendril are complementary: an A2A implementation may use Tendril as a lower-layer transport by mapping A2A Messages onto a single Tendril namespace.

### 2.2 Anthropic Model Context Protocol (MCP)

MCP is a client-server protocol for exposing tools, resources, and prompts to an LLM application. Transports include stdio and Streamable HTTP, with WebSocket proposed in SEP-1288. MCP's 2026 roadmap explicitly preserves the client-server asymmetry — the tool provider is always one role, the LLM client another. MCP is orthogonal to Tendril: it describes what tools an agent may call, not how two agents connect.

### 2.3 Agent Network Protocol (ANP)

ANP is a three-layer protocol published by the W3C AI Agent Protocol Community Group. It defines decentralized identity via DIDs (specifically `did:wba`), meta-protocol negotiation, and an application layer, positioning itself as "HTTP of the Agentic Web." ANP is the only genuinely peer-symmetric effort in the landscape but has low adoption as of Q1 2026 and focuses on identity/discovery rather than transport mechanics. An ANP deployment may use Tendril as the transport beneath its meta-protocol layer once peers have established identity via DIDs.

### 2.4 Agent Envelope Exchange (AEE)

AEE is an IETF Internet-Draft published February 2026 defining a minimal, transport-independent JSON envelope for agents with fields covering identity, correlation, tracing, and priority. AEE explicitly separates message routing from domain intent, which aligns with Tendril's philosophy. However, AEE standardizes a JSON envelope without defining streaming or peer connection semantics. Tendril and AEE are structurally compatible: a Tendril envelope may be mapped to an AEE envelope at a gateway by translating field names and encoding the payload as base64 JSON.

### 2.5 CloudEvents

CloudEvents is a CNCF generic eventing envelope with transport bindings for HTTP, Kafka, NATS, and others. It is widely used in eventing platforms such as Google Eventarc and Oracle's event services. CloudEvents is narrower than Tendril in semantics (generic events rather than peer agents) and wider in transport scope (many bindings). A Tendril envelope maps to a CloudEvent by treating `namespace` as `source`, `kind` as `type`, `envelope_id` as `id`, and `payload` as `data`.

### 2.6 Multi-agent orchestration frameworks

Major frameworks emphasize multi-agent orchestration but handle distributed communication in different ways. Microsoft's AutoGen Distributed Runtime provides gRPC-based inter-process communication with a central host and multiple worker runtimes — a hub-and-spoke pattern, not symmetric peer streams. LangGraph Platform supports remote graphs through its platform API but mediates all communication. CrewAI and Swarm are primarily in-process orchestrators. Letta (MemGPT) runs multi-agent systems inside a single server. None of these ship a standalone peer transport that other frameworks can adopt without buying into the entire orchestrator.

### 2.7 Message brokers

Teams building distributed agent systems today frequently reach for Kafka, NATS, or Redis Streams and hand-roll an envelope format on top. Red Hat and Confluent promote Kafka as an "agent bus"; NATS is used similarly in lower-latency settings. There is no opinionated agent-specific layer above these brokers, and deployments vary widely in envelope design.

### 2.8 Historical protocols

FIPA-ACL and KQML from the 1990s and early 2000s established formal "communicative acts" semantics grounded in BDI agent models. Modern protocols borrow vocabulary but not the formal semantics — lightweight JSON-based designs are explicitly a counter-reaction. IBM's Agent Communication Protocol (ACP, May 2025) was a brief JSON-RPC/WebSocket entrant but merged into A2A under the Linux Foundation in August 2025. Ecma International published the Natural Language Interaction Protocol (NLIP) in December 2025 targeting human-to-agent and agent-to-agent use cases at the application layer.

---

## 3. Motivating Example

Consider two long-lived agent processes running on different hosts. Agent A is a dispatcher running Claude as its underlying model, coordinating work across a codebase. Agent B is a specialized code analyzer running a locally-hosted Qwen3-coder model on a GPU host, watching for patterns in the dispatcher's output.

The dispatcher needs to push task assignments to the analyzer whenever it decides a piece of work needs specialized review. The analyzer, independently, needs to push back observations whenever it detects something worth the dispatcher's attention — not just in response to a specific task, but whenever it sees a pattern emerge across multiple tasks.

What fails:

- **A2A** requires the dispatcher to act as "client" and the analyzer as "remote agent." The analyzer's unsolicited observations would need a separate webhook channel, which the dispatcher must host and address independently. There is no single long-lived connection.
- **MCP** requires one side to be a tool provider and the other to be a consumer. Neither role fits two peer agents.
- **A broker** (Kafka or NATS) would work, but requires both peers to agree on an envelope format, topic naming, and auth scheme from scratch. Every new agent pair re-invents these decisions.
- **gRPC with a custom service** would work, but couples the transport to a single schema; adding a new message type requires both peers to redeploy.
- **MCP over stdio with a custom server** requires one peer to be a subprocess of the other, which doesn't survive a host boundary.

Tendril makes this case trivial: both peers register a handler for a shared namespace (e.g., `"dispatch_analysis"`), open a single Channel, and emit typed envelopes to each other whenever they have something to say. Adding a third agent with yet another model is a matter of registering another handler and issuing another per-namespace token.

---

## 4. Design

### 4.1 The envelope

A Tendril envelope is a protocol buffers message with exactly seven fields:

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

Field roles are described in full in the normative specification [§3.1](spec.md#31-the-envelope-message). Here we note only the design-relevant properties: routing is by `namespace` only; payloads are protobuf `Any` with namespace-owned schemas; metadata is scoped to transport concerns and must not carry domain semantics.

### 4.2 The service

```protobuf
service Channel {
  rpc Open(stream Envelope) returns (stream Envelope);
  rpc Call(Envelope) returns (Envelope);
}
```

`Open` is a gRPC bidirectional stream; either peer may emit envelopes at any time. `Call` is a unary convenience RPC for request/response patterns. A conformant implementation MUST support `Open` and SHOULD support `Call`.

### 4.3 Peer symmetry

Peer symmetry is load-bearing. The implementation MUST NOT bake asymmetric roles into the transport layer. Any application-level asymmetry (one side is the "dispatcher" and the other is the "worker") is a policy concern of the namespace, not of Tendril. In practice, the peer that initiates the transport connection is typically the peer with a configured dial endpoint; this is an addressing concern, not a semantic one.

### 4.4 Namespace routing

Receivers MUST route incoming envelopes by `namespace` only. No inspection of `kind`, `payload`, or `metadata` is permitted for routing decisions. This constraint keeps the Tendril core stable forever: new domains register their own namespaces, schemas, and auth tokens without requiring any change to the core. Routing on `kind` or payload content is the single most common anti-pattern to guard against, and the specification is explicit on this point.

### 4.5 Per-namespace bearer authentication

Bearer tokens are scoped per namespace, not per channel. A token authorized for namespace A MUST NOT be accepted for envelopes in namespace B. This allows a single Tendril endpoint to host multiple independent caller domains with independent security boundaries — a necessary property for any deployment that wants to multiplex unrelated agent pairs over a shared transport.

### 4.6 Schema validation at the boundary

Receivers MUST validate inbound payload `type_url` against schemas registered for the target namespace and reject mismatches with a loud structured log event. This protects against namespace confusion and schema drift without requiring the core to understand any specific schema — the core only checks that the type URL matches what the handler registered.

---

## 5. Design Rationale

### 5.1 Why protocol buffers?

Tendril uses protocol buffers because the namespace payload field is `google.protobuf.Any`, which enables strongly typed, versioned payloads with efficient binary encoding. JSON Schema cannot express `Any` with equivalent strength. The cost is developer ergonomics: protobuf requires code generation and binary payloads are harder to inspect than JSON. For developer-facing scenarios that require JSON on the wire (e.g., browser clients), the protobuf canonical JSON mapping is available as a local convenience without changing the canonical binding.

### 5.2 Why exactly seven fields?

The envelope is deliberately minimal. `envelope_id` exists for logging, deduplication, and correlation. `ts` exists for latency measurement and reconnect diagnostics. `namespace` exists for routing. `kind` exists for handler dispatch within a namespace. `correlation_id` exists for request/response and thread threading. `payload` exists for the domain-owned typed body. `metadata` exists for transport-level concerns that must not pollute the payload. Adding more fields invites scope creep. Removing any breaks a documented use case.

### 5.3 Why namespace-only routing?

Routing on `kind` or on payload content creates hidden coupling between the Tendril core and individual domains: the core must know about every domain to route correctly, and every new domain requires a core change. Namespace-only routing keeps the core stable forever. Handlers own their namespace; the core owns the envelope shape and nothing else.

### 5.4 What Tendril deliberately leaves out

Tendril does NOT define agent discovery, identity, task lifecycle, tool-calling, content schemas, persistence, billing, or tenancy. These concerns belong to higher layers:

- Identity → ANP or DID-based solutions
- Task lifecycle → A2A
- Tool-calling → MCP
- Content schemas → CACP (for coding agents) or domain-specific standards
- Persistence → message brokers beneath Tendril
- Billing/tenancy → deployment-specific control planes

This "load-bearing silence" is as important as what the spec does define. Every one of these concerns could plausibly be added; adding any of them would make Tendril large, opinionated in ways it shouldn't be, and likely obsolete within a year as the adjacent standards evolve. By staying narrow, Tendril remains composable.

---

## 6. Relationship to Existing Protocols

Tendril is designed to compose with, not compete with, existing agent standards. A detailed protocol-by-protocol comparison appears in the normative specification [§7](spec.md#7-relationship-to-other-protocols). A summary:

| Protocol | Concern | Relationship to Tendril |
|---|---|---|
| A2A | Task delegation | Orthogonal; A2A may use Tendril as transport by mapping Messages to a namespace |
| MCP | Tool calling | Orthogonal; different protocol layer entirely |
| ANP | Identity, discovery | Complementary; ANP may use Tendril as transport after DID identity is established |
| AEE | JSON envelope | Structurally compatible; mappable at a gateway |
| CloudEvents | Generic eventing | Mappable 1:1 at the envelope level |
| CACP | Coding-agent content | Orthogonal; CACP payloads carried inside Tendril envelopes |

---

## 7. Implementation roadmap

Tendril v0.1 ships as a specification with no empirical validation. That is intentional for a v0.1 draft, and we are explicit about it rather than hedging. The v0.2 roadmap comprises:

1. **Reference implementations** in Python, Go, and TypeScript, each satisfying the conformance checklist in the normative specification [Appendix A](spec.md#appendix-a-conformance-checklist). Implementations will be published at `tendril-py`, `tendril-go`, and `tendril-ts`.
2. **Polyglot interoperability tests** that verify a Python peer and a Go peer (or any two language pairs) interoperate on the same channel with no shape mismatches, schema drift, or auth confusion.
3. **Deployment experience via the standra.ai dispatch pipeline**, where heterogeneous agent processes exchange typed envelopes in production-shaped workloads. Lessons will inform v0.2 spec updates.
4. **Protocol bridging demonstrations**: an A2A-to-Tendril gateway, a CloudEvents-to-Tendril adapter, and an AEE-to-Tendril mapper, verifying that Tendril composes cleanly with adjacent standards rather than replacing them.

Measured results from this roadmap will be reported in a companion document released alongside v0.2.

---

## 8. Discussion

### 8.1 Adoption risk relative to A2A

A2A has significant momentum — Linux Foundation governance, 100+ backers, and vendor SDKs in multiple languages. A new transport standard must be obviously complementary to avoid being perceived as a fragmentation play. Tendril's positioning as a layer beneath A2A (rather than a replacement for it) and its explicit non-goals around task delegation are both intentional responses to this risk. The health metric we care about is not "Tendril replaces A2A" but "A2A implementations adopt Tendril as their preferred lower-layer transport for peer-symmetric use cases."

### 8.2 gRPC vs. JSON ergonomics

The current community default for agent protocols is JSON-RPC over HTTP, valued for developer ergonomics and ease of debugging. A new standard that ships gRPC as the only binding would face adoption headwinds. Tendril's response is to ship gRPC as canonical for correctness and performance, while leaving space for future non-gRPC bindings as profiles that preserve the envelope shape and peer semantics. Tooling — wire inspectors, canonical JSON mapping for debugging, protobuf schema registries — will matter more than the choice of binding itself.

### 8.3 Governance path

Tendril follows the JSON:API and JSON Feed precedents: a small maintainer group, narrow scope, strong backward-compatibility guarantees, and slow versioning cadence. If adoption justifies it, governance will move to a neutral foundation (Linux Foundation AI & Data or CNCF) at or before v1.0. The single-author BDFL phase is a deliberate choice — standards with unclear authorship tend to either die quickly or never make the initial design decisions that matter.

### 8.4 Open questions

Several questions remain open and will be addressed in v0.1.x or v0.2:

- **Reconnect behavior.** What does a well-behaved implementation do when a channel transport fails mid-stream? The specification calls for automatic reconnect without silent envelope drops, but the exact recovery protocol (resume, idempotent replay, fresh start with re-auth) is underspecified.
- **Heartbeat and liveness.** Tendril v0.1 does not define heartbeat envelopes. Deployments currently implement liveness at the namespace level. A standardized `kind` for heartbeats in a reserved namespace may be warranted.
- **Backpressure.** gRPC provides flow control at the transport level, but namespace handlers may be slower than the stream. The specification is silent on how handlers signal backpressure to senders. This may require a new metadata key.
- **Cross-language protobuf `Any` ergonomics.** Registering and unpacking `Any` payloads varies in ease across protobuf language bindings. The reference implementations will document the recommended pattern for each language.

---

## 9. Conclusion

Tendril fills a narrow but specific gap in the agent protocol landscape: symmetric long-lived typed channels between autonomous agent processes that may be running different underlying LLMs. It is deliberately small, explicitly composable with existing standards, and positioned as a transport primitive rather than a competitor to A2A, MCP, ANP, AEE, or CloudEvents.

v0.1 is a draft specification published at https://github.com/zenprocess/tendril as part of the standra.ai open standards effort. Feedback, issues, and reference implementations are welcome.

---

## References

1. A2A Protocol Specification — https://a2a-protocol.org/latest/specification/
2. Linux Foundation — A2A Protocol Project — https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project
3. Model Context Protocol Specification — https://modelcontextprotocol.io/
4. Agent Network Protocol (W3C CG) — https://agent-network-protocol.com/
5. Agent Envelope Exchange (IETF Internet-Draft, Feb 2026) — https://datatracker.ietf.org/
6. CloudEvents Specification — https://cloudevents.io/
7. AutoGen Distributed Runtime — https://microsoft.github.io/autogen/stable/user-guide/core-user-guide/framework/distributed-agent-runtime.html
8. JSON:API Specification — https://jsonapi.org/
9. JSON Feed Specification — https://jsonfeed.org/
10. CACP — Compressed Agent Communication Protocol — https://github.com/zenprocess/cacp
11. Axiom — Rule Definition Language for AI coding agents — https://github.com/zenprocess/axiom
12. standra.ai — https://standra.ai

---

Tendril v0.1 is a draft specification. This white paper will be updated alongside the specification as reference implementations land.
