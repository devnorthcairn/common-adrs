# Host public DNS with our domain registrar

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we host our public DNS zones?

Public DNS is a single point of failure for every service a customer reaches. Hosting it deliberately keeps changes controlled, auditable and resilient.

**Options considered:**

- Our cloud provider's DNS
- Cloudflare
- Our domain registrar (chosen)

## Decision

We will host public DNS with our domain registrar.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and usually included with the domain.
- Automation, auditing and resilience are often limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dns-hosting).
