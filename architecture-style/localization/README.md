# How should we support multiple languages?

Supporting more languages opens up users and markets, but every piece of text then needs translating and every release needs checking. Preparing the code early is much cheaper than retrofitting.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| One language for now | There is no translation work or cost. | Adding languages later means finding and extracting text that is spread through the code. | [Nygard](nygard/one-language.md) · [MADR](madr/one-language.md) |
| Translation files managed in the code | It is simple and needs no extra tools. | Translators work in code files, and missing translations are easy to miss. | [Nygard](nygard/developer-managed.md) · [MADR](madr/developer-managed.md) |
| A translation management platform | Translators work in a proper tool, and missing text is tracked. | It adds a subscription and a sync step to releases. | [Nygard](nygard/translation-platform.md) · [MADR](madr/translation-platform.md) |
| Machine translation reviewed by people | New languages can be added quickly and cheaply. | Quality depends on reviewers, especially for specialist terms. | [Nygard](nygard/machine-plus-review.md) · [MADR](madr/machine-plus-review.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/localization), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
