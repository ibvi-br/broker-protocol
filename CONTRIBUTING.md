# Contributing to broker-protocol

Thanks for the interest. This project is intentionally narrow: it's a wire
contract, not a framework. Contribution bar is domain-correctness and
interoperability, not line count.

## What belongs here

- New optional fields on existing messages (additive, no breaking)
- New message types within existing `v<N>` packages
- Clearer documentation on existing fields
- Example usage in docs/
- Bug reports on broken or ambiguous definitions

## What doesn't belong here

- Agent framework code, runtime, SDK wrappers
- Opinionated prompt templates or LLM configurations
- Business logic, scoring algorithms, pipeline opinions
- UI components
- Commission/legal/locale tables

If you're building something downstream (an agent, a CRM, a chat widget),
it goes in a separate repository. This repo stays minimal.

## Adding a field

1. Open an issue describing the use case
2. Discuss whether the field is (a) additive within existing package, (b)
   requires new package version, or (c) belongs downstream
3. Submit PR with:
   - Updated `.proto` file
   - CHANGELOG.md entry
   - No changes to existing field numbers (breaks wire compatibility)

## Versioning rules

- Packages use `v<N>` suffix (`ibvi.crm.v1`). Version is part of the import path.
- Additive changes (new optional fields, new messages) stay within `v<N>`.
- Breaking changes (field removal, type change, semantic change) require
  `v<N+1>` file coexisting with `v<N>` for minimum 90 days.
- `buf breaking` runs in CI and rejects breaking changes to existing `v<N>`.

## Testing

```bash
buf lint
buf breaking --against '.git#branch=main'
```

## Governance

Small project, short rules:

1. IBVI maintainers review and merge PRs
2. No PR is rejected solely because it benefits a competitor of IBVI
3. Roadmap discussions happen in GitHub Discussions
4. If project reaches significant adoption, formal governance will be
   re-evaluated (see ibvi-platform ADR-0007)

Code of conduct: be kind, be concrete, assume good faith.

## Copyright

By contributing you license your contribution under Apache 2.0 (same as
the project). Attribution via git history.
