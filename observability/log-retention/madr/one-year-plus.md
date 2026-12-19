---
status: accepted
date: YYYY-MM-DD
---

# Keep security and audit logs for at least a year

## Context and Problem Statement

How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

## Considered Options

* About 30 days
* About 90 days
* Recent logs hot, older logs archived
* A year or more for security and audit logs

## Decision Outcome

Chosen option: "A year or more for security and audit logs", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because investigations and audits can look back far enough
* Bad, because storage costs and personal data in logs need managing

## Pros and Cons of the Options

### About 30 days

* Good, because costs stay low, and recent incidents can be investigated
* Bad, because older events can't be investigated or audited

### About 90 days

* Good, because most investigations and trend analysis are covered
* Bad, because costs are higher, especially for verbose logs

### Recent logs hot, older logs archived

* Good, because long retention is affordable
* Bad, because searching archived logs is slow and may cost extra

### A year or more for security and audit logs

* Good, because investigations and audits can look back far enough
* Bad, because storage costs and personal data in logs need managing

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/log-retention).
