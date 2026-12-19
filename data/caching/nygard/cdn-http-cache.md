# Rely on HTTP caching at the edge

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

**Options considered:**

- Redis or a Redis-compatible service
- Memcached
- In-process memory cache
- HTTP caching at the edge (chosen)

## Decision

We will rely on HTTP caching at the edge.

_Add the reasons this answer fits your organization._

## Consequences

- Responses are served close to users without reaching our services.
- It only suits content that can be cached publicly or per user safely.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/caching).
