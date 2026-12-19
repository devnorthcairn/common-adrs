# Run load tests before major releases and expected peaks

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

**Options considered:**

- Automated load tests on every release
- Before major releases or peak periods (chosen)
- Gradual rollouts watched in production
- Only when problems appear

## Decision

We will run load tests before major releases and expected peaks.

_Add the reasons this answer fits your organization._

## Consequences

- Effort goes where the risk is highest.
- Gradual slowdowns between tests go unnoticed.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/load-testing).
