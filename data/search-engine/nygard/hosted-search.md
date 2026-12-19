# Use a hosted search service for application search

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

**Options considered:**

- Elasticsearch or OpenSearch
- Our cloud provider's search service
- Full-text search in our database
- A hosted search service (chosen)
- Vector or hybrid search

## Decision

We will use a hosted search service for application search.

_Add the reasons this answer fits your organization._

## Consequences

- We get fast, typo-tolerant search with little effort.
- Costs grow with records and queries, and data is copied to the vendor.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
