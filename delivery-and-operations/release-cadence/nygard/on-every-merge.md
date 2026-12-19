# Release to production on every merge

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should we release to production?

Release frequency affects risk, feedback speed and how much process each release needs. Agreeing it sets expectations for teams, customers and support.

**Options considered:**

- On every merge (chosen)
- Daily or weekly
- At the end of each sprint
- Scheduled releases a few times a year

## Decision

We will release to production on every merge.

_Add the reasons this answer fits your organization._

## Consequences

- Changes reach users within minutes, in small, low-risk batches.
- It needs strong automated tests and monitoring.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/release-cadence).
