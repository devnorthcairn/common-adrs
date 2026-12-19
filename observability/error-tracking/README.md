# How should we capture and triage application errors?

Errors users hit should reach the team that can fix them, with enough detail to act. A shared approach makes errors visible and triage consistent across products.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Sentry | Errors are grouped with stack traces, releases and affected users. | It is another tool and bill alongside general monitoring. | [Nygard](nygard/sentry.md) · [MADR](madr/sentry.md) |
| Our monitoring tool's error tracking | Errors sit alongside logs, traces and metrics. | Grouping and triage workflows are less focused than dedicated tools. | [Nygard](nygard/monitoring-tool.md) · [MADR](madr/monitoring-tool.md) |
| Error logs and alert rules | There's nothing new to buy. | Duplicate errors are hard to group and prioritize. | [Nygard](nygard/logs-and-alerts.md) · [MADR](madr/logs-and-alerts.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/error-tracking), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
