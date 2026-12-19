# Put the relevant data directly into each prompt

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

**Options considered:**

- Retrieve relevant content at query time
- Fine-tune a model on our data
- Put the relevant data in the prompt (chosen)
- A provider's managed knowledge service

## Decision

We will put the relevant data directly into each prompt.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and needs no extra infrastructure.
- It only works when the relevant data is small and known in advance.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data).
