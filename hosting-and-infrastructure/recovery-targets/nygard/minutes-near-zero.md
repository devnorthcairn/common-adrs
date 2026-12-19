# Recover critical systems within minutes with almost no data loss

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

**Options considered:**

- Minutes, with almost no data lost (chosen)
- Within an hour, losing minutes of data
- Within a day, losing hours of data
- Best effort, no formal target

## Decision

We will recover critical systems within minutes with almost no data loss.

_Add the reasons this answer fits your organization._

## Consequences

- Users barely notice an outage.
- It needs replication across sites, automation and regular testing, which is costly.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets).
