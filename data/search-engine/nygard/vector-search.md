# Use vector or hybrid search for application search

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
- A hosted search service
- Vector or hybrid search (chosen)

## Decision

We will use vector or hybrid search for application search.

_Add the reasons this answer fits your organization._

## Consequences

- Search can match meaning, not just words.
- Embeddings add cost, and results are harder to explain and tune.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
