# Run non-production environments at smaller sizes than production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

**Options considered:**

- Shut them down out of hours
- Create them per change and delete them
- Run them at smaller sizes (chosen)
- Share them across teams

## Decision

We will run non-production environments at smaller sizes than production.

_Add the reasons this answer fits your organization._

## Consequences

- Costs drop while environments stay available.
- Performance and scaling problems may not show until production.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs).
