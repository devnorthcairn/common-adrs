# How should we keep non-production environments affordable?

Development and test environments often cost as much as production while sitting idle much of the time. How they are run decides both cost and how well they reflect production.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Shut them down out of hours | Costs fall sharply for little effort. | Anyone working late or in other time zones needs a way to start them. | [Nygard](nygard/shut-down-out-of-hours.md) · [MADR](madr/shut-down-out-of-hours.md) |
| Create them per change and delete them | Environments exist only while needed, and each change is tested in isolation. | It needs fully automated infrastructure and test data. | [Nygard](nygard/ephemeral.md) · [MADR](madr/ephemeral.md) |
| Run them at smaller sizes | Costs drop while environments stay available. | Performance and scaling problems may not show until production. | [Nygard](nygard/smaller-sizes.md) · [MADR](madr/smaller-sizes.md) |
| Share them across teams | Fewer environments are paid for. | Teams wait for each other and changes collide. | [Nygard](nygard/shared.md) · [MADR](madr/shared.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/non-production-costs), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
