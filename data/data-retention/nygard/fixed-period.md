# Keep all data for one fixed retention period

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep personal and operational data?

Keeping data longer than needed adds cost and privacy risk, while deleting it too soon can break legal or business requirements. A clear retention rule gives systems something concrete to implement.

**Options considered:**

- A retention schedule per data category
- One fixed period for everything (chosen)
- Keep until someone asks for deletion

## Decision

We will keep all data for one fixed retention period.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple to explain and implement.
- Some data is kept longer than necessary, and some not long enough.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-retention).
