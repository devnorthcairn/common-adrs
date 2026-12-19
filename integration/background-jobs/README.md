# How should we run scheduled and background jobs?

Background and scheduled work is easy to overlook until it fails silently. A shared approach makes jobs observable, retryable and owned.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Serverless functions on a schedule | There's nothing to keep running, and we pay per run. | Long-running jobs hit execution time limits. | [Nygard](nygard/serverless-timers.md) · [MADR](madr/serverless-timers.md) |
| Queue-driven worker services | Work is retried, scaled and isolated from user requests. | We run and monitor the workers and queues. | [Nygard](nygard/queue-workers.md) · [MADR](madr/queue-workers.md) |
| A workflow or orchestration engine | Multi-step jobs keep their state and resume after failures. | It is another platform to learn and operate. | [Nygard](nygard/workflow-engine.md) · [MADR](madr/workflow-engine.md) |
| Cron or scheduled tasks on servers | It is simple and familiar. | Jobs fail silently unless monitored, and the server is a single point of failure. | [Nygard](nygard/cron-on-servers.md) · [MADR](madr/cron-on-servers.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/background-jobs), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
