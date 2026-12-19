---
status: accepted
date: YYYY-MM-DD
---

# Use a hosted search service for application search

## Context and Problem Statement

What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

## Considered Options

* Elasticsearch or OpenSearch
* Our cloud provider's search service
* Full-text search in our database
* A hosted search service
* Vector or hybrid search

## Decision Outcome

Chosen option: "A hosted search service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get fast, typo-tolerant search with little effort
* Bad, because costs grow with records and queries, and data is copied to the vendor

## Pros and Cons of the Options

### Elasticsearch or OpenSearch

* Good, because we get powerful full-text search, facets and relevance tuning
* Bad, because clusters need sizing, upgrades and index management

### Our cloud provider's search service

* Good, because search is managed for us and integrates with our data sources
* Bad, because it ties search features and pricing to one provider

### Full-text search in our database

* Good, because there's no extra system, and results stay consistent with the data
* Bad, because relevance tuning and scale are limited

### A hosted search service

* Good, because we get fast, typo-tolerant search with little effort
* Bad, because costs grow with records and queries, and data is copied to the vendor

### Vector or hybrid search

* Good, because search can match meaning, not just words
* Bad, because embeddings add cost, and results are harder to explain and tune

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
