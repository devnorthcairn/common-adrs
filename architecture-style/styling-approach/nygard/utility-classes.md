# Style web interfaces with utility classes

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

**Options considered:**

- Utility classes, such as Tailwind CSS (chosen)
- Scoped CSS, such as CSS Modules
- CSS-in-JS
- Our component library's theming only

## Decision

We will style web interfaces with utility classes.

_Add the reasons this answer fits your organization._

## Consequences

- Styling is fast and consistent with a shared scale.
- Markup gets long, and the conventions take getting used to.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/styling-approach).
