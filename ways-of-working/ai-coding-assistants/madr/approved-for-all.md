---
status: accepted
date: YYYY-MM-DD
---

# Provide one approved AI coding assistant to all engineers

## Context and Problem Statement

How should engineers use AI coding assistants?

AI coding assistants can speed up development but send code to external services and can suggest insecure or licensed code. A clear policy sets which tools are allowed and how their output is reviewed.

## Considered Options

* An approved assistant for everyone
* Any assistant on an approved list
* Only for non-sensitive code
* Not allowed

## Decision Outcome

Chosen option: "An approved assistant for everyone", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because everyone gets the same tool with agreed data protections
* Bad, because one tool may not suit every language, editor or task

## Pros and Cons of the Options

### An approved assistant for everyone

* Good, because everyone gets the same tool with agreed data protections
* Bad, because one tool may not suit every language, editor or task

### Any assistant on an approved list

* Good, because engineers can choose what suits them within agreed protections
* Bad, because each tool needs reviewing, and licenses multiply

### Only for non-sensitive code

* Good, because sensitive code stays away from AI services
* Bad, because engineers must judge what counts as sensitive

### Not allowed

* Good, because there is no risk of code leaving through AI tools
* Bad, because engineers miss productivity gains, and some may use them anyway

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-coding-assistants).
