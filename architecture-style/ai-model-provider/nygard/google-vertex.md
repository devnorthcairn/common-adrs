# Use AI models through Google Vertex AI

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

**Options considered:**

- Microsoft Foundry
- Amazon Bedrock
- Google Vertex AI (chosen)
- A model vendor's own API
- Self-hosted open-weight models

## Decision

We will use AI models through Google Vertex AI.

_Add the reasons this answer fits your organization._

## Consequences

- Models are available under our Google Cloud agreements and controls.
- It ties AI workloads to Google Cloud.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
