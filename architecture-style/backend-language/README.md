# Which language and runtime should we use for back-end services?

A shared back-end language lets developers move between teams and share libraries, pipelines and support. Exceptions can still be made where a different language clearly fits better.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| C# and .NET | We get strong performance, tooling and long-term support releases. | Hiring and libraries are strongest in Microsoft-centered organizations. | [Nygard](nygard/dotnet.md) · [MADR](madr/dotnet.md) |
| Java or Kotlin on the JVM | We get a very large ecosystem and a deep pool of experienced developers. | Frameworks and start-up times can be heavier than lighter runtimes. | [Nygard](nygard/java-kotlin.md) · [MADR](madr/java-kotlin.md) |
| TypeScript on Node.js | The same language runs in the browser and on the server. | CPU-heavy work and dependency sprawl need care. | [Nygard](nygard/typescript-node.md) · [MADR](madr/typescript-node.md) |
| Python | We can build quickly and draw on strong data and AI libraries. | Raw performance and type safety are weaker without extra tooling. | [Nygard](nygard/python.md) · [MADR](madr/python.md) |
| Go | We get fast, small, simple-to-deploy services. | Its ecosystem for enterprise frameworks is smaller. | [Nygard](nygard/go.md) · [MADR](madr/go.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/backend-language), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
