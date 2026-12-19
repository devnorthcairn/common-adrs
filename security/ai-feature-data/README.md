# Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Only to models we host ourselves | Customer data never leaves our environment. | We run, scale and update the models, and may not get the most capable ones. | [Nygard](nygard/self-hosted.md) · [MADR](madr/self-hosted.md) |
| To provider models in our cloud tenancy and region | Data stays in our chosen region under our cloud agreement. | Model choice is limited to what our cloud offers there. | [Nygard](nygard/our-cloud-region.md) · [MADR](madr/our-cloud-region.md) |
| To provider APIs with no-training and retention terms | We can use the best models for each task. | We depend on each provider's terms, which customers may want to review. | [Nygard](nygard/provider-apis-with-terms.md) · [MADR](madr/provider-apis-with-terms.md) |
| Not to external models at all | Customer data stays fully under our control. | AI features can't work with customer content. | [Nygard](nygard/no-customer-data.md) · [MADR](madr/no-customer-data.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
