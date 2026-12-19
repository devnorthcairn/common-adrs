# Fine-tune a model on our data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

**Options considered:**

- Retrieve relevant content at query time
- Fine-tune a model on our data (chosen)
- Put the relevant data in the prompt
- A provider's managed knowledge service

## Decision

We will fine-tune a model on our data.

_Add the reasons this answer fits your organization._

## Consequences

- The model learns our style and terms.
- Training takes effort and the model goes stale as data changes.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data).
