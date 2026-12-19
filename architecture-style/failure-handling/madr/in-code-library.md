---
status: accepted
date: YYYY-MM-DD
---

# Handle call failures with timeouts, retries and circuit breakers in code

## Context and Problem Statement

How should services handle failures in the services they call?

When one service fails, the services that call it can fail too. A shared approach to timeouts, retries and isolation stops one fault becoming an outage across the system.

## Considered Options

* Timeouts, retries and circuit breakers in code
* Policies in a service mesh or gateway
* Make calls asynchronous through queues

## Decision Outcome

Chosen option: "Timeouts, retries and circuit breakers in code", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because each service controls how it handles failure
* Bad, because teams must apply the same patterns consistently in every service

## Pros and Cons of the Options

### Timeouts, retries and circuit breakers in code

* Good, because each service controls how it handles failure
* Bad, because teams must apply the same patterns consistently in every service

### Policies in a service mesh or gateway

* Good, because behavior is consistent and changed in one place
* Bad, because it adds infrastructure to run, and code can't easily tailor the response

### Make calls asynchronous through queues

* Good, because a slow or failed service doesn't block its callers
* Bad, because callers can't get an immediate answer, and flows are harder to trace

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/failure-handling).
