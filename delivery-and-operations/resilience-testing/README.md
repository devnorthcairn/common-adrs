# How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Planned game days | Teams practice responding and find gaps in runbooks. | Each game day takes preparation and people's time. | [Nygard](nygard/game-days.md) · [MADR](madr/game-days.md) |
| Automated fault injection in test | Weaknesses are found continuously without risk to users. | Test environments may not fail the way production does. | [Nygard](nygard/automated-chaos-test.md) · [MADR](madr/automated-chaos-test.md) |
| Controlled fault injection in production | We learn how the real system behaves under failure. | It needs mature monitoring and safeguards to limit the impact on users. | [Nygard](nygard/chaos-in-production.md) · [MADR](madr/chaos-in-production.md) |
| Disaster recovery exercises only | Recovery from the biggest failures is proven. | Smaller, more common failures are not tested. | [Nygard](nygard/dr-exercises.md) · [MADR](madr/dr-exercises.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
