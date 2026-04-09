# Contributing to Tendril

Tendril v0.1 is a Draft specification. Contributions are welcome in these forms.

## Feedback on the spec

Open an issue describing what's unclear, what's missing, or what you think should change. If you have a concrete proposal, a pull request against [SPEC.md](SPEC.md) is even better. For substantive changes, lead with the motivating use case, not the fix.

## Reference implementations

Tendril v0.1 is deliberately small. We expect reference implementations in at least three languages before declaring v1.0:

- **Python** — `tendril-py`
- **Go** — `tendril-go`
- **TypeScript** — `tendril-ts`

If you are building one, open an issue to coordinate naming and we will link it from the [README](README.md).

An implementation is conformant with v0.1 if it satisfies the checklist in [SPEC.md Appendix A](SPEC.md#appendix-a-conformance-checklist).

## Namespace examples

If you use Tendril in production, a non-normative example of your namespace schemas and wire pattern is valuable documentation for future implementers. Contribute examples under `examples/` as protobuf files with a short README. Examples should NOT prescribe semantics that belong in the core spec — they are illustrative, not normative.

## What's out of scope for v0.1

Per the [JSON:API](https://jsonapi.org) and [JSON Feed](https://jsonfeed.org) precedents, v0.1 aims for a minimal, opinionated core. Feature additions that expand the envelope shape, add routing semantics beyond namespace, or introduce new RPCs will be considered for v0.2+ based on real implementation feedback. Gain implementation experience before proposing new fields — a feature request without an implementation story behind it is unlikely to land.

The following are explicitly OUT of scope and will not be accepted in the core spec:

- Agent discovery, naming, or identity → see [ANP](https://agent-network-protocol.com)
- Task lifecycle, state machines, or delegation semantics → see [A2A](https://a2a-protocol.org)
- Tool-calling contracts or prompt formats → see [MCP](https://modelcontextprotocol.io)
- Message persistence, durability, or replay → use a broker beneath Tendril
- Billing, quota, rate limiting, or tenancy

## Non-goals for contributions

Per the "load-bearing silence" design principle in [SPEC.md §1.3](SPEC.md#13-design-principles), what Tendril does NOT standardize is as important as what it does. Proposals that expand the core because a domain "would be cleaner with another field" will be declined. The correct extension path is a new namespace with its own schema, not a new Tendril field.

## Governance

Tendril is currently maintained as part of the [standra.ai](https://standra.ai) project. If adoption justifies it, governance will move to a neutral foundation (Linux Foundation AI & Data, or CNCF) at or before v1.0.

Until then: small maintainer group, narrow scope, strong backward-compatibility guarantees, slow versioning cadence.

## License

Contributions are accepted under the [Apache 2.0 License](LICENSE).
