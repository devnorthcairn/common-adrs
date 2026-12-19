# Have the team that builds each service run it in production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should own each service in production?

Ownership in production decides who is responsible for reliability, who is called when things break and who prioritizes operational fixes. Unclear ownership is a common cause of slow incident response.

**Options considered:**

- The team that builds it runs it (chosen)
- A separate operations team
- Platform team for shared services, teams for the rest

## Decision

We will have the team that builds each service run it in production.

_Add the reasons this answer fits your organization._

## Consequences

- Teams feel the impact of their design choices and fix problems at the source.
- Teams need operations skills and carry on-call duty.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-ownership).
