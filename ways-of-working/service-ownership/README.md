# Who should own each service in production?

Ownership in production decides who is responsible for reliability, who is called when things break and who prioritizes operational fixes. Unclear ownership is a common cause of slow incident response.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| The team that builds it runs it | Teams feel the impact of their design choices and fix problems at the source. | Teams need operations skills and carry on-call duty. | [Nygard](nygard/build-and-run.md) · [MADR](madr/build-and-run.md) |
| A separate operations team | Development teams can focus on building. | Handovers between teams slow fixes and blur responsibility. | [Nygard](nygard/operations-team.md) · [MADR](madr/operations-team.md) |
| Platform team for shared services, teams for the rest | Shared infrastructure is run by specialists while teams own their services. | The boundary between the platform and product teams needs to be clear. | [Nygard](nygard/platform-plus-product.md) · [MADR](madr/platform-plus-product.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/service-ownership), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
