# Release straight to production behind feature flags

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

**Options considered:**

- Development, test and production
- Development, staging and production
- Short-lived preview environments and production
- Production only, with feature flags (chosen)

## Decision

We will release straight to production behind feature flags.

_Add the reasons this answer fits your organization._

## Consequences

- Changes reach users quickly and we test with real conditions.
- We need strong automated tests, flags and fast rollback.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/environments).
