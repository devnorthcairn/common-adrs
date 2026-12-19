# Style web interfaces only through our component library's theming

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

**Options considered:**

- Utility classes, such as Tailwind CSS
- Scoped CSS, such as CSS Modules
- CSS-in-JS
- Our component library's theming only (chosen)

## Decision

We will style web interfaces only through our component library's theming.

_Add the reasons this answer fits your organization._

## Consequences

- Interfaces look consistent with little custom CSS.
- Designs outside what the library offers are hard to achieve.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/styling-approach).
