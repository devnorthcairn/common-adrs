# Count work as done once it is deployed to production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** When should work count as done?

A shared definition of done stops work being reported as finished when it still needs testing, deployment or checking. It also makes progress comparable across teams.

**Options considered:**

- Merged after review and tests
- Deployed to a test environment
- Deployed to production (chosen)
- Released and checked in production

## Decision

We will count work as done once it is deployed to production.

_Add the reasons this answer fits your organization._

## Consequences

- Done means users can get the change.
- Teams need a reliable path to production to finish anything.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/definition-of-done).
