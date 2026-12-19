---
status: accepted
date: YYYY-MM-DD
---

# Build web front ends with React

## Context and Problem Statement

Which framework should we use for web front ends?

A shared front-end framework lets teams reuse components, design systems and testing practices. It also affects hiring and how easily developers move between products.

## Considered Options

* React
* Angular
* Vue
* Svelte
* Server-rendered pages

## Decision Outcome

Chosen option: "React", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get the largest ecosystem and hiring pool for web front ends
* Bad, because we choose our own routing, state and build tooling, or adopt a framework such as Next.js

## Pros and Cons of the Options

### React

* Good, because we get the largest ecosystem and hiring pool for web front ends
* Bad, because we choose our own routing, state and build tooling, or adopt a framework such as Next.js

### Angular

* Good, because we get an opinionated, complete framework suited to large teams
* Bad, because it has a steeper learning curve and more structure for small apps

### Vue

* Good, because we get an approachable framework with good defaults
* Bad, because the hiring pool and enterprise ecosystem are smaller than React's

### Svelte

* Good, because we get small, fast bundles with little boilerplate
* Bad, because the ecosystem and hiring pool are smaller

### Server-rendered pages

* Good, because pages are simple and fast to load, with little client-side code
* Bad, because rich interactive features need extra JavaScript

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/frontend-framework).
