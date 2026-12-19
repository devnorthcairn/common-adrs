# How should applications emit traces and telemetry?

How applications produce telemetry decides how easily a request can be traced across services and how locked in the monitoring tool becomes. A shared standard keeps instrumentation consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| OpenTelemetry | Instrumentation is vendor-neutral, so we can change back-ends later. | Some libraries and signals are less mature than vendor agents. | [Nygard](nygard/opentelemetry.md) · [MADR](madr/opentelemetry.md) |
| The monitoring vendor's agent or SDK | We get the deepest features of our chosen tool with little effort. | Changing monitoring vendor means re-instrumenting applications. | [Nygard](nygard/vendor-agent.md) · [MADR](madr/vendor-agent.md) |
| Structured logs only | Instrumentation stays simple. | Following a request across services is slow during incidents. | [Nygard](nygard/logs-only.md) · [MADR](madr/logs-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/telemetry-standard), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
