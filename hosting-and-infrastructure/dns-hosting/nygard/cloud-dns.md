# Host public DNS with our cloud provider

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we host our public DNS zones?

Public DNS is a single point of failure for every service a customer reaches. Hosting it deliberately keeps changes controlled, auditable and resilient.

**Options considered:**

- Our cloud provider's DNS (chosen)
- Cloudflare
- Our domain registrar

## Decision

We will host public DNS with our cloud provider.

_Add the reasons this answer fits your organization._

## Consequences

- Records can be managed as code with the rest of our infrastructure.
- DNS shares a provider with our hosting, so one outage can affect both.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dns-hosting).
