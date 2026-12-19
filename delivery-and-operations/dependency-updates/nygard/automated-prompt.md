# Update dependencies through automated pull requests merged promptly

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

**Options considered:**

- Automated pull requests, merged promptly (chosen)
- Automated pull requests, batched on a schedule
- Planned upgrade work
- Only when we need a fix or feature

## Decision

We will update dependencies through automated pull requests merged promptly.

_Add the reasons this answer fits your organization._

## Consequences

- Updates are small and security fixes arrive quickly.
- The steady stream of pull requests needs good tests and attention.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates).
