# How should we measure how people use our products?

Usage data shows which features help users and where they struggle, but collecting it raises privacy, consent and security questions. A shared approach keeps data comparable across products.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A product analytics tool | Funnels, retention and feature use are quick to explore. | Usage data leaves our systems, which needs consent and privacy review. | [Nygard](nygard/product-analytics-tool.md) · [MADR](madr/product-analytics-tool.md) |
| A web analytics tool | It is cheap and quick to add for page-level traffic. | It says little about how features inside an app are used. | [Nygard](nygard/web-analytics.md) · [MADR](madr/web-analytics.md) |
| Our own events in our data platform | We own the data and can join it with other business data. | We build the dashboards and analysis ourselves. | [Nygard](nygard/own-events.md) · [MADR](madr/own-events.md) |
| No usage tracking | There is nothing to consent to or secure. | Product decisions rely on feedback and opinion instead of data. | [Nygard](nygard/no-tracking.md) · [MADR](madr/no-tracking.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/product-analytics), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
