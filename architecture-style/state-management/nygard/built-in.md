# Manage front-end state with the framework's built-in state and context

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should web front ends manage application state?

How a front end manages state affects how easy it is to reason about, test and change as it grows. A shared approach stops each screen or team solving it differently.

**Options considered:**

- The framework's built-in state and context (chosen)
- A central store library
- A server-state library plus local state

## Decision

We will manage front-end state with the framework's built-in state and context.

_Add the reasons this answer fits your organization._

## Consequences

- There are no extra libraries to learn or upgrade.
- State shared across many screens can become hard to follow.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/state-management).
