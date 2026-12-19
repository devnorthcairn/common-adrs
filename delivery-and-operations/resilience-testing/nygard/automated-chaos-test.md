# Inject faults automatically in test environments

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

**Options considered:**

- Planned game days
- Automated fault injection in test (chosen)
- Controlled fault injection in production
- Disaster recovery exercises only

## Decision

We will inject faults automatically in test environments.

_Add the reasons this answer fits your organization._

## Consequences

- Weaknesses are found continuously without risk to users.
- Test environments may not fail the way production does.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing).
