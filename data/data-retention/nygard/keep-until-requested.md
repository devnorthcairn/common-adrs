# Keep data until deletion is requested

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep personal and operational data?

Keeping data longer than needed adds cost and privacy risk, while deleting it too soon can break legal or business requirements. A clear retention rule gives systems something concrete to implement.

**Options considered:**

- A retention schedule per data category
- One fixed period for everything
- Keep until someone asks for deletion (chosen)

## Decision

We will keep data until deletion is requested.

_Add the reasons this answer fits your organization._

## Consequences

- Nothing is lost by accident.
- Storage grows, and holding personal data indefinitely can breach data protection law.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-retention).
