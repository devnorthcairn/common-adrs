# Share non-production environments across teams

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

**Options considered:**

- Shut them down out of hours
- Create them per change and delete them
- Run them at smaller sizes
- Share them across teams (chosen)

## Decision

We will share non-production environments across teams.

_Add the reasons this answer fits your organization._

## Consequences

- Fewer environments are paid for.
- Teams wait for each other and changes collide.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs).
