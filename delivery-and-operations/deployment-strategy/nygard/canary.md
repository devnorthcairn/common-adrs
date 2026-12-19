# Release with canary deployments

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

**Options considered:**

- Rolling update
- Blue-green
- Canary (chosen)
- Scheduled maintenance window

## Decision

We will release with canary deployments.

_Add the reasons this answer fits your organization._

## Consequences

- A small share of users sees the change first, limiting the impact of problems.
- We need good monitoring and traffic routing to judge each step.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy).
