---
status: accepted
date: YYYY-MM-DD
---

# Prefer portable, open technologies over provider-specific services

## Context and Problem Statement

How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

## Considered Options

* Use their managed services freely
* Prefer portable, open technology
* Hide providers behind our own interfaces
* Run critical systems on more than one provider

## Decision Outcome

Chosen option: "Prefer portable, open technology", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because workloads can move between providers or on-premises more easily
* Bad, because we run and maintain more ourselves and miss some managed features

## Pros and Cons of the Options

### Use their managed services freely

* Good, because we build faster and run less ourselves
* Bad, because moving to another provider later would be costly

### Prefer portable, open technology

* Good, because workloads can move between providers or on-premises more easily
* Bad, because we run and maintain more ourselves and miss some managed features

### Hide providers behind our own interfaces

* Good, because swapping a provider service touches less code
* Bad, because the abstraction takes effort and can limit useful provider features

### Run critical systems on more than one provider

* Good, because no single provider failure or price change can stop us
* Bad, because skills, tooling and costs roughly double for those systems

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence).
