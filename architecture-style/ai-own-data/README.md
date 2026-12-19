# How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Retrieve relevant content at query time | Answers can use current data and cite their sources. | Answer quality depends on building and maintaining a good search index. | [Nygard](nygard/retrieval.md) · [MADR](madr/retrieval.md) |
| Fine-tune a model on our data | The model learns our style and terms. | Training takes effort and the model goes stale as data changes. | [Nygard](nygard/fine-tuning.md) · [MADR](madr/fine-tuning.md) |
| Put the relevant data in the prompt | It is simple and needs no extra infrastructure. | It only works when the relevant data is small and known in advance. | [Nygard](nygard/in-the-prompt.md) · [MADR](madr/in-the-prompt.md) |
| A provider's managed knowledge service | It is quick to set up with little to build. | We have less control over quality, and depend on the provider. | [Nygard](nygard/managed-service.md) · [MADR](madr/managed-service.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
