# Track application errors through logs and alert rules

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we capture and triage application errors?

Errors users hit should reach the team that can fix them, with enough detail to act. A shared approach makes errors visible and triage consistent across products.

**Options considered:**

- Sentry
- Our monitoring tool's error tracking
- Error logs and alert rules (chosen)

## Decision

We will track application errors through logs and alert rules.

_Add the reasons this answer fits your organization._

## Consequences

- There's nothing new to buy.
- Duplicate errors are hard to group and prioritize.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/error-tracking).
