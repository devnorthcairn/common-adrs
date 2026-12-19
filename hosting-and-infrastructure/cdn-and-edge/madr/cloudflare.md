---
status: accepted
date: YYYY-MM-DD
---

# Use Cloudflare for content delivery and edge security

## Context and Problem Statement

Which service should deliver web content at the edge?

A content delivery network speeds up pages for distant users and shields origin servers from traffic spikes and attacks. It often also handles TLS and DNS, so the choice reaches beyond caching.

## Considered Options

* Cloudflare
* Our cloud provider's CDN
* Akamai
* Fastly
* Serve directly from our hosting

## Decision Outcome

Chosen option: "Cloudflare", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get a global network with DNS, caching and DDoS protection together
* Bad, because traffic and configuration sit with a provider outside our cloud

## Pros and Cons of the Options

### Cloudflare

* Good, because we get a global network with DNS, caching and DDoS protection together
* Bad, because traffic and configuration sit with a provider outside our cloud

### Our cloud provider's CDN

* Good, because it integrates with our hosting, identity and billing
* Bad, because features vary by provider and may lag specialist networks

### Akamai

* Good, because we get a very large, mature delivery network with enterprise support
* Bad, because it costs more and takes more effort to configure than simpler services

### Fastly

* Good, because we get fast cache purging and programmable edge logic
* Bad, because advanced configuration needs specialist skills

### Serve directly from our hosting

* Good, because there is one less service to manage
* Bad, because users far from our region see slower pages, and we absorb all traffic

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cdn-and-edge).
