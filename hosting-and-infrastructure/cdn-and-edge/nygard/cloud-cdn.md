# Use our cloud provider's CDN for content delivery

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which service should deliver web content at the edge?

A content delivery network speeds up pages for distant users and shields origin servers from traffic spikes and attacks. It often also handles TLS and DNS, so the choice reaches beyond caching.

**Options considered:**

- Cloudflare
- Our cloud provider's CDN (chosen)
- Akamai
- Fastly
- Serve directly from our hosting

## Decision

We will use our cloud provider's CDN for content delivery.

_Add the reasons this answer fits your organization._

## Consequences

- It integrates with our hosting, identity and billing.
- Features vary by provider and may lag specialist networks.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cdn-and-edge).
