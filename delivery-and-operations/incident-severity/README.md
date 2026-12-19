# How should we classify the severity of incidents?

Severity levels decide how fast people respond, who is woken up and what gets reported. Agreeing them in advance avoids debate during an incident.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Four levels with defined response times | Everyone knows how urgently to respond and who to involve. | Levels need clear examples, or people argue about them mid-incident. | [Nygard](nygard/four-levels.md) · [MADR](madr/four-levels.md) |
| Three levels, such as high, medium and low | It is simple to apply under pressure. | Very different incidents can land in the same level. | [Nygard](nygard/three-levels.md) · [MADR](madr/three-levels.md) |
| Based on customer impact only | Severity reflects what customers experience. | Internal and security incidents need their own rules. | [Nygard](nygard/impact-based.md) · [MADR](madr/impact-based.md) |
| Judged case by case | There is no process to maintain. | Response depends on who notices, and reporting is inconsistent. | [Nygard](nygard/no-formal-levels.md) · [MADR](madr/no-formal-levels.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/incident-severity), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
