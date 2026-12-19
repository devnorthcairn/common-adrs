# Release with blue-green deployments

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

**Options considered:**

- Rolling update
- Blue-green (chosen)
- Canary
- Scheduled maintenance window

## Decision

We will release with blue-green deployments.

_Add the reasons this answer fits your organization._

## Consequences

- We switch traffic in one step and can switch back instantly.
- We need capacity for two full environments during a release.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy).
