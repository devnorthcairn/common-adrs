# How should we classify data by sensitivity?

Knowing how sensitive data is lets teams apply the right controls without over-protecting everything. A shared classification gives storage, sharing and retention rules something to refer to.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Three levels | It is simple enough for everyone to apply consistently. | Some distinctions are lost within each level. | [Nygard](nygard/three-levels.md) · [MADR](madr/three-levels.md) |
| Four or more levels | Controls can match sensitivity closely. | People find it harder to choose the right level. | [Nygard](nygard/four-plus-levels.md) · [MADR](madr/four-plus-levels.md) |
| A government classification scheme | It matches what public sector customers expect. | It may not map neatly onto commercial data. | [Nygard](nygard/government-scheme.md) · [MADR](madr/government-scheme.md) |
| Personal data or not | It covers the main legal obligations simply. | Commercially sensitive data gets no extra protection. | [Nygard](nygard/personal-or-not.md) · [MADR](madr/personal-or-not.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/data-classification), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
