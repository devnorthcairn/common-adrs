# Make all production changes without downtime

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we handle changes that would cause downtime?

Planned downtime affects users, support teams and anyone with service commitments. A shared approach sets expectations and shapes how deployments and database changes are designed.

**Options considered:**

- Zero-downtime changes only (chosen)
- Regular maintenance windows
- Agree downtime for each change

## Decision

We will make all production changes without downtime.

_Add the reasons this answer fits your organization._

## Consequences

- Users are never interrupted by planned work.
- Deployments and database changes need more careful design.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/maintenance-windows).
