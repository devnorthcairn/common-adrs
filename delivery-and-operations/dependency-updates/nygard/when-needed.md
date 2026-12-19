# Update dependencies only when we need a fix or feature

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

**Options considered:**

- Automated pull requests, merged promptly
- Automated pull requests, batched on a schedule
- Planned upgrade work
- Only when we need a fix or feature (chosen)

## Decision

We will update dependencies only when we need a fix or feature.

_Add the reasons this answer fits your organization._

## Consequences

- There is no routine update work.
- Known vulnerabilities linger, and eventual upgrades are painful.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates).
