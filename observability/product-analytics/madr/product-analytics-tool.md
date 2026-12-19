---
status: accepted
date: YYYY-MM-DD
---

# Measure product usage with a product analytics tool

## Context and Problem Statement

How should we measure how people use our products?

Usage data shows which features help users and where they struggle, but collecting it raises privacy, consent and security questions. A shared approach keeps data comparable across products.

## Considered Options

* A product analytics tool
* A web analytics tool
* Our own events in our data platform
* No usage tracking

## Decision Outcome

Chosen option: "A product analytics tool", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because funnels, retention and feature use are quick to explore
* Bad, because usage data leaves our systems, which needs consent and privacy review

## Pros and Cons of the Options

### A product analytics tool

* Good, because funnels, retention and feature use are quick to explore
* Bad, because usage data leaves our systems, which needs consent and privacy review

### A web analytics tool

* Good, because it is cheap and quick to add for page-level traffic
* Bad, because it says little about how features inside an app are used

### Our own events in our data platform

* Good, because we own the data and can join it with other business data
* Bad, because we build the dashboards and analysis ourselves

### No usage tracking

* Good, because there is nothing to consent to or secure
* Bad, because product decisions rely on feedback and opinion instead of data

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/product-analytics).
