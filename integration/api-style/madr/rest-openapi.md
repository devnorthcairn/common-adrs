---
status: accepted
date: YYYY-MM-DD
---

# Build APIs as REST described with OpenAPI

## Context and Problem Statement

Which style should we use for APIs between systems?

A shared API style makes services easier to consume, document, secure and test. Mixing styles without a reason increases the tooling and skills each team needs.

## Considered Options

* REST described with OpenAPI
* GraphQL
* gRPC
* Events and messages

## Decision Outcome

Chosen option: "REST described with OpenAPI", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because APIs are widely understood, cacheable and easy to call from any client
* Bad, because clients may need several calls or receive more data than they need

## Pros and Cons of the Options

### REST described with OpenAPI

* Good, because APIs are widely understood, cacheable and easy to call from any client
* Bad, because clients may need several calls or receive more data than they need

### GraphQL

* Good, because clients fetch exactly the data they need in one request
* Bad, because caching, rate limiting and query cost control need extra work

### gRPC

* Good, because we get fast, strongly typed calls between services
* Bad, because browsers and third parties can't call it directly without a gateway

### Events and messages

* Good, because systems stay loosely coupled and can work while others are down
* Bad, because flows are harder to trace, and data is only eventually consistent

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-style).
