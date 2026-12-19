---
status: accepted
date: YYYY-MM-DD
---

# Set reliability targets as service level objectives with error budgets

## Context and Problem Statement

How should we set reliability targets for services?

Reliability targets turn "the service should be up" into something measurable. They help teams decide when to slow down and fix reliability rather than ship more features.

## Considered Options

* Service level objectives with error budgets
* Contractual SLAs only
* A single uptime target
* No formal targets

## Decision Outcome

Chosen option: "Service level objectives with error budgets", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because teams balance new features against reliability using agreed numbers
* Bad, because choosing good indicators and targets takes effort

## Pros and Cons of the Options

### Service level objectives with error budgets

* Good, because teams balance new features against reliability using agreed numbers
* Bad, because choosing good indicators and targets takes effort

### Contractual SLAs only

* Good, because targets match what customers are promised
* Bad, because problems are noticed late, when the SLA is already at risk

### A single uptime target

* Good, because it is simple to measure and report
* Bad, because slow or partly broken services can still count as up

### No formal targets

* Good, because there's no measurement overhead
* Bad, because teams have no shared basis for reliability trade-offs

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-level-objectives).
