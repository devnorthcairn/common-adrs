# Use our database's full-text search

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

**Options considered:**

- Elasticsearch or OpenSearch
- Our cloud provider's search service
- Full-text search in our database (chosen)
- A hosted search service
- Vector or hybrid search

## Decision

We will use our database's full-text search.

_Add the reasons this answer fits your organization._

## Consequences

- There's no extra system, and results stay consistent with the data.
- Relevance tuning and scale are limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
