# Rehearse failures in planned game days

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

**Options considered:**

- Planned game days (chosen)
- Automated fault injection in test
- Controlled fault injection in production
- Disaster recovery exercises only

## Decision

We will rehearse failures in planned game days.

_Add the reasons this answer fits your organization._

## Consequences

- Teams practice responding and find gaps in runbooks.
- Each game day takes preparation and people's time.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing).
