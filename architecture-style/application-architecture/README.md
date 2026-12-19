# How should our applications be structured?

An application's structure shapes how teams work, how it is deployed and how it grows. Agreeing a default avoids adopting distributed complexity before it is needed.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Modular monolith | We deploy one unit with clear internal boundaries, keeping operations simple. | Parts can't be scaled or released independently. | [Nygard](nygard/modular-monolith.md) · [MADR](madr/modular-monolith.md) |
| Microservices | Teams can build, release and scale services independently. | We take on distributed-system complexity in networking, data and monitoring. | [Nygard](nygard/microservices.md) · [MADR](madr/microservices.md) |
| Event-driven serverless | Components scale on demand and cost little when idle. | Flows are spread across many functions, which makes them harder to follow and test. | [Nygard](nygard/event-driven-serverless.md) · [MADR](madr/event-driven-serverless.md) |
| Single application | Development and deployment are simple while the system is small. | Without internal boundaries, change gets harder as the code grows. | [Nygard](nygard/monolith.md) · [MADR](madr/monolith.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/application-architecture), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
