---
status: accepted
date: YYYY-MM-DD
---

# Send customer data to provider APIs with no-training and limited retention terms

## Context and Problem Statement

Where can our AI features send customer data?

AI features often send customer data to a model provider. Where it may go affects contracts, data residency, customer trust and which models we can use.

## Considered Options

* Only to models we host ourselves
* To provider models in our cloud tenancy and region
* To provider APIs with no-training and retention terms
* Not to external models at all

## Decision Outcome

Chosen option: "To provider APIs with no-training and retention terms", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we can use the best models for each task
* Bad, because we depend on each provider's terms, which customers may want to review

## Pros and Cons of the Options

### Only to models we host ourselves

* Good, because customer data never leaves our environment
* Bad, because we run, scale and update the models, and may not get the most capable ones

### To provider models in our cloud tenancy and region

* Good, because data stays in our chosen region under our cloud agreement
* Bad, because model choice is limited to what our cloud offers there

### To provider APIs with no-training and retention terms

* Good, because we can use the best models for each task
* Bad, because we depend on each provider's terms, which customers may want to review

### Not to external models at all

* Good, because customer data stays fully under our control
* Bad, because AI features can't work with customer content

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-feature-data).
