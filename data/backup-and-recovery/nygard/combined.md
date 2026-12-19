# Combine point-in-time restore with isolated backups

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

**Options considered:**

- Provider-managed point-in-time restore
- Scheduled backups to separate storage
- Replicated standby with failover
- Point-in-time restore plus isolated backups (chosen)

## Decision

We will combine point-in-time restore with isolated backups.

_Add the reasons this answer fits your organization._

## Consequences

- We cover both everyday mistakes and serious incidents such as ransomware.
- We pay for two mechanisms and must test both.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery).
