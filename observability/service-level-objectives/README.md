# How should we set reliability targets for services?

Reliability targets turn "the service should be up" into something measurable. They help teams decide when to slow down and fix reliability rather than ship more features.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Service level objectives with error budgets | Teams balance new features against reliability using agreed numbers. | Choosing good indicators and targets takes effort. | [Nygard](nygard/slos-with-error-budgets.md) · [MADR](madr/slos-with-error-budgets.md) |
| Contractual SLAs only | Targets match what customers are promised. | Problems are noticed late, when the SLA is already at risk. | [Nygard](nygard/contractual-slas.md) · [MADR](madr/contractual-slas.md) |
| A single uptime target | It is simple to measure and report. | Slow or partly broken services can still count as up. | [Nygard](nygard/uptime-target.md) · [MADR](madr/uptime-target.md) |
| No formal targets | There's no measurement overhead. | Teams have no shared basis for reliability trade-offs. | [Nygard](nygard/no-formal-targets.md) · [MADR](madr/no-formal-targets.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/service-level-objectives), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
