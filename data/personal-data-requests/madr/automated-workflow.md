---
status: accepted
date: YYYY-MM-DD
---

# Handle personal data requests through a tracked, automated workflow

## Context and Problem Statement

How should we handle requests to see or delete personal data?

Privacy laws such as GDPR give people the right to see and delete their personal data within set deadlines. Knowing where personal data lives is the hard part, whichever approach is chosen.

## Considered Options

* Self-service in the product
* A tracked, automated workflow
* A documented manual process

## Decision Outcome

Chosen option: "A tracked, automated workflow", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because requests are handled consistently and on time, with an audit trail
* Bad, because the workflow needs building and connecting to each data store

## Pros and Cons of the Options

### Self-service in the product

* Good, because requests are handled instantly without staff time
* Bad, because every system holding personal data must support export and deletion

### A tracked, automated workflow

* Good, because requests are handled consistently and on time, with an audit trail
* Bad, because the workflow needs building and connecting to each data store

### A documented manual process

* Good, because it needs no tooling and suits low volumes
* Bad, because it is slow, and data in some systems can be missed

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/personal-data-requests).
