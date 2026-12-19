---
status: accepted
date: YYYY-MM-DD
---

# Use spot capacity for work that can be interrupted

## Context and Problem Statement

How should we buy cloud capacity?

Cloud providers discount capacity that is committed in advance or can be interrupted. Matching how capacity is bought to how workloads behave can cut costs substantially.

## Considered Options

* Pay as you go
* Commit for steady workloads
* Spot capacity for interruptible work

## Decision Outcome

Chosen option: "Spot capacity for interruptible work", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because batch and fault-tolerant work runs at a deep discount
* Bad, because instances can be taken away at short notice, so work must cope with that

## Pros and Cons of the Options

### Pay as you go

* Good, because there is no commitment, so we can change direction freely
* Bad, because it is the most expensive rate for steady workloads

### Commit for steady workloads

* Good, because steady workloads cost significantly less
* Bad, because we pay for the commitment even if usage falls or plans change

### Spot capacity for interruptible work

* Good, because batch and fault-tolerant work runs at a deep discount
* Bad, because instances can be taken away at short notice, so work must cope with that

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-capacity-purchasing).
