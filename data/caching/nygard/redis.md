# Use Redis for application caching

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

**Options considered:**

- Redis or a Redis-compatible service (chosen)
- Memcached
- In-process memory cache
- HTTP caching at the edge

## Decision

We will use Redis for application caching.

_Add the reasons this answer fits your organization._

## Consequences

- We get a fast, widely supported cache with rich data types.
- Licensing differs between Redis and its open-source forks, so check before choosing a service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/caching).
