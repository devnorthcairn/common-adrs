# Run automated load tests on every release

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

**Options considered:**

- Automated load tests on every release (chosen)
- Before major releases or peak periods
- Gradual rollouts watched in production
- Only when problems appear

## Decision

We will run automated load tests on every release.

_Add the reasons this answer fits your organization._

## Consequences

- Performance regressions are caught before they ship.
- Tests need a realistic environment and add time to the pipeline.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/load-testing).
