# Rely on provider-managed point-in-time restore for data recovery

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

**Options considered:**

- Provider-managed point-in-time restore (chosen)
- Scheduled backups to separate storage
- Replicated standby with failover
- Point-in-time restore plus isolated backups

## Decision

We will rely on provider-managed point-in-time restore for data recovery.

_Add the reasons this answer fits your organization._

## Consequences

- Recovery to any recent moment is built in and needs little effort.
- Retention is limited to the provider's window, and a whole-account failure is not covered.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery).
