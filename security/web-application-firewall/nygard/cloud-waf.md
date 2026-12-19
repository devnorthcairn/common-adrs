# Protect public applications with our cloud provider's WAF

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect public web applications from attacks?

Public applications face automated attacks and traffic floods. A web application firewall and DDoS protection add a shared layer of defense in front of every service.

**Options considered:**

- A WAF at our CDN or edge provider
- Our cloud provider's WAF (chosen)
- Secure coding and rate limits in the application

## Decision

We will protect public applications with our cloud provider's WAF.

_Add the reasons this answer fits your organization._

## Consequences

- It integrates with our load balancers and monitoring.
- Protection only covers traffic that goes through that provider.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-application-firewall).
