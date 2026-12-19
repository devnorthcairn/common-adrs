# How should engineers use AI coding assistants?

AI coding assistants can speed up development but send code to external services and can suggest insecure or licensed code. A clear policy sets which tools are allowed and how their output is reviewed.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| An approved assistant for everyone | Everyone gets the same tool with agreed data protections. | One tool may not suit every language, editor or task. | [Nygard](nygard/approved-for-all.md) · [MADR](madr/approved-for-all.md) |
| Any assistant on an approved list | Engineers can choose what suits them within agreed protections. | Each tool needs reviewing, and licenses multiply. | [Nygard](nygard/approved-list.md) · [MADR](madr/approved-list.md) |
| Only for non-sensitive code | Sensitive code stays away from AI services. | Engineers must judge what counts as sensitive. | [Nygard](nygard/non-sensitive-only.md) · [MADR](madr/non-sensitive-only.md) |
| Not allowed | There is no risk of code leaving through AI tools. | Engineers miss productivity gains, and some may use them anyway. | [Nygard](nygard/not-allowed.md) · [MADR](madr/not-allowed.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-coding-assistants), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
