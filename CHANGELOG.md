# CHANGELOG

Semver on the repo. Proto package versioning (`v1`, `v2`, ...) tracked
separately per package.

## 0.1.0 — 2026-04-20

Initial public release. Extracted from `ibvi-platform` proto tree.

### Packages

- `ibvi.core.v1` — `Envelope` (8-field cross-service event wrapper)
- `ibvi.crm.v1` — Events (LeadCreated, LeadAssigned, ProposalSubmitted) +
  HTTP API types (Lead, Visit, CreateLead, QueryLeads, etc.)
- `ibvi.chat.v1` — Events (ConversationOpened, MessageReceived)
- `ibvi.messaging.v1` — HTTP API types (Conversation, Message, Send, Create)

### Notes
- All packages stay in `v1` for forseeable future. Breaking changes require
  `v2` coexisting minimum 90 days.
- Go gen path: `github.com/ibvi-br/broker-protocol/gen/go/...`
- Python gen path: `broker_protocol.gen.*`
