# Count work as done once it is released and checked in production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** When should work count as done?

A shared definition of done stops work being reported as finished when it still needs testing, deployment or checking. It also makes progress comparable across teams.

**Options considered:**

- Merged after review and tests
- Deployed to a test environment
- Deployed to production
- Released and checked in production (chosen)

## Decision

We will count work as done once it is released and checked in production.

_Add the reasons this answer fits your organization._

## Consequences

- Done means the change is working for users, not just shipped.
- Items stay open longer while monitoring and checks happen.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/definition-of-done).
