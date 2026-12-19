# Use our cloud provider's managed search service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

**Options considered:**

- Elasticsearch or OpenSearch
- Our cloud provider's search service (chosen)
- Full-text search in our database
- A hosted search service
- Vector or hybrid search

## Decision

We will use our cloud provider's managed search service.

_Add the reasons this answer fits your organization._

## Consequences

- Search is managed for us and integrates with our data sources.
- It ties search features and pricing to one provider.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/search-engine).
