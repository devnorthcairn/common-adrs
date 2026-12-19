---
status: accepted
date: YYYY-MM-DD
---

# Check availability with a dedicated uptime monitoring service

## Context and Problem Statement

How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

## Considered Options

* Availability tests in our monitoring tool
* A dedicated uptime monitoring service
* Scripted user journeys
* We rely on users and internal monitoring

## Decision Outcome

Chosen option: "A dedicated uptime monitoring service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because checks run independently of our main provider and can feed a status page
* Bad, because it is another tool and alert source to manage

## Pros and Cons of the Options

### Availability tests in our monitoring tool

* Good, because checks and alerts live alongside other telemetry
* Bad, because checks usually run from the provider's regions only

### A dedicated uptime monitoring service

* Good, because checks run independently of our main provider and can feed a status page
* Bad, because it is another tool and alert source to manage

### Scripted user journeys

* Good, because key journeys such as sign-in and checkout are tested continuously
* Bad, because scripts need maintaining as the interface changes

### We rely on users and internal monitoring

* Good, because there's nothing extra to set up
* Bad, because some outages are found by customers first

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring).
