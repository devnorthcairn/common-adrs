# Style web interfaces with scoped CSS such as CSS Modules

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

**Options considered:**

- Utility classes, such as Tailwind CSS
- Scoped CSS, such as CSS Modules (chosen)
- CSS-in-JS
- Our component library's theming only

## Decision

We will style web interfaces with scoped CSS such as CSS Modules.

_Add the reasons this answer fits your organization._

## Consequences

- Styles stay with their components without clashing.
- Shared values need design tokens to stay consistent.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/styling-approach).
