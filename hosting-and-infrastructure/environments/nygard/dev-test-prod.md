# Promote changes through development, test and production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

**Options considered:**

- Development, test and production (chosen)
- Development, staging and production
- Short-lived preview environments and production
- Production only, with feature flags

## Decision

We will promote changes through development, test and production.

_Add the reasons this answer fits your organization._

## Consequences

- Changes are tested away from production before release.
- We pay for and maintain three long-lived environments.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/environments).
