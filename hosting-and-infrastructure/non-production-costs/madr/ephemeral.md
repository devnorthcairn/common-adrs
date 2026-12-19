---
status: accepted
date: YYYY-MM-DD
---

# Create short-lived environments per change and delete them after

## Context and Problem Statement

How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

## Considered Options

* Shut them down out of hours
* Create them per change and delete them
* Run them at smaller sizes
* Share them across teams

## Decision Outcome

Chosen option: "Create them per change and delete them", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because environments exist only while needed, and each change is tested in isolation
* Bad, because it needs fully automated infrastructure and test data

## Pros and Cons of the Options

### Shut them down out of hours

* Good, because costs fall sharply for little effort
* Bad, because anyone working late or in other time zones needs a way to start them

### Create them per change and delete them

* Good, because environments exist only while needed, and each change is tested in isolation
* Bad, because it needs fully automated infrastructure and test data

### Run them at smaller sizes

* Good, because costs drop while environments stay available
* Bad, because performance and scaling problems may not show until production

### Share them across teams

* Good, because fewer environments are paid for
* Bad, because teams wait for each other and changes collide

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs).
