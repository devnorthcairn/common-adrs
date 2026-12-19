---
status: accepted
date: YYYY-MM-DD
---

# Host public DNS with our cloud provider

## Context and Problem Statement

Where should we host our public DNS zones?

Public DNS is a single point of failure for every service a customer reaches. Hosting it deliberately keeps changes controlled, auditable and resilient.

## Considered Options

* Our cloud provider's DNS
* Cloudflare
* Our domain registrar

## Decision Outcome

Chosen option: "Our cloud provider's DNS", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because records can be managed as code with the rest of our infrastructure
* Bad, because DNS shares a provider with our hosting, so one outage can affect both

## Pros and Cons of the Options

### Our cloud provider's DNS

* Good, because records can be managed as code with the rest of our infrastructure
* Bad, because DNS shares a provider with our hosting, so one outage can affect both

### Cloudflare

* Good, because we get fast, resilient DNS alongside CDN and security features
* Bad, because DNS sits outside our main cloud account and its access controls

### Our domain registrar

* Good, because it is simple and usually included with the domain
* Bad, because automation, auditing and resilience are often limited

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dns-hosting).
