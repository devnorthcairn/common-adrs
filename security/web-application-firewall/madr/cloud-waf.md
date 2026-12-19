---
status: accepted
date: YYYY-MM-DD
---

# Protect public applications with our cloud provider's WAF

## Context and Problem Statement

How should we protect public web applications from attacks?

Public applications face automated attacks and traffic floods. A web application firewall and DDoS protection add a shared layer of defense in front of every service.

## Considered Options

* A WAF at our CDN or edge provider
* Our cloud provider's WAF
* Secure coding and rate limits in the application

## Decision Outcome

Chosen option: "Our cloud provider's WAF", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because it integrates with our load balancers and monitoring
* Bad, because protection only covers traffic that goes through that provider

## Pros and Cons of the Options

### A WAF at our CDN or edge provider

* Good, because attacks are blocked before they reach our infrastructure
* Bad, because rules need tuning to avoid blocking real users

### Our cloud provider's WAF

* Good, because it integrates with our load balancers and monitoring
* Bad, because protection only covers traffic that goes through that provider

### Secure coding and rate limits in the application

* Good, because there's no extra layer to configure or pay for
* Bad, because large attacks reach our services directly

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-application-firewall).
