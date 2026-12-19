# Use TypeScript on Node.js for back-end services

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which language and runtime should we use for back-end services?

A shared back-end language lets developers move between teams and share libraries, pipelines and support. Exceptions can still be made where a different language clearly fits better.

**Options considered:**

- C# and .NET
- Java or Kotlin on the JVM
- TypeScript on Node.js (chosen)
- Python
- Go

## Decision

We will use TypeScript on Node.js for back-end services.

_Add the reasons this answer fits your organization._

## Consequences

- The same language runs in the browser and on the server.
- CPU-heavy work and dependency sprawl need care.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/backend-language).
