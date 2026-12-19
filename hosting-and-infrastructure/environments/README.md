# Which environments should changes pass through before production?

The environments a change passes through decide how it is tested, who can see it before release and how much infrastructure must be maintained. A shared pattern keeps pipelines and expectations consistent across teams.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Development, test and production | Changes are tested away from production before release. | We pay for and maintain three long-lived environments. | [Nygard](nygard/dev-test-prod.md) · [MADR](madr/dev-test-prod.md) |
| Development, staging and production | Staging mirrors production closely, so releases are rehearsed first. | Keeping staging close to production takes ongoing effort and cost. | [Nygard](nygard/dev-staging-prod.md) · [MADR](madr/dev-staging-prod.md) |
| Short-lived preview environments and production | Every change gets its own environment for review and testing. | We need fully automated provisioning and clean-up to control cost. | [Nygard](nygard/preview-prod.md) · [MADR](madr/preview-prod.md) |
| Production only, with feature flags | Changes reach users quickly and we test with real conditions. | We need strong automated tests, flags and fast rollback. | [Nygard](nygard/production-only.md) · [MADR](madr/production-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/environments), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
