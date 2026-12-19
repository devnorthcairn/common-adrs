---
status: accepted
date: YYYY-MM-DD
---

# Keep audit events in a central, tamper-evident log

## Context and Problem Statement

How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

## Considered Options

* A central, tamper-evident audit log
* The platform's built-in activity logs
* Each application keeps its own
* Ordinary application logs

## Decision Outcome

Chosen option: "A central, tamper-evident audit log", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because investigations and audits can rely on a complete, trustworthy record
* Bad, because every system must send consistent events, and the log needs its own access controls

## Pros and Cons of the Options

### A central, tamper-evident audit log

* Good, because investigations and audits can rely on a complete, trustworthy record
* Bad, because every system must send consistent events, and the log needs its own access controls

### The platform's built-in activity logs

* Good, because administrative actions are captured with little effort
* Bad, because actions inside our own applications aren't recorded

### Each application keeps its own

* Good, because each application records what matters for its domain
* Bad, because following one person's actions across systems is slow

### Ordinary application logs

* Good, because there is nothing extra to build
* Bad, because logs can be changed or deleted and are often kept too briefly for audits

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/audit-logging).
