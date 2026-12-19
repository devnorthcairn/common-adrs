---
status: accepted
date: YYYY-MM-DD
---

# Move and transform data with our cloud provider's integration service

## Context and Problem Statement

How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

## Considered Options

* dbt with a separate loader
* Our cloud provider's data integration service
* Apache Airflow
* Our analytics platform's built-in pipelines
* Managed connector service

## Decision Outcome

Chosen option: "Our cloud provider's data integration service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because pipelines are managed and integrate with our cloud's data stores
* Bad, because visual pipelines can be hard to review and test like code

## Pros and Cons of the Options

### dbt with a separate loader

* Good, because transformations are version-controlled, tested SQL
* Bad, because we still need a separate tool to extract and load data

### Our cloud provider's data integration service

* Good, because pipelines are managed and integrate with our cloud's data stores
* Bad, because visual pipelines can be hard to review and test like code

### Apache Airflow

* Good, because we get flexible, code-defined orchestration across any tool
* Bad, because running Airflow takes engineering effort, even when managed

### Our analytics platform's built-in pipelines

* Good, because pipelines live next to the data with one set of permissions
* Bad, because they tie pipelines to that platform

### Managed connector service

* Good, because common sources sync with almost no engineering
* Bad, because usage-based pricing grows with data volume

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
