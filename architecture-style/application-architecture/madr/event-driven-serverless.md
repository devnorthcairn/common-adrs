---
status: accepted
date: YYYY-MM-DD
---

# Structure applications as event-driven serverless functions

## Context and Problem Statement

How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

## Considered Options

* Modular monolith
* Microservices
* Event-driven serverless
* Single application

## Decision Outcome

Chosen option: "Event-driven serverless", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because components scale on demand and cost little when idle
* Bad, because flows are spread across many functions, which makes them harder to follow and test

## Pros and Cons of the Options

### Modular monolith

* Good, because we deploy one unit with clear internal boundaries, keeping operations simple
* Bad, because parts can't be scaled or released independently

### Microservices

* Good, because teams can build, release and scale services independently
* Bad, because we take on distributed-system complexity in networking, data and monitoring

### Event-driven serverless

* Good, because components scale on demand and cost little when idle
* Bad, because flows are spread across many functions, which makes them harder to follow and test

### Single application

* Good, because development and deployment are simple while the system is small
* Bad, because without internal boundaries, change gets harder as the code grows

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/application-architecture).
