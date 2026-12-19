# How should people be alerted and incidents coordinated?

When systems fail, the right person needs to know quickly and know what to do. A shared incident process shortens outages and makes follow-up reviews consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| PagerDuty | We get mature on-call scheduling, escalation and incident workflows. | Licenses are per user and can be costly for wide rotas. | [Nygard](nygard/pagerduty.md) · [MADR](madr/pagerduty.md) |
| Another dedicated on-call service | We get reliable alerting and rotas. | Check the vendor's roadmap and pricing, as this market changes often. | [Nygard](nygard/opsgenie-alternative.md) · [MADR](madr/opsgenie-alternative.md) |
| Our monitoring tool's alerting | There's no extra tool to buy or set up. | Rotas, escalation and incident records are basic. | [Nygard](nygard/monitoring-native.md) · [MADR](madr/monitoring-native.md) |
| Alerts to a chat channel | Everyone sees alerts where they already work. | Out-of-hours alerts are easy to miss, and nobody is clearly responsible. | [Nygard](nygard/chat-channels.md) · [MADR](madr/chat-channels.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/incident-management), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
