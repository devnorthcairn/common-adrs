# Use a provider's managed service to connect AI to our data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

**Options considered:**

- Retrieve relevant content at query time
- Fine-tune a model on our data
- Put the relevant data in the prompt
- A provider's managed knowledge service (chosen)

## Decision

We will use a provider's managed service to connect AI to our data.

_Add the reasons this answer fits your organization._

## Consequences

- It is quick to set up with little to build.
- We have less control over quality, and depend on the provider.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data).
