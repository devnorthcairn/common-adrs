---
status: accepted
date: YYYY-MM-DD
---

# Have a central FinOps function manage cloud spending

## Context and Problem Statement

How should we keep cloud spending under control?

Cloud costs grow quietly as teams create resources. Who sees spending, and who is accountable for it, decides how quickly waste is found and how much cost shapes design.

## Considered Options

* Budgets and alerts for each team
* Charge costs back to teams
* A central FinOps function
* Periodic reviews, no formal controls

## Decision Outcome

Chosen option: "A central FinOps function", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because specialists find savings and negotiate discounts across the organization
* Bad, because teams may feel less responsible for the costs they create

## Pros and Cons of the Options

### Budgets and alerts for each team

* Good, because teams see overspending early and own their costs
* Bad, because budgets need tagging and regular review to stay meaningful

### Charge costs back to teams

* Good, because teams weigh cost when designing and running services
* Bad, because shared costs need allocation rules that people accept as fair

### A central FinOps function

* Good, because specialists find savings and negotiate discounts across the organization
* Bad, because teams may feel less responsible for the costs they create

### Periodic reviews, no formal controls

* Good, because there is little process overhead
* Bad, because waste and surprise bills are found late

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-cost-controls).
