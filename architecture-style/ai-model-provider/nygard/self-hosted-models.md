# Self-host open-weight AI models

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

**Options considered:**

- Microsoft Foundry
- Amazon Bedrock
- Google Vertex AI
- A model vendor's own API
- Self-hosted open-weight models (chosen)

## Decision

We will self-host open-weight AI models.

_Add the reasons this answer fits your organization._

## Consequences

- Data stays entirely in our environment.
- We need GPUs, tuning skills and our own safety controls.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
