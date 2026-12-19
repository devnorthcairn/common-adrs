---
status: accepted
date: YYYY-MM-DD
---

# Manage APIs with our cloud provider's API gateway

## Context and Problem Statement

What should sit in front of our APIs to secure and manage them?

An API gateway centralizes authentication, throttling and monitoring for APIs. Choosing one approach avoids every team solving the same cross-cutting problems differently.

## Considered Options

* Our cloud provider's API management
* Kong
* Apigee
* Ingress controller or reverse proxy
* Each API handles it directly

## Decision Outcome

Chosen option: "Our cloud provider's API management", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get managed policies, keys, throttling and a developer portal
* Bad, because some tiers are expensive, and configuration ties us to the provider

## Pros and Cons of the Options

### Our cloud provider's API management

* Good, because we get managed policies, keys, throttling and a developer portal
* Bad, because some tiers are expensive, and configuration ties us to the provider

### Kong

* Good, because it runs anywhere and has a large plugin ecosystem
* Bad, because we run it ourselves or pay for the managed service

### Apigee

* Good, because we get full API product management, analytics and monetization
* Bad, because it costs more and is more than small estates need

### Ingress controller or reverse proxy

* Good, because it is simple and cheap for routing and TLS
* Bad, because keys, quotas and a developer portal must be built or bought separately

### Each API handles it directly

* Good, because there's no extra component in the request path
* Bad, because each team re-implements the same controls, inconsistently

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-gateway).
