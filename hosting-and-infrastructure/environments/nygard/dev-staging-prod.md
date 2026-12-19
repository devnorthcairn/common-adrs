# Promote changes through development, staging and production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

**Options considered:**

- Development, test and production
- Development, staging and production (chosen)
- Short-lived preview environments and production
- Production only, with feature flags

## Decision

We will promote changes through development, staging and production.

_Add the reasons this answer fits your organization._

## Consequences

- Staging mirrors production closely, so releases are rehearsed first.
- Keeping staging close to production takes ongoing effort and cost.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/environments).
