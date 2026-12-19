# When should people review AI-generated content before it is used?

AI-generated content can be wrong while sounding confident. Agreeing when a person checks it balances speed against the cost of mistakes reaching customers or decisions.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Always, before anyone relies on it | Mistakes are caught before they cause harm. | Review time limits how much AI can speed things up. | [Nygard](nygard/always.md) · [MADR](madr/always.md) |
| Depends on the risk of the use | Effort goes where errors would matter most. | Uses need classifying, and borderline cases are judgment calls. | [Nygard](nygard/by-risk.md) · [MADR](madr/by-risk.md) |
| Spot checks of samples | Quality is monitored without reviewing everything. | Individual mistakes can still reach people. | [Nygard](nygard/spot-checks.md) · [MADR](madr/spot-checks.md) |
| Labeled as AI-generated, not reviewed | Content is produced quickly, and readers know its source. | Errors reach readers, who may not check them. | [Nygard](nygard/labeled-not-reviewed.md) · [MADR](madr/labeled-not-reviewed.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-output-review), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
