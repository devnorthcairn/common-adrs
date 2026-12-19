# Count work as done once it is deployed to a test environment

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** When should work count as done?

A shared definition of done stops work being reported as finished when it still needs testing, deployment or checking. It also makes progress comparable across teams.

**Options considered:**

- Merged after review and tests
- Deployed to a test environment (chosen)
- Deployed to production
- Released and checked in production

## Decision

We will count work as done once it is deployed to a test environment.

_Add the reasons this answer fits your organization._

## Consequences

- Others can try the work before it reaches users.
- Problems that only show in production are found later.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/definition-of-done).
