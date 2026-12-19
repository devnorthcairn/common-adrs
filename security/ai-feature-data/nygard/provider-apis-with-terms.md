# Send customer data to provider APIs with no-training and limited retention terms

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

**Options considered:**

- Only to models we host ourselves
- To provider models in our cloud tenancy and region
- To provider APIs with no-training and retention terms (chosen)
- Not to external models at all

## Decision

We will send customer data to provider APIs with no-training and limited retention terms.

_Add the reasons this answer fits your organization._

## Consequences

- We can use the best models for each task.
- We depend on each provider's terms, which customers may want to review.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data).
