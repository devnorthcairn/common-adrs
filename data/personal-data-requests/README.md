# How should we handle requests to see or delete personal data?

Privacy laws such as GDPR give people the right to see and delete their personal data within set deadlines. Knowing where personal data lives is the hard part, whichever approach is chosen.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Self-service in the product | Requests are handled instantly without staff time. | Every system holding personal data must support export and deletion. | [Nygard](nygard/self-service.md) · [MADR](madr/self-service.md) |
| A tracked, automated workflow | Requests are handled consistently and on time, with an audit trail. | The workflow needs building and connecting to each data store. | [Nygard](nygard/automated-workflow.md) · [MADR](madr/automated-workflow.md) |
| A documented manual process | It needs no tooling and suits low volumes. | It is slow, and data in some systems can be missed. | [Nygard](nygard/manual-process.md) · [MADR](madr/manual-process.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/personal-data-requests), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
