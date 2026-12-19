# Host public DNS with Cloudflare

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we host our public DNS zones?

Public DNS is a single point of failure for every service a customer reaches. Hosting it deliberately keeps changes controlled, auditable and resilient.

**Options considered:**

- Our cloud provider's DNS
- Cloudflare (chosen)
- Our domain registrar

## Decision

We will host public DNS with Cloudflare.

_Add the reasons this answer fits your organization._

## Consequences

- We get fast, resilient DNS alongside CDN and security features.
- DNS sits outside our main cloud account and its access controls.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dns-hosting).
