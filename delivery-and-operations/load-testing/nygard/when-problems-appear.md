# Investigate performance only when problems appear

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

**Options considered:**

- Automated load tests on every release
- Before major releases or peak periods
- Gradual rollouts watched in production
- Only when problems appear (chosen)

## Decision

We will investigate performance only when problems appear.

_Add the reasons this answer fits your organization._

## Consequences

- No time is spent on load testing up front.
- Users find performance problems first.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/load-testing).
