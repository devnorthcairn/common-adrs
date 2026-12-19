# Use AI models through Microsoft Foundry

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

**Options considered:**

- Microsoft Foundry (chosen)
- Amazon Bedrock
- Google Vertex AI
- A model vendor's own API
- Self-hosted open-weight models

## Decision

We will use AI models through Microsoft Foundry.

_Add the reasons this answer fits your organization._

## Consequences

- Models run under our Azure agreements, regions and controls.
- Model choice and release timing follow what Azure offers.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
