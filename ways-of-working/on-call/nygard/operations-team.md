# Have a central operations or SRE team handle on-call

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we organize on-call support?

On-call decides who responds when production breaks and how quickly. It affects reliability, cost and staff wellbeing, and often has contractual or employment implications.

**Options considered:**

- Each team runs its own rota
- A central operations or SRE team (chosen)
- Follow the sun across time zones
- Business hours only

## Decision

We will have a central operations or SRE team handle on-call.

_Add the reasons this answer fits your organization._

## Consequences

- Developers are spared out-of-hours work, and response is consistent.
- Responders need good runbooks and escalation to the owning team.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-call).
