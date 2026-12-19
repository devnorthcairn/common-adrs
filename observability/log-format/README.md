# What format should application logs use?

Log format decides how quickly problems can be found across services and whether logs can feed alerts and dashboards. Agreeing standard fields, such as correlation IDs, matters as much as the format.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Structured JSON | Logs are easy to search, filter and turn into metrics. | Raw logs are harder for people to read without tools. | [Nygard](nygard/structured-json.md) · [MADR](madr/structured-json.md) |
| OpenTelemetry log records | Logs link to traces and work with many back ends. | It needs OpenTelemetry set up in every service. | [Nygard](nygard/opentelemetry-logs.md) · [MADR](madr/opentelemetry-logs.md) |
| Plain text lines | Logs are easy to read in a terminal. | Searching and analyzing them across services is slow and unreliable. | [Nygard](nygard/plain-text.md) · [MADR](madr/plain-text.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/log-format), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
