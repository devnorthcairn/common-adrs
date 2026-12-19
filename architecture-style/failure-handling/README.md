# How should services handle failures in the services they call?

When one service fails, the services that call it can fail too. A shared approach to timeouts, retries and isolation stops one fault becoming an outage across the system.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Timeouts, retries and circuit breakers in code | Each service controls how it handles failure. | Teams must apply the same patterns consistently in every service. | [Nygard](nygard/in-code-library.md) · [MADR](madr/in-code-library.md) |
| Policies in a service mesh or gateway | Behavior is consistent and changed in one place. | It adds infrastructure to run, and code can't easily tailor the response. | [Nygard](nygard/service-mesh.md) · [MADR](madr/service-mesh.md) |
| Make calls asynchronous through queues | A slow or failed service doesn't block its callers. | Callers can't get an immediate answer, and flows are harder to trace. | [Nygard](nygard/asynchronous.md) · [MADR](madr/asynchronous.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/failure-handling), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
