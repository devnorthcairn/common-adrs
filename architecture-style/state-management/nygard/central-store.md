# Manage shared front-end state in a central store library

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should web front ends manage application state?

How a front end manages state affects how easy it is to reason about, test and change as it grows. A shared approach stops each screen or team solving it differently.

**Options considered:**

- The framework's built-in state and context
- A central store library (chosen)
- A server-state library plus local state

## Decision

We will manage shared front-end state in a central store library.

_Add the reasons this answer fits your organization._

## Consequences

- Shared state has one predictable home with good debugging tools.
- It adds boilerplate and a library everyone must learn.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/state-management).
