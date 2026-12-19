---
status: accepted
date: YYYY-MM-DD
---

# Apply rate limits at the API gateway or edge

## Context and Problem Statement

How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

## Considered Options

* Rate limits at the gateway or edge
* Rate limits in each service
* Queue work and shed excess load
* Scale to absorb it

## Decision Outcome

Chosen option: "Rate limits at the gateway or edge", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because limits are applied before traffic reaches services and are managed centrally
* Bad, because limits can't easily reflect the cost of each operation

## Pros and Cons of the Options

### Rate limits at the gateway or edge

* Good, because limits are applied before traffic reaches services and are managed centrally
* Bad, because limits can't easily reflect the cost of each operation

### Rate limits in each service

* Good, because limits can reflect what each operation costs
* Bad, because every team builds and maintains its own limits

### Queue work and shed excess load

* Good, because services stay up under heavy load, with some requests turned away
* Bad, because clients must handle rejected or delayed requests

### Scale to absorb it

* Good, because legitimate users are not turned away
* Bad, because abuse and spikes can drive up costs or overwhelm what can't scale

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting).
