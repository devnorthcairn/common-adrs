---
status: accepted
date: YYYY-MM-DD
---

# Build web interfaces with headless components and Tailwind CSS

## Context and Problem Statement

Which component library should our web interfaces use?

A shared component library makes interfaces consistent and accessible, and speeds up building screens. It also affects how products look next to the platforms they run in.

## Considered Options

* Fluent UI
* Material UI
* Headless components with Tailwind CSS
* Our own design system

## Decision Outcome

Chosen option: "Headless components with Tailwind CSS", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get full control over look and feel
* Bad, because we own consistency and accessibility across components

## Pros and Cons of the Options

### Fluent UI

* Good, because interfaces match Microsoft 365 and Teams, with accessibility built in
* Bad, because strong custom branding takes extra effort

### Material UI

* Good, because we get a large, well-documented set of components
* Bad, because interfaces look like Google's style unless heavily themed

### Headless components with Tailwind CSS

* Good, because we get full control over look and feel
* Bad, because we own consistency and accessibility across components

### Our own design system

* Good, because interfaces match our brand exactly
* Bad, because building and maintaining components is a long-term investment

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ui-component-library).
