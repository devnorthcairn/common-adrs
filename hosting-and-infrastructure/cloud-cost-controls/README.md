# How should we keep cloud spending under control?

Cloud costs grow quietly as teams create resources. Who sees spending, and who is accountable for it, decides how quickly waste is found and how much cost shapes design.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Budgets and alerts for each team | Teams see overspending early and own their costs. | Budgets need tagging and regular review to stay meaningful. | [Nygard](nygard/team-budgets.md) · [MADR](madr/team-budgets.md) |
| Charge costs back to teams | Teams weigh cost when designing and running services. | Shared costs need allocation rules that people accept as fair. | [Nygard](nygard/chargeback.md) · [MADR](madr/chargeback.md) |
| A central FinOps function | Specialists find savings and negotiate discounts across the organization. | Teams may feel less responsible for the costs they create. | [Nygard](nygard/central-finops.md) · [MADR](madr/central-finops.md) |
| Periodic reviews, no formal controls | There is little process overhead. | Waste and surprise bills are found late. | [Nygard](nygard/periodic-review.md) · [MADR](madr/periodic-review.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/cloud-cost-controls), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
