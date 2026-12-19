# Send customer data only to AI models we host ourselves

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

**Options considered:**

- Only to models we host ourselves (chosen)
- To provider models in our cloud tenancy and region
- To provider APIs with no-training and retention terms
- Not to external models at all

## Decision

We will send customer data only to AI models we host ourselves.

_Add the reasons this answer fits your organization._

## Consequences

- Customer data never leaves our environment.
- We run, scale and update the models, and may not get the most capable ones.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data).
