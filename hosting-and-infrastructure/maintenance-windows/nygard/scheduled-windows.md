# Make disruptive changes in regular, announced maintenance windows

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we handle changes that would cause downtime?

Planned downtime affects users, support teams and anyone with service commitments. A shared approach sets expectations and shapes how deployments and database changes are designed.

**Options considered:**

- Zero-downtime changes only
- Regular maintenance windows (chosen)
- Agree downtime for each change

## Decision

We will make disruptive changes in regular, announced maintenance windows.

_Add the reasons this answer fits your organization._

## Consequences

- Users know when to expect disruption.
- Changes wait for the next window, and windows often fall out of hours.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/maintenance-windows).
