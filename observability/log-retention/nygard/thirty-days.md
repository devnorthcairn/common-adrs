# Keep logs and telemetry for about 30 days

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

**Options considered:**

- About 30 days (chosen)
- About 90 days
- Recent logs hot, older logs archived
- A year or more for security and audit logs

## Decision

We will keep logs and telemetry for about 30 days.

_Add the reasons this answer fits your organization._

## Consequences

- Costs stay low, and recent incidents can be investigated.
- Older events can't be investigated or audited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-retention).
