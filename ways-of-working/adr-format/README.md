# Which format should we use for architecture decision records?

A shared format makes decision records quicker to write and easier to read and search. The right level of detail depends on how often records are read and audited.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Context, Decision, Consequences (Nygard) | Records are short and widely understood. | Options considered and the reasons against them may go unrecorded. | [Nygard](nygard/nygard.md) · [MADR](madr/nygard.md) |
| MADR | Options, pros and cons are recorded alongside the decision. | Records take longer to write. | [Nygard](nygard/madr.md) · [MADR](madr/madr.md) |
| Y-statements | Each decision fits in one structured sentence. | Complex decisions lose detail. | [Nygard](nygard/y-statements.md) · [MADR](madr/y-statements.md) |
| Our own template | The record fits how we work and what we need to know. | New joiners and tools don't recognize the format. | [Nygard](nygard/own-template.md) · [MADR](madr/own-template.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/adr-format), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
