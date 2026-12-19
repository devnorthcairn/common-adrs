# Split production ownership between a platform team and product teams

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should own each service in production?

Ownership in production decides who is responsible for reliability, who is called when things break and who prioritizes operational fixes. Unclear ownership is a common cause of slow incident response.

**Options considered:**

- The team that builds it runs it
- A separate operations team
- Platform team for shared services, teams for the rest (chosen)

## Decision

We will split production ownership between a platform team and product teams.

_Add the reasons this answer fits your organization._

## Consequences

- Shared infrastructure is run by specialists while teams own their services.
- The boundary between the platform and product teams needs to be clear.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-ownership).
