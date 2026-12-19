---
status: accepted
date: YYYY-MM-DD
---

# Recover critical systems within a day, losing at most hours of data

## Context and Problem Statement

How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

## Considered Options

* Minutes, with almost no data lost
* Within an hour, losing minutes of data
* Within a day, losing hours of data
* Best effort, no formal target

## Decision Outcome

Chosen option: "Within a day, losing hours of data", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because recovery can rely on backups, which keeps costs down
* Bad, because a serious failure means a day of disruption and some work redone

## Pros and Cons of the Options

### Minutes, with almost no data lost

* Good, because users barely notice an outage
* Bad, because it needs replication across sites, automation and regular testing, which is costly

### Within an hour, losing minutes of data

* Good, because outages are short and data loss is small
* Bad, because it needs a standby environment and practiced recovery steps

### Within a day, losing hours of data

* Good, because recovery can rely on backups, which keeps costs down
* Bad, because a serious failure means a day of disruption and some work redone

### Best effort, no formal target

* Good, because there is no extra cost or process
* Bad, because nobody can say how long an outage will last or what will be lost

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets).
