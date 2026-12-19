# Which tools should we use for logs, metrics and alerts?

Teams need logs, metrics and alerts to spot and diagnose problems before users report them. Shared tooling means incidents can be followed across systems and on-call staff use one set of dashboards.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Azure Monitor and Application Insights | Telemetry from Azure services is collected with little set-up. | Ingestion costs grow quickly without sampling and retention limits. | [Nygard](nygard/azure-monitor.md) · [MADR](madr/azure-monitor.md) |
| Amazon CloudWatch | Telemetry from AWS services is collected with little set-up. | Cross-service investigation is harder than in dedicated observability tools. | [Nygard](nygard/cloudwatch.md) · [MADR](madr/cloudwatch.md) |
| Google Cloud Observability | Telemetry from Google Cloud services is collected with little set-up. | Workloads on other platforms need agents and extra configuration. | [Nygard](nygard/google-cloud-observability.md) · [MADR](madr/google-cloud-observability.md) |
| Datadog | We get one view across clouds, services and infrastructure. | Costs grow with hosts, logs and features, so usage needs governance. | [Nygard](nygard/datadog.md) · [MADR](madr/datadog.md) |
| Grafana, Prometheus and Loki | We get open-source tooling we can run ourselves or buy as a managed service. | Self-hosting means owning storage, scaling and upgrades. | [Nygard](nygard/grafana-stack.md) · [MADR](madr/grafana-stack.md) |
| Elastic | We get powerful search across large volumes of logs. | Clusters need careful sizing and management, even when hosted. | [Nygard](nygard/elastic.md) · [MADR](madr/elastic.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/logging-and-monitoring), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
