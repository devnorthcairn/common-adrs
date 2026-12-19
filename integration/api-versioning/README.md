# How should we version APIs that others depend on?

Consumers rely on APIs behaving the same over time. A versioning rule tells teams how to make changes safely and tells consumers what to expect.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Version in the URL | The version is obvious and easy to route. | Each breaking change creates a parallel set of endpoints to maintain. | [Nygard](nygard/url-version.md) · [MADR](madr/url-version.md) |
| Version in a header | URLs stay stable while versions change. | Versions are less visible and harder to test in a browser. | [Nygard](nygard/header-version.md) · [MADR](madr/header-version.md) |
| Evolve without breaking changes | Clients rarely need to migrate. | Old fields and behavior must be kept, sometimes for a long time. | [Nygard](nygard/evolve-without-breaking.md) · [MADR](madr/evolve-without-breaking.md) |
| Date-based versions | Clients pin to a date and upgrade when ready. | Many dated versions can be active at once. | [Nygard](nygard/date-based.md) · [MADR](madr/date-based.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-versioning), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
