---
status: accepted
date: YYYY-MM-DD
---

# Have each team run an on-call rota for its own services

## Context and Problem Statement

How should we organize on-call support?

On-call decides who responds when production breaks and how quickly. It affects reliability, cost and staff wellbeing, and often has contractual or employment implications.

## Considered Options

* Each team runs its own rota
* A central operations or SRE team
* Follow the sun across time zones
* Business hours only

## Decision Outcome

Chosen option: "Each team runs its own rota", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because the people who know the system respond, and fixes reach the code quickly
* Bad, because small teams find out-of-hours cover tiring and need fair rotas and pay

## Pros and Cons of the Options

### Each team runs its own rota

* Good, because the people who know the system respond, and fixes reach the code quickly
* Bad, because small teams find out-of-hours cover tiring and need fair rotas and pay

### A central operations or SRE team

* Good, because developers are spared out-of-hours work, and response is consistent
* Bad, because responders need good runbooks and escalation to the owning team

### Follow the sun across time zones

* Good, because nobody is woken at night
* Bad, because it needs teams in several time zones and careful handovers

### Business hours only

* Good, because there is no out-of-hours burden on staff
* Bad, because problems outside business hours wait until the next working day

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-call).
