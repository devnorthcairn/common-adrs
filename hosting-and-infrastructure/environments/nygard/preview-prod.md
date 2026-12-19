# Use short-lived preview environments for each change before production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

**Options considered:**

- Development, test and production
- Development, staging and production
- Short-lived preview environments and production (chosen)
- Production only, with feature flags

## Decision

We will use short-lived preview environments for each change before production.

_Add the reasons this answer fits your organization._

## Consequences

- Every change gets its own environment for review and testing.
- We need fully automated provisioning and clean-up to control cost.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/environments).
