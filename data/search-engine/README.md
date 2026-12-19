# What should power search in our applications?

Good search depends on indexing, relevance and keeping indexes up to date. Choosing one approach avoids several search stacks with different behavior and costs.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Elasticsearch or OpenSearch | We get powerful full-text search, facets and relevance tuning. | Clusters need sizing, upgrades and index management. | [Nygard](nygard/elasticsearch-opensearch.md) · [MADR](madr/elasticsearch-opensearch.md) |
| Our cloud provider's search service | Search is managed for us and integrates with our data sources. | It ties search features and pricing to one provider. | [Nygard](nygard/cloud-search-service.md) · [MADR](madr/cloud-search-service.md) |
| Full-text search in our database | There's no extra system, and results stay consistent with the data. | Relevance tuning and scale are limited. | [Nygard](nygard/database-full-text.md) · [MADR](madr/database-full-text.md) |
| A hosted search service | We get fast, typo-tolerant search with little effort. | Costs grow with records and queries, and data is copied to the vendor. | [Nygard](nygard/hosted-search.md) · [MADR](madr/hosted-search.md) |
| Vector or hybrid search | Search can match meaning, not just words. | Embeddings add cost, and results are harder to explain and tune. | [Nygard](nygard/vector-search.md) · [MADR](madr/vector-search.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/search-engine), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
