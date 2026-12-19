---
status: accepted
date: YYYY-MM-DD
---

# Cache server data with a server-state library and keep the rest local

## Context and Problem Statement

How should web front ends manage application state?

How a front end manages state affects how easy it is to reason about, test and change as it grows. A shared approach stops each screen or team solving it differently.

## Considered Options

* The framework's built-in state and context
* A central store library
* A server-state library plus local state

## Decision Outcome

Chosen option: "A server-state library plus local state", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because fetching, caching and refreshing server data is handled consistently
* Bad, because teams need to be clear about which state belongs to the server and which to the screen

## Pros and Cons of the Options

### The framework's built-in state and context

* Good, because there are no extra libraries to learn or upgrade
* Bad, because state shared across many screens can become hard to follow

### A central store library

* Good, because shared state has one predictable home with good debugging tools
* Bad, because it adds boilerplate and a library everyone must learn

### A server-state library plus local state

* Good, because fetching, caching and refreshing server data is handled consistently
* Bad, because teams need to be clear about which state belongs to the server and which to the screen

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/state-management).
