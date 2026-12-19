# Serve web content directly without a CDN

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which service should deliver web content at the edge?

A content delivery network speeds up pages for distant users and shields origin servers from traffic spikes and attacks. It often also handles TLS and DNS, so the choice reaches beyond caching.

**Options considered:**

- Cloudflare
- Our cloud provider's CDN
- Akamai
- Fastly
- Serve directly from our hosting (chosen)

## Decision

We will serve web content directly without a CDN.

_Add the reasons this answer fits your organization._

## Consequences

- There is one less service to manage.
- Users far from our region see slower pages, and we absorb all traffic.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cdn-and-edge).
