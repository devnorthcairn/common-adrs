# Enforce code style with formatters and linters in CI

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep code style consistent?

Consistent code is easier to read, review and change. Automating style removes a common source of review noise.

**Options considered:**

- Automatic formatters and linters enforced in CI (chosen)
- Shared editor settings
- A written style guide

## Decision

We will enforce code style with formatters and linters in CI.

_Add the reasons this answer fits your organization._

## Consequences

- Style is rarely debated in reviews.
- Introducing it to existing code creates one large formatting change.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/code-style).
