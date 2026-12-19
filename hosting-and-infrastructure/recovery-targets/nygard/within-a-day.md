# Recover critical systems within a day, losing at most hours of data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

**Options considered:**

- Minutes, with almost no data lost
- Within an hour, losing minutes of data
- Within a day, losing hours of data (chosen)
- Best effort, no formal target

## Decision

We will recover critical systems within a day, losing at most hours of data.

_Add the reasons this answer fits your organization._

## Consequences

- Recovery can rely on backups, which keeps costs down.
- A serious failure means a day of disruption and some work redone.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets).
