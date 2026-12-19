# Test load in production with gradual rollouts and monitoring

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

**Options considered:**

- Automated load tests on every release
- Before major releases or peak periods
- Gradual rollouts watched in production (chosen)
- Only when problems appear

## Decision

We will test load in production with gradual rollouts and monitoring.

_Add the reasons this answer fits your organization._

## Consequences

- Real traffic shows real behavior.
- Some users can be affected before a problem is spotted.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/load-testing).
