# Recover critical systems within an hour, losing at most minutes of data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

**Options considered:**

- Minutes, with almost no data lost
- Within an hour, losing minutes of data (chosen)
- Within a day, losing hours of data
- Best effort, no formal target

## Decision

We will recover critical systems within an hour, losing at most minutes of data.

_Add the reasons this answer fits your organization._

## Consequences

- Outages are short and data loss is small.
- It needs a standby environment and practiced recovery steps.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets).
