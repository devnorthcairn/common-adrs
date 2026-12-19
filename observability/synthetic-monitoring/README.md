# How should we check that services are up from a user's point of view?

Internal metrics can look healthy while users can't reach a service. Checks from outside show what users actually experience and catch DNS, certificate and network problems.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Availability tests in our monitoring tool | Checks and alerts live alongside other telemetry. | Checks usually run from the provider's regions only. | [Nygard](nygard/monitoring-tool-checks.md) · [MADR](madr/monitoring-tool-checks.md) |
| A dedicated uptime monitoring service | Checks run independently of our main provider and can feed a status page. | It is another tool and alert source to manage. | [Nygard](nygard/dedicated-uptime-service.md) · [MADR](madr/dedicated-uptime-service.md) |
| Scripted user journeys | Key journeys such as sign-in and checkout are tested continuously. | Scripts need maintaining as the interface changes. | [Nygard](nygard/scripted-journeys.md) · [MADR](madr/scripted-journeys.md) |
| We rely on users and internal monitoring | There's nothing extra to set up. | Some outages are found by customers first. | [Nygard](nygard/user-reports.md) · [MADR](madr/user-reports.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/synthetic-monitoring), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
