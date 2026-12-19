# Use Elasticsearch or OpenSearch for application search

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

**Options considered:**

- Elasticsearch or OpenSearch (chosen)
- Our cloud provider's search service
- Full-text search in our database
- A hosted search service
- Vector or hybrid search

## Decision

We will use Elasticsearch or OpenSearch for application search.

_Add the reasons this answer fits your organization._

## Consequences

- We get powerful full-text search, facets and relevance tuning.
- Clusters need sizing, upgrades and index management.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
