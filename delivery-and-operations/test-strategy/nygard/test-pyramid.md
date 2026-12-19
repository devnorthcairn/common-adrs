# Balance automated tests as a pyramid, mostly unit tests

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we balance our automated tests?

The mix of automated tests decides how quickly feedback arrives and how much confidence each release has. A shared strategy keeps pipelines fast and tests worth maintaining.

**Options considered:**

- Mostly unit tests, fewer end-to-end tests (chosen)
- Mostly integration tests
- Mostly end-to-end tests
- Based on the risk of each area

## Decision

We will balance automated tests as a pyramid, mostly unit tests.

_Add the reasons this answer fits your organization._

## Consequences

- Tests are fast and pinpoint failures.
- Unit tests can miss problems where components meet.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-strategy).
