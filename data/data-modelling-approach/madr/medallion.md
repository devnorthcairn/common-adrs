---
status: accepted
date: YYYY-MM-DD
---

# Organize analytics data in medallion layers

## Context and Problem Statement

How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

## Considered Options

* Dimensional (star schemas)
* Medallion layers (bronze, silver, gold)
* Data Vault
* Wide denormalized tables

## Decision Outcome

Chosen option: "Medallion layers (bronze, silver, gold)", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because raw, cleaned and business-ready data are clearly separated
* Bad, because layers can multiply storage and pipeline effort

## Pros and Cons of the Options

### Dimensional (star schemas)

* Good, because reports are fast and easy for analysts to understand
* Bad, because changing source systems need careful mapping into dimensions

### Medallion layers (bronze, silver, gold)

* Good, because raw, cleaned and business-ready data are clearly separated
* Bad, because layers can multiply storage and pipeline effort

### Data Vault

* Good, because history is kept in full, and new sources are added easily
* Bad, because models are complex and still need marts on top for reporting

### Wide denormalized tables

* Good, because queries are simple, and modern warehouses handle them well
* Bad, because the same logic tends to be repeated across tables

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach).
