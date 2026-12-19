# Which framework should we use for web front ends?

A shared front-end framework lets teams reuse components, design systems and testing practices. It also affects hiring and how easily developers move between products.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| React | We get the largest ecosystem and hiring pool for web front ends. | We choose our own routing, state and build tooling, or adopt a framework such as Next.js. | [Nygard](nygard/react.md) · [MADR](madr/react.md) |
| Angular | We get an opinionated, complete framework suited to large teams. | It has a steeper learning curve and more structure for small apps. | [Nygard](nygard/angular.md) · [MADR](madr/angular.md) |
| Vue | We get an approachable framework with good defaults. | The hiring pool and enterprise ecosystem are smaller than React's. | [Nygard](nygard/vue.md) · [MADR](madr/vue.md) |
| Svelte | We get small, fast bundles with little boilerplate. | The ecosystem and hiring pool are smaller. | [Nygard](nygard/svelte.md) · [MADR](madr/svelte.md) |
| Server-rendered pages | Pages are simple and fast to load, with little client-side code. | Rich interactive features need extra JavaScript. | [Nygard](nygard/server-rendered.md) · [MADR](madr/server-rendered.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/frontend-framework), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
