# Inject controlled faults in production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

**Options considered:**

- Planned game days
- Automated fault injection in test
- Controlled fault injection in production (chosen)
- Disaster recovery exercises only

## Decision

We will inject controlled faults in production.

_Add the reasons this answer fits your organization._

## Consequences

- We learn how the real system behaves under failure.
- It needs mature monitoring and safeguards to limit the impact on users.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing).
