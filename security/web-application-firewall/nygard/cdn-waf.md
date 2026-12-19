# Protect public applications with a WAF at the edge

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect public web applications from attacks?

Public applications face automated attacks and traffic floods. A web application firewall and DDoS protection add a shared layer of defense in front of every service.

**Options considered:**

- A WAF at our CDN or edge provider (chosen)
- Our cloud provider's WAF
- Secure coding and rate limits in the application

## Decision

We will protect public applications with a WAF at the edge.

_Add the reasons this answer fits your organization._

## Consequences

- Attacks are blocked before they reach our infrastructure.
- Rules need tuning to avoid blocking real users.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-application-firewall).
