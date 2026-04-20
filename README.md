# broker-protocol

**Canonical Protobuf schemas for real estate broker agent systems.**

This repository contains versioned `.proto` definitions for domain entities
(Lead, Visit, Message, Conversation, etc.), cross-service event envelopes
(per RFC-003-style pattern), and HTTP wire contracts used by brokers,
agents, and CRMs in Brazilian real estate.

Licensed under Apache 2.0. Maintained by IBVI — used in the `ibvi-platform`
product (CRM + messaging + Hermes skills runtime). Published as a standalone
artifact so any broker, firm, or vendor can build tools that interoperate
with the same vocabulary.

## Why this exists

Today every proprietary CRM invents its own vocabulary: lead, contact,
prospect, suspect — all slightly different. Every AI-assistant startup in
the space rebuilds the same primitives from scratch. Broker tooling
fragments. No tool composes with another.

**This repo is the minimum interoperability surface** — just the wire
contract, no runtime, no framework, no opinionated SDK. Implementations
can be Go, TypeScript, Python, Rust, anything proto supports.

If you want a working reference broker agent built on top, see the separate
`ibvi-platform` product. This repo is the substrate, not the product.

## Scope

What's here:
- `proto/ibvi/core/v1/envelope.proto` — 8-field event envelope (tenant_id,
  event_id, event_type, aggregate_id, occurred_at, published_at, trace_id,
  payload) for cross-service events
- `proto/ibvi/crm/v1/events.proto` — LeadCreated, LeadAssigned, ProposalSubmitted
- `proto/ibvi/crm/v1/api.proto` — HTTP request/response types for CRM-like
  services: Lead, Visit, CreateLead, QueryLeads, etc.
- `proto/ibvi/chat/v1/events.proto` — ConversationOpened, MessageReceived
- `proto/ibvi/messaging/v1/api.proto` — Conversation, Message, Send/Create types

What's **not** here:
- Any specific agent framework or runtime
- Prompt templates, LLM configuration
- Business logic, pipelines, scoring algorithms
- UI, mobile app, chat widget
- Commission tables, legal templates, localized regulation

Those belong in downstream projects. This repo holds only what multiple
independent broker systems need to agree on to talk to each other.

## Using the protos

### Generate Go types

```bash
buf generate
# Consumes buf.yaml + buf.gen.yaml
```

### Generate Python / TypeScript

Pin versions in `buf.gen.yaml`. Examples in [docs/codegen.md](docs/codegen.md).

### Consume via Go module (after git tagging releases)

```go
import (
    corev1 "github.com/ibvi-br/broker-protocol/gen/go/core/v1"
    crmv1  "github.com/ibvi-br/broker-protocol/gen/go/crm/v1"
)
```

Pre-release consumers: use `go get github.com/ibvi-br/broker-protocol@main`.

## Versioning

Semver on the repo. Per-package versioning on the proto packages themselves
(`ibvi.crm.v1` stays v1 even when repo hits v2 for unrelated changes).

Breaking changes detected via `buf breaking` in CI. Additive changes
(new optional fields, new messages) stay within current `v<N>`. Breaking
changes (field removal, type change) require `v<N+1>` coexisting for
minimum 90 days.

Full rules: [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Issues and PRs welcome. This is a spec project — the bar is domain-correctness
and interoperability, not line count. See [CONTRIBUTING.md](CONTRIBUTING.md).

Governance is deliberately minimal for now. If adoption grows significantly,
formalization path is documented in ibvi-platform [ADR-0007](https://github.com/ibvi-br/ibvi-platform/blob/main/docs/adr/0007-broker-protocol-scope.md)
(re-evaluate Q2 2027).

## Related

- [ibvi-platform](https://github.com/ibvi-br/ibvi-platform) — reference
  implementation consuming these protos (private; Apache 2.0 status TBD)

## License

Apache License 2.0. See [LICENSE](LICENSE).
