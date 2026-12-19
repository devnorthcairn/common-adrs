# Decide test coverage by the risk of each area

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we balance our automated tests?

The mix of automated tests decides how quickly feedback arrives and how much confidence each release has. A shared strategy keeps pipelines fast and tests worth maintaining.

**Options considered:**

- Mostly unit tests, fewer end-to-end tests
- Mostly integration tests
- Mostly end-to-end tests
- Based on the risk of each area (chosen)

## Decision

We will decide test coverage by the risk of each area.

_Add the reasons this answer fits your organization._

## Consequences

- Effort goes where failures would hurt most.
- Teams need shared judgment about what is risky.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-strategy).
