# How should we document our APIs?

API documentation decides how quickly other teams and customers can use an API, and whether it can be checked automatically. The approach also shapes whether APIs are designed before or after they are built.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Write the OpenAPI description first | Consumers can review and build against the API early. | The description and the code need checks to stay in step. | [Nygard](nygard/design-first.md) · [MADR](madr/design-first.md) |
| Generate OpenAPI from the code | Documentation always matches what is deployed. | Design discussions happen after the API is built. | [Nygard](nygard/generated-from-code.md) · [MADR](madr/generated-from-code.md) |
| Hand-written guides in a developer portal | Guides can explain concepts and journeys, not just endpoints. | Hand-written pages drift from the API unless someone owns them. | [Nygard](nygard/developer-portal.md) · [MADR](madr/developer-portal.md) |
| Examples and code comments only | There is little documentation overhead. | Consumers outside the team struggle to use the API. | [Nygard](nygard/examples-only.md) · [MADR](madr/examples-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/api-documentation), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
