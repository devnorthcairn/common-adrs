# Use Memcached for application caching

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

**Options considered:**

- Redis or a Redis-compatible service
- Memcached (chosen)
- In-process memory cache
- HTTP caching at the edge

## Decision

We will use Memcached for application caching.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and very fast for plain key-value caching.
- It has no persistence or advanced data types.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/caching).
