# Shut down non-production environments out of hours

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

**Options considered:**

- Shut them down out of hours (chosen)
- Create them per change and delete them
- Run them at smaller sizes
- Share them across teams

## Decision

We will shut down non-production environments out of hours.

_Add the reasons this answer fits your organization._

## Consequences

- Costs fall sharply for little effort.
- Anyone working late or in other time zones needs a way to start them.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs).
