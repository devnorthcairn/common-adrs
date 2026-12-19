# What should we use to build internal business apps?

Internal tools often start as spreadsheets and grow into critical systems. A shared platform gives them a supported home with proper security and ownership.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Power Apps | Apps are quick to build and integrate with Microsoft 365 and Dataverse. | Licensing and governance need managing as apps spread. | [Nygard](nygard/power-apps.md) · [MADR](madr/power-apps.md) |
| An internal tool builder | Developers assemble admin screens over our data quickly. | Apps are tied to the vendor's platform and pricing. | [Nygard](nygard/retool-style.md) · [MADR](madr/retool-style.md) |
| Custom code | We have full control with normal engineering practices. | Every screen takes developer time. | [Nygard](nygard/custom-code.md) · [MADR](madr/custom-code.md) |
| Spreadsheets and forms | Anyone can set them up immediately. | Data quality, access control and auditing are weak. | [Nygard](nygard/spreadsheets-and-forms.md) · [MADR](madr/spreadsheets-and-forms.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/low-code-platform), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
