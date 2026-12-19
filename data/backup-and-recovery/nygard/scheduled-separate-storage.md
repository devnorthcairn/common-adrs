# Take scheduled backups to separate, isolated storage

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

**Options considered:**

- Provider-managed point-in-time restore
- Scheduled backups to separate storage (chosen)
- Replicated standby with failover
- Point-in-time restore plus isolated backups

## Decision

We will take scheduled backups to separate, isolated storage.

_Add the reasons this answer fits your organization._

## Consequences

- Backups survive a compromised or deleted primary account.
- We must test restores regularly and manage retention ourselves.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery).
