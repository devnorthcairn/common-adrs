---
status: accepted
date: YYYY-MM-DD
---

# Prioritize technical debt in the backlog alongside features

## Context and Problem Statement

How should we make time for technical debt?

Technical debt slows delivery and raises risk if it is never addressed, but time spent on it is time not spent on features. A shared approach makes the trade-off explicit.

## Considered Options

* A fixed share of each sprint
* Dedicated debt sprints
* Fix it as part of feature work
* Prioritized in the backlog like any work

## Decision Outcome

Chosen option: "Prioritized in the backlog like any work", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because debt competes openly with features on value
* Bad, because its value is hard to express, so it tends to lose

## Pros and Cons of the Options

### A fixed share of each sprint

* Good, because debt is paid down steadily and predictably
* Bad, because the share can be squeezed under delivery pressure unless protected

### Dedicated debt sprints

* Good, because larger debt items get focused time
* Bad, because debt builds up between those sprints

### Fix it as part of feature work

* Good, because code improves where it is actively changed
* Bad, because debt in code nobody is changing is never addressed

### Prioritized in the backlog like any work

* Good, because debt competes openly with features on value
* Bad, because its value is hard to express, so it tends to lose

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/technical-debt).
