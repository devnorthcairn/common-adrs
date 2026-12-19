# What should we use to connect business applications and SaaS products?

Most organizations need their SaaS and business applications to share data. A shared integration approach avoids fragile point-to-point links that nobody owns.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our cloud provider's integration service | We get many connectors with hosting, security and monitoring included. | Complex logic in visual designers is hard to test and review. | [Nygard](nygard/cloud-workflows.md) · [MADR](madr/cloud-workflows.md) |
| An enterprise integration platform | We get a large connector library and central management. | Licenses are expensive and skills are specialized. | [Nygard](nygard/ipaas.md) · [MADR](madr/ipaas.md) |
| Custom integration code | We have full control and normal engineering practices. | Every connector is built and maintained by us. | [Nygard](nygard/custom-code.md) · [MADR](madr/custom-code.md) |
| Low-code automation tools | Business teams can build integrations themselves. | Without governance, integrations multiply and become hard to support. | [Nygard](nygard/low-code-automation.md) · [MADR](madr/low-code-automation.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/integration-platform), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
