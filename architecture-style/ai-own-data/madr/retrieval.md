---
status: accepted
date: YYYY-MM-DD
---

# Give AI features our data by retrieving relevant content at query time

## Context and Problem Statement

How should our AI features use our own data?

AI features are most useful when grounded in our own data. The approach affects accuracy, freshness, cost and how much has to be built and maintained.

## Considered Options

* Retrieve relevant content at query time
* Fine-tune a model on our data
* Put the relevant data in the prompt
* A provider's managed knowledge service

## Decision Outcome

Chosen option: "Retrieve relevant content at query time", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because answers can use current data and cite their sources
* Bad, because answer quality depends on building and maintaining a good search index

## Pros and Cons of the Options

### Retrieve relevant content at query time

* Good, because answers can use current data and cite their sources
* Bad, because answer quality depends on building and maintaining a good search index

### Fine-tune a model on our data

* Good, because the model learns our style and terms
* Bad, because training takes effort and the model goes stale as data changes

### Put the relevant data in the prompt

* Good, because it is simple and needs no extra infrastructure
* Bad, because it only works when the relevant data is small and known in advance

### A provider's managed knowledge service

* Good, because it is quick to set up with little to build
* Bad, because we have less control over quality, and depend on the provider

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-own-data).
