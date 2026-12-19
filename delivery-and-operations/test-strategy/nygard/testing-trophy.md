# Focus automated tests on integration between components

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we balance our automated tests?

The mix of automated tests decides how quickly feedback arrives and how much confidence each release has. A shared strategy keeps pipelines fast and tests worth maintaining.

**Options considered:**

- Mostly unit tests, fewer end-to-end tests
- Mostly integration tests (chosen)
- Mostly end-to-end tests
- Based on the risk of each area

## Decision

We will focus automated tests on integration between components.

_Add the reasons this answer fits your organization._

## Consequences

- Tests reflect real behavior with fewer mocks.
- They run slower and need realistic test environments.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-strategy).
