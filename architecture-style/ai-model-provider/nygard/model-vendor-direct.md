# Use AI models directly from the model vendor's API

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
- A model vendor's own API (chosen)
- Self-hosted open-weight models

## Decision

We will use AI models directly from the model vendor's API.

_Add the reasons this answer fits your organization._

## Consequences

- New models and features usually arrive there first.
- Data handling, contracts and regions need separate review.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
