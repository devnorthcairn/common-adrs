# Have a separate operations team run services in production

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should own each service in production?

Ownership in production decides who is responsible for reliability, who is called when things break and who prioritizes operational fixes. Unclear ownership is a common cause of slow incident response.

**Options considered:**

- The team that builds it runs it
- A separate operations team (chosen)
- Platform team for shared services, teams for the rest

## Decision

We will have a separate operations team run services in production.

_Add the reasons this answer fits your organization._

## Consequences

- Development teams can focus on building.
- Handovers between teams slow fixes and blur responsibility.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-ownership).
