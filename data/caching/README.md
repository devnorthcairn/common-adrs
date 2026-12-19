# What should we use for application caching?

Caching reduces load on databases and makes responses faster. A shared approach avoids each team running its own cache and makes invalidation rules consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Redis or a Redis-compatible service | We get a fast, widely supported cache with rich data types. | Licensing differs between Redis and its open-source forks, so check before choosing a service. | [Nygard](nygard/redis.md) · [MADR](madr/redis.md) |
| Memcached | It is simple and very fast for plain key-value caching. | It has no persistence or advanced data types. | [Nygard](nygard/memcached.md) · [MADR](madr/memcached.md) |
| In-process memory cache | There's nothing extra to run, and reads are as fast as possible. | Each instance holds its own copy, so data can be stale between instances. | [Nygard](nygard/in-process.md) · [MADR](madr/in-process.md) |
| HTTP caching at the edge | Responses are served close to users without reaching our services. | It only suits content that can be cached publicly or per user safely. | [Nygard](nygard/cdn-http-cache.md) · [MADR](madr/cdn-http-cache.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/caching), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
