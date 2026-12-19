---
status: accepted
date: YYYY-MM-DD
---

# Manage translations in a translation management platform

## Context and Problem Statement

How should we support multiple languages?

Supporting more languages opens up users and markets, but every piece of text then needs translating and every release needs checking. Preparing the code early is much cheaper than retrofitting.

## Considered Options

* One language for now
* Translation files managed in the code
* A translation management platform
* Machine translation reviewed by people

## Decision Outcome

Chosen option: "A translation management platform", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because translators work in a proper tool, and missing text is tracked
* Bad, because it adds a subscription and a sync step to releases

## Pros and Cons of the Options

### One language for now

* Good, because there is no translation work or cost
* Bad, because adding languages later means finding and extracting text that is spread through the code

### Translation files managed in the code

* Good, because it is simple and needs no extra tools
* Bad, because translators work in code files, and missing translations are easy to miss

### A translation management platform

* Good, because translators work in a proper tool, and missing text is tracked
* Bad, because it adds a subscription and a sync step to releases

### Machine translation reviewed by people

* Good, because new languages can be added quickly and cheaply
* Bad, because quality depends on reviewers, especially for specialist terms

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/localization).
