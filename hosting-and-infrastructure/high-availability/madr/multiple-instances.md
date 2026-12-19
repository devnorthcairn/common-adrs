---
status: accepted
date: YYYY-MM-DD
---

# Run several instances of critical services in one location

## Context and Problem Statement

How should critical services stay up if a server or zone fails?

High availability decides which failures users notice. Spreading across zones protects against more failures but costs more and can complicate stateful services.

## Considered Options

* Spread across availability zones
* Several instances in one location
* One instance, restored when it fails

## Decision Outcome

Chosen option: "Several instances in one location", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because a single server failure is survived cheaply
* Bad, because a zone or site failure still takes the service down

## Pros and Cons of the Options

### Spread across availability zones

* Good, because a zone failure doesn't take the service down
* Bad, because it costs more and adds latency between zones

### Several instances in one location

* Good, because a single server failure is survived cheaply
* Bad, because a zone or site failure still takes the service down

### One instance, restored when it fails

* Good, because it is the simplest and cheapest set-up
* Bad, because every failure is an outage until the restore completes

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/high-availability).
