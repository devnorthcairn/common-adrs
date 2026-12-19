---
status: accepted
date: YYYY-MM-DD
---

# Split production ownership between a platform team and product teams

## Context and Problem Statement

Who should own each service in production?

Ownership in production decides who is responsible for reliability, who is called when things break and who prioritizes operational fixes. Unclear ownership is a common cause of slow incident response.

## Considered Options

* The team that builds it runs it
* A separate operations team
* Platform team for shared services, teams for the rest

## Decision Outcome

Chosen option: "Platform team for shared services, teams for the rest", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because shared infrastructure is run by specialists while teams own their services
* Bad, because the boundary between the platform and product teams needs to be clear

## Pros and Cons of the Options

### The team that builds it runs it

* Good, because teams feel the impact of their design choices and fix problems at the source
* Bad, because teams need operations skills and carry on-call duty

### A separate operations team

* Good, because development teams can focus on building
* Bad, because handovers between teams slow fixes and blur responsibility

### Platform team for shared services, teams for the rest

* Good, because shared infrastructure is run by specialists while teams own their services
* Bad, because the boundary between the platform and product teams needs to be clear

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/service-ownership).
