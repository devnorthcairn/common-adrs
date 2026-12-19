---
status: accepted
date: YYYY-MM-DD
---

# Style web interfaces only through our component library's theming

## Context and Problem Statement

How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

## Considered Options

* Utility classes, such as Tailwind CSS
* Scoped CSS, such as CSS Modules
* CSS-in-JS
* Our component library's theming only

## Decision Outcome

Chosen option: "Our component library's theming only", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because interfaces look consistent with little custom CSS
* Bad, because designs outside what the library offers are hard to achieve

## Pros and Cons of the Options

### Utility classes, such as Tailwind CSS

* Good, because styling is fast and consistent with a shared scale
* Bad, because markup gets long, and the conventions take getting used to

### Scoped CSS, such as CSS Modules

* Good, because styles stay with their components without clashing
* Bad, because shared values need design tokens to stay consistent

### CSS-in-JS

* Good, because styles can use component props and theme values directly
* Bad, because some libraries add runtime cost or don't suit server rendering

### Our component library's theming only

* Good, because interfaces look consistent with little custom CSS
* Bad, because designs outside what the library offers are hard to achieve

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/styling-approach).
