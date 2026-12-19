# Rely on secure coding and rate limits in the application

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we protect public web applications from attacks?

Public applications face automated attacks and traffic floods. A web application firewall and DDoS protection add a shared layer of defense in front of every service.

**Options considered:**

- A WAF at our CDN or edge provider
- Our cloud provider's WAF
- Secure coding and rate limits in the application (chosen)

## Decision

We will rely on secure coding and rate limits in the application.

_Add the reasons this answer fits your organization._

## Consequences

- There's no extra layer to configure or pay for.
- Large attacks reach our services directly.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-application-firewall).
