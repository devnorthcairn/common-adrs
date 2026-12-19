# Recover systems on a best-effort basis without formal targets

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

**Options considered:**

- Minutes, with almost no data lost
- Within an hour, losing minutes of data
- Within a day, losing hours of data
- Best effort, no formal target (chosen)

## Decision

We will recover systems on a best-effort basis without formal targets.

_Add the reasons this answer fits your organization._

## Consequences

- There is no extra cost or process.
- Nobody can say how long an outage will last or what will be lost.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets).
