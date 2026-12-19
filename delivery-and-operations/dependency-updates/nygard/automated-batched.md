# Batch automated dependency updates on a regular schedule

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

**Options considered:**

- Automated pull requests, merged promptly
- Automated pull requests, batched on a schedule (chosen)
- Planned upgrade work
- Only when we need a fix or feature

## Decision

We will batch automated dependency updates on a regular schedule.

_Add the reasons this answer fits your organization._

## Consequences

- Update work is predictable and less disruptive.
- Fixes wait for the next batch unless urgent ones skip the queue.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates).
