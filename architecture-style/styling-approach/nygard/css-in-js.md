# Style web interfaces with CSS-in-JS

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

**Options considered:**

- Utility classes, such as Tailwind CSS
- Scoped CSS, such as CSS Modules
- CSS-in-JS (chosen)
- Our component library's theming only

## Decision

We will style web interfaces with CSS-in-JS.

_Add the reasons this answer fits your organization._

## Consequences

- Styles can use component props and theme values directly.
- Some libraries add runtime cost or don't suit server rendering.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/styling-approach).
