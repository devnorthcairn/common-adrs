# Use Cloudflare for content delivery and edge security

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which service should deliver web content at the edge?

A content delivery network speeds up pages for distant users and shields origin servers from traffic spikes and attacks. It often also handles TLS and DNS, so the choice reaches beyond caching.

**Options considered:**

- Cloudflare (chosen)
- Our cloud provider's CDN
- Akamai
- Fastly
- Serve directly from our hosting

## Decision

We will use Cloudflare for content delivery and edge security.

_Add the reasons this answer fits your organization._

## Consequences

- We get a global network with DNS, caching and DDoS protection together.
- Traffic and configuration sit with a provider outside our cloud.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cdn-and-edge).
