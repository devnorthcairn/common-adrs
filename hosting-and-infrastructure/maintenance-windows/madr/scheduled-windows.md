---
status: accepted
date: YYYY-MM-DD
---

# Make disruptive changes in regular, announced maintenance windows

## Context and Problem Statement

How should we handle changes that would cause downtime?

Planned downtime affects users, support teams and anyone with service commitments. A shared approach sets expectations and shapes how deployments and database changes are designed.

## Considered Options

* Zero-downtime changes only
* Regular maintenance windows
* Agree downtime for each change

## Decision Outcome

Chosen option: "Regular maintenance windows", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because users know when to expect disruption
* Bad, because changes wait for the next window, and windows often fall out of hours

## Pros and Cons of the Options

### Zero-downtime changes only

* Good, because users are never interrupted by planned work
* Bad, because deployments and database changes need more careful design

### Regular maintenance windows

* Good, because users know when to expect disruption
* Bad, because changes wait for the next window, and windows often fall out of hours

### Agree downtime for each change

* Good, because downtime is only taken when it is needed
* Bad, because each change needs scheduling and communication

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/maintenance-windows).
