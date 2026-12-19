---
status: accepted
date: YYYY-MM-DD
---

# Connect business applications with our cloud provider's integration service

## Context and Problem Statement

What should we use to connect business applications and SaaS products?

Most organizations need their SaaS and business applications to share data. A shared integration approach avoids fragile point-to-point links that nobody owns.

## Considered Options

* Our cloud provider's integration service
* An enterprise integration platform
* Custom integration code
* Low-code automation tools

## Decision Outcome

Chosen option: "Our cloud provider's integration service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get many connectors with hosting, security and monitoring included
* Bad, because complex logic in visual designers is hard to test and review

## Pros and Cons of the Options

### Our cloud provider's integration service

* Good, because we get many connectors with hosting, security and monitoring included
* Bad, because complex logic in visual designers is hard to test and review

### An enterprise integration platform

* Good, because we get a large connector library and central management
* Bad, because licenses are expensive and skills are specialized

### Custom integration code

* Good, because we have full control and normal engineering practices
* Bad, because every connector is built and maintained by us

### Low-code automation tools

* Good, because business teams can build integrations themselves
* Bad, because without governance, integrations multiply and become hard to support

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/integration-platform).
