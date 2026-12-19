---
status: accepted
date: YYYY-MM-DD
---

# Document APIs with hand-written guides in a developer portal

## Context and Problem Statement

How should we document our APIs?

API documentation decides how quickly other teams and customers can use an API, and whether it can be checked automatically. The approach also shapes whether APIs are designed before or after they are built.

## Considered Options

* Write the OpenAPI description first
* Generate OpenAPI from the code
* Hand-written guides in a developer portal
* Examples and code comments only

## Decision Outcome

Chosen option: "Hand-written guides in a developer portal", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because guides can explain concepts and journeys, not just endpoints
* Bad, because hand-written pages drift from the API unless someone owns them

## Pros and Cons of the Options

### Write the OpenAPI description first

* Good, because consumers can review and build against the API early
* Bad, because the description and the code need checks to stay in step

### Generate OpenAPI from the code

* Good, because documentation always matches what is deployed
* Bad, because design discussions happen after the API is built

### Hand-written guides in a developer portal

* Good, because guides can explain concepts and journeys, not just endpoints
* Bad, because hand-written pages drift from the API unless someone owns them

### Examples and code comments only

* Good, because there is little documentation overhead
* Bad, because consumers outside the team struggle to use the API

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-documentation).
