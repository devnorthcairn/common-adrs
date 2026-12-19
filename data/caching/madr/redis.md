---
status: accepted
date: YYYY-MM-DD
---

# Use Redis for application caching

## Context and Problem Statement

What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

## Considered Options

* Redis or a Redis-compatible service
* Memcached
* In-process memory cache
* HTTP caching at the edge

## Decision Outcome

Chosen option: "Redis or a Redis-compatible service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get a fast, widely supported cache with rich data types
* Bad, because licensing differs between Redis and its open-source forks, so check before choosing a service

## Pros and Cons of the Options

### Redis or a Redis-compatible service

* Good, because we get a fast, widely supported cache with rich data types
* Bad, because licensing differs between Redis and its open-source forks, so check before choosing a service

### Memcached

* Good, because it is simple and very fast for plain key-value caching
* Bad, because it has no persistence or advanced data types

### In-process memory cache

* Good, because there's nothing extra to run, and reads are as fast as possible
* Bad, because each instance holds its own copy, so data can be stale between instances

### HTTP caching at the edge

* Good, because responses are served close to users without reaching our services
* Bad, because it only suits content that can be cached publicly or per user safely

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/caching).
