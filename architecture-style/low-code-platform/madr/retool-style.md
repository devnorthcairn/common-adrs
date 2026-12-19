---
status: accepted
date: YYYY-MM-DD
---

# Build internal business apps with an internal tool builder

## Context and Problem Statement

What should we use to build internal business apps?

Internal tools often start as spreadsheets and grow into critical systems. A shared platform gives them a supported home with proper security and ownership.

## Considered Options

* Power Apps
* An internal tool builder
* Custom code
* Spreadsheets and forms

## Decision Outcome

Chosen option: "An internal tool builder", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because developers assemble admin screens over our data quickly
* Bad, because apps are tied to the vendor's platform and pricing

## Pros and Cons of the Options

### Power Apps

* Good, because apps are quick to build and integrate with Microsoft 365 and Dataverse
* Bad, because licensing and governance need managing as apps spread

### An internal tool builder

* Good, because developers assemble admin screens over our data quickly
* Bad, because apps are tied to the vendor's platform and pricing

### Custom code

* Good, because we have full control with normal engineering practices
* Bad, because every screen takes developer time

### Spreadsheets and forms

* Good, because anyone can set them up immediately
* Bad, because data quality, access control and auditing are weak

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/low-code-platform).
