# Keep a replicated standby with failover for data recovery

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

**Options considered:**

- Provider-managed point-in-time restore
- Scheduled backups to separate storage
- Replicated standby with failover (chosen)
- Point-in-time restore plus isolated backups

## Decision

We will keep a replicated standby with failover for data recovery.

_Add the reasons this answer fits your organization._

## Consequences

- We can recover from an outage within minutes.
- Replication copies mistakes and deletions too, so it doesn't replace backups.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery).
