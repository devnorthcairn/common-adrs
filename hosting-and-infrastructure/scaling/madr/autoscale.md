---
status: accepted
date: YYYY-MM-DD
---

# Scale applications automatically based on load

## Context and Problem Statement

How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

## Considered Options

* Automatically on load
* On a schedule for known peaks
* Provision for peak all the time
* Manually when needed

## Decision Outcome

Chosen option: "Automatically on load", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because capacity follows demand and cost falls when it is quiet
* Bad, because apps must start quickly and run as several instances, and limits stop runaway costs

## Pros and Cons of the Options

### Automatically on load

* Good, because capacity follows demand and cost falls when it is quiet
* Bad, because apps must start quickly and run as several instances, and limits stop runaway costs

### On a schedule for known peaks

* Good, because predictable peaks are covered without surprises
* Bad, because unexpected spikes are not handled

### Provision for peak all the time

* Good, because performance is predictable and there is little to manage
* Bad, because we pay for unused capacity most of the time

### Manually when needed

* Good, because there is no automation to build or tune
* Bad, because someone has to notice and react, often after users are affected

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/scaling).
