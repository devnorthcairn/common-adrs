# Alert people directly from our monitoring tool

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people be alerted and incidents coordinated?

When systems fail, the right person needs to know quickly and know what to do. A shared incident process shortens outages and makes follow-up reviews consistent.

**Options considered:**

- PagerDuty
- Another dedicated on-call service
- Our monitoring tool's alerting (chosen)
- Alerts to a chat channel

## Decision

We will alert people directly from our monitoring tool.

_Add the reasons this answer fits your organization._

## Consequences

- There's no extra tool to buy or set up.
- Rotas, escalation and incident records are basic.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/incident-management).
