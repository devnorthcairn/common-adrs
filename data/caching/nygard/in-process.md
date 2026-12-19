# Cache data in application memory

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

**Options considered:**

- Redis or a Redis-compatible service
- Memcached
- In-process memory cache (chosen)
- HTTP caching at the edge

## Decision

We will cache data in application memory.

_Add the reasons this answer fits your organization._

## Consequences

- There's nothing extra to run, and reads are as fast as possible.
- Each instance holds its own copy, so data can be stale between instances.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/caching).
