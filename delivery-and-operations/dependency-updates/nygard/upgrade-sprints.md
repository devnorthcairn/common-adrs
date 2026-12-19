# Update dependencies in planned upgrade work

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

**Options considered:**

- Automated pull requests, merged promptly
- Automated pull requests, batched on a schedule
- Planned upgrade work (chosen)
- Only when we need a fix or feature

## Decision

We will update dependencies in planned upgrade work.

_Add the reasons this answer fits your organization._

## Consequences

- Upgrades get focused time and testing.
- Dependencies fall far behind between upgrades, so each one is bigger and riskier.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates).
