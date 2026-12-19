# Test failure handling through disaster recovery exercises only

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

**Options considered:**

- Planned game days
- Automated fault injection in test
- Controlled fault injection in production
- Disaster recovery exercises only (chosen)

## Decision

We will test failure handling through disaster recovery exercises only.

_Add the reasons this answer fits your organization._

## Consequences

- Recovery from the biggest failures is proven.
- Smaller, more common failures are not tested.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing).
