# Create short-lived environments per change and delete them after

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

**Options considered:**

- Shut them down out of hours
- Create them per change and delete them (chosen)
- Run them at smaller sizes
- Share them across teams

## Decision

We will create short-lived environments per change and delete them after.

_Add the reasons this answer fits your organization._

## Consequences

- Environments exist only while needed, and each change is tested in isolation.
- It needs fully automated infrastructure and test data.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs).
