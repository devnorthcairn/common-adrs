# Give AI features our data by retrieving relevant content at query time

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

**Options considered:**

- Retrieve relevant content at query time (chosen)
- Fine-tune a model on our data
- Put the relevant data in the prompt
- A provider's managed knowledge service

## Decision

We will give AI features our data by retrieving relevant content at query time.

_Add the reasons this answer fits your organization._

## Consequences

- Answers can use current data and cite their sources.
- Answer quality depends on building and maintaining a good search index.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data).
