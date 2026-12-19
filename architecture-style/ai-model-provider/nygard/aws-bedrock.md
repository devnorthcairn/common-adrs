# Use AI models through Amazon Bedrock

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

**Options considered:**

- Microsoft Foundry
- Amazon Bedrock (chosen)
- Google Vertex AI
- A model vendor's own API
- Self-hosted open-weight models

## Decision

We will use AI models through Amazon Bedrock.

_Add the reasons this answer fits your organization._

## Consequences

- Several model families are available under our AWS agreements.
- Features vary by model and region.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
