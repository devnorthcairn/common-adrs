# Which accessibility standard should our products meet?

An accessibility standard decides who can use our products and what designers, developers and testers check. Many public-sector and enterprise customers require a named standard.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| WCAG 2.2 level AA | Products work for more people and meet most current legal expectations. | Designs, components and testing need accessibility built in from the start. | [Nygard](nygard/wcag-22-aa.md) · [MADR](madr/wcag-22-aa.md) |
| WCAG 2.1 level AA | It matches what many regulations and procurement rules still name. | It misses improvements added in WCAG 2.2, such as larger touch targets. | [Nygard](nygard/wcag-21-aa.md) · [MADR](madr/wcag-21-aa.md) |
| WCAG 2.2 AA, plus AAA where practical | Products go further for people with greater needs. | Some AAA criteria are hard to meet and need judgment on what is practical. | [Nygard](nygard/wcag-aa-plus-aaa.md) · [MADR](madr/wcag-aa-plus-aaa.md) |
| Best effort, no formal standard | There is no formal testing or audit cost. | Barriers go unnoticed, and legal and procurement requirements may not be met. | [Nygard](nygard/best-effort.md) · [MADR](madr/best-effort.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/accessibility-standard), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
