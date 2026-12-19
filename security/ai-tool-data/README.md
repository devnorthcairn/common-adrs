# What data can staff put into AI tools?

AI tools can store or learn from what people paste into them. A clear rule protects confidential and personal data while letting staff use AI where it is safe.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Public information only | There is little risk of leaking confidential data. | Most work tasks can't benefit from AI tools. | [Nygard](nygard/public-only.md) · [MADR](madr/public-only.md) |
| Internal data in approved enterprise tools | Staff can use AI for everyday work under contractual protections. | Approved tools must be kept current, or people turn to unapproved ones. | [Nygard](nygard/internal-approved-tools.md) · [MADR](madr/internal-approved-tools.md) |
| Depends on the data's classification | Rules match the sensitivity of the data. | Staff must know each document's classification, which needs training. | [Nygard](nygard/by-classification.md) · [MADR](madr/by-classification.md) |
| No work data in AI tools | The risk of leaks through AI tools is removed. | Staff may use AI tools anyway, out of sight. | [Nygard](nygard/not-allowed.md) · [MADR](madr/not-allowed.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-tool-data), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
