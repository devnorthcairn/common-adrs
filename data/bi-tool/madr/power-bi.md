---
status: accepted
date: YYYY-MM-DD
---

# Use Power BI for dashboards and reports

## Context and Problem Statement

Which tool should we use for dashboards and reports?

A single BI tool gives people one place to find trusted figures and keeps metric definitions consistent. It also affects licensing and how widely reports can be shared.

## Considered Options

* Power BI
* Tableau
* Looker
* Qlik
* Open-source BI tool

## Decision Outcome

Chosen option: "Power BI", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because it integrates with Microsoft 365 and is affordable at scale
* Bad, because advanced modelling needs specialist skills, and sharing depends on licenses

## Pros and Cons of the Options

### Power BI

* Good, because it integrates with Microsoft 365 and is affordable at scale
* Bad, because advanced modelling needs specialist skills, and sharing depends on licenses

### Tableau

* Good, because we get strong visual analysis and a large community
* Bad, because licenses cost more per user

### Looker

* Good, because a central semantic model keeps metrics consistent
* Bad, because it needs modelling effort before people can explore data

### Qlik

* Good, because its associative engine makes it easy to explore connections in data
* Bad, because skills are less common than for the larger tools

### Open-source BI tool

* Good, because we avoid per-user license fees
* Bad, because we run and secure it ourselves, with fewer enterprise features

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/bi-tool).
