---
status: accepted
date: YYYY-MM-DD
---

# Use AI models directly from the model vendor's API

## Context and Problem Statement

Which provider should supply AI models for our products?

AI features send product data to a model provider, so the choice affects privacy, cost, quality and contracts. A shared provider lets teams reuse evaluation, safety and spend controls.

## Considered Options

* Microsoft Foundry
* Amazon Bedrock
* Google Vertex AI
* A model vendor's own API
* Self-hosted open-weight models

## Decision Outcome

Chosen option: "A model vendor's own API", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because new models and features usually arrive there first
* Bad, because data handling, contracts and regions need separate review

## Pros and Cons of the Options

### Microsoft Foundry

* Good, because models run under our Azure agreements, regions and controls
* Bad, because model choice and release timing follow what Azure offers

### Amazon Bedrock

* Good, because several model families are available under our AWS agreements
* Bad, because features vary by model and region

### Google Vertex AI

* Good, because models are available under our Google Cloud agreements and controls
* Bad, because it ties AI workloads to Google Cloud

### A model vendor's own API

* Good, because new models and features usually arrive there first
* Bad, because data handling, contracts and regions need separate review

### Self-hosted open-weight models

* Good, because data stays entirely in our environment
* Bad, because we need GPUs, tuning skills and our own safety controls

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-model-provider).
