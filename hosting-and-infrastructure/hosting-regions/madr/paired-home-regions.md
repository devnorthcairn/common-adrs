---
status: accepted
date: YYYY-MM-DD
---

# Run workloads across two regions within our home country or bloc

## Context and Problem Statement

Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

## Considered Options

* One region in our home country
* Two regions in our home country or bloc
* Regions near our users
* Global, wherever services are available

## Decision Outcome

Chosen option: "Two regions in our home country or bloc", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we can recover from a regional outage while keeping data residency
* Bad, because running and replicating across two regions costs more

## Pros and Cons of the Options

### One region in our home country

* Good, because data residency is simple to explain and evidence
* Bad, because a regional outage takes services down unless we plan recovery elsewhere

### Two regions in our home country or bloc

* Good, because we can recover from a regional outage while keeping data residency
* Bad, because running and replicating across two regions costs more

### Regions near our users

* Good, because users get lower latency wherever they are
* Bad, because data residency and compliance vary by region and need tracking

### Global, wherever services are available

* Good, because we get the widest choice of services and capacity
* Bad, because we must check data protection rules for every region used

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions).
