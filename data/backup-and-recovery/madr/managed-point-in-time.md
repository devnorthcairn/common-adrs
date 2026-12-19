---
status: accepted
date: YYYY-MM-DD
---

# Rely on provider-managed point-in-time restore for data recovery

## Context and Problem Statement

How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

## Considered Options

* Provider-managed point-in-time restore
* Scheduled backups to separate storage
* Replicated standby with failover
* Point-in-time restore plus isolated backups

## Decision Outcome

Chosen option: "Provider-managed point-in-time restore", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because recovery to any recent moment is built in and needs little effort
* Bad, because retention is limited to the provider's window, and a whole-account failure is not covered

## Pros and Cons of the Options

### Provider-managed point-in-time restore

* Good, because recovery to any recent moment is built in and needs little effort
* Bad, because retention is limited to the provider's window, and a whole-account failure is not covered

### Scheduled backups to separate storage

* Good, because backups survive a compromised or deleted primary account
* Bad, because we must test restores regularly and manage retention ourselves

### Replicated standby with failover

* Good, because we can recover from an outage within minutes
* Bad, because replication copies mistakes and deletions too, so it doesn't replace backups

### Point-in-time restore plus isolated backups

* Good, because we cover both everyday mistakes and serious incidents such as ransomware
* Bad, because we pay for two mechanisms and must test both

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery).
