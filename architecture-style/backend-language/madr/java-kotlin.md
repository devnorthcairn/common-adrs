---
status: accepted
date: YYYY-MM-DD
---

# Use Java or Kotlin for back-end services

## Context and Problem Statement

Which language and runtime should we use for back-end services?

A shared back-end language lets developers move between teams and share libraries, pipelines and support. Exceptions can still be made where a different language clearly fits better.

## Considered Options

* C# and .NET
* Java or Kotlin on the JVM
* TypeScript on Node.js
* Python
* Go

## Decision Outcome

Chosen option: "Java or Kotlin on the JVM", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get a very large ecosystem and a deep pool of experienced developers
* Bad, because frameworks and start-up times can be heavier than lighter runtimes

## Pros and Cons of the Options

### C# and .NET

* Good, because we get strong performance, tooling and long-term support releases
* Bad, because hiring and libraries are strongest in Microsoft-centered organizations

### Java or Kotlin on the JVM

* Good, because we get a very large ecosystem and a deep pool of experienced developers
* Bad, because frameworks and start-up times can be heavier than lighter runtimes

### TypeScript on Node.js

* Good, because the same language runs in the browser and on the server
* Bad, because CPU-heavy work and dependency sprawl need care

### Python

* Good, because we can build quickly and draw on strong data and AI libraries
* Bad, because raw performance and type safety are weaker without extra tooling

### Go

* Good, because we get fast, small, simple-to-deploy services
* Bad, because its ecosystem for enterprise frameworks is smaller

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backend-language).
