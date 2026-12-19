# Keep data according to a retention schedule for each category

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep personal and operational data?

Keeping data longer than needed adds cost and privacy risk, while deleting it too soon can break legal or business requirements. A clear retention rule gives systems something concrete to implement.

**Options considered:**

- A retention schedule per data category (chosen)
- One fixed period for everything
- Keep until someone asks for deletion

## Decision

We will keep data according to a retention schedule for each category.

_Add the reasons this answer fits your organization._

## Consequences

- Retention matches legal and business needs for each kind of data.
- Systems must support deleting or archiving data automatically.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-retention).
