# Keep customer data out of external AI models

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

**Options considered:**

- Only to models we host ourselves
- To provider models in our cloud tenancy and region
- To provider APIs with no-training and retention terms
- Not to external models at all (chosen)

## Decision

We will keep customer data out of external AI models.

_Add the reasons this answer fits your organization._

## Consequences

- Customer data stays fully under our control.
- AI features can't work with customer content.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data).
