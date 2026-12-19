# Send alerts to a team chat channel

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people be alerted and incidents coordinated?

When systems fail, the right person needs to know quickly and know what to do. A shared incident process shortens outages and makes follow-up reviews consistent.

**Options considered:**

- PagerDuty
- Another dedicated on-call service
- Our monitoring tool's alerting
- Alerts to a chat channel (chosen)

## Decision

We will send alerts to a team chat channel.

_Add the reasons this answer fits your organization._

## Consequences

- Everyone sees alerts where they already work.
- Out-of-hours alerts are easy to miss, and nobody is clearly responsible.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/incident-management).
