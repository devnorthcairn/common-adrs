# Send customer data only to provider models in our own tenancy and region

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

**Options considered:**

- Only to models we host ourselves
- To provider models in our cloud tenancy and region (chosen)
- To provider APIs with no-training and retention terms
- Not to external models at all

## Decision

We will send customer data only to provider models in our own tenancy and region.

_Add the reasons this answer fits your organization._

## Consequences

- Data stays in our chosen region under our cloud agreement.
- Model choice is limited to what our cloud offers there.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data).
