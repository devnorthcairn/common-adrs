# How should web front ends manage application state?

How a front end manages state affects how easy it is to reason about, test and change as it grows. A shared approach stops each screen or team solving it differently.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| The framework's built-in state and context | There are no extra libraries to learn or upgrade. | State shared across many screens can become hard to follow. | [Nygard](nygard/built-in.md) · [MADR](madr/built-in.md) |
| A central store library | Shared state has one predictable home with good debugging tools. | It adds boilerplate and a library everyone must learn. | [Nygard](nygard/central-store.md) · [MADR](madr/central-store.md) |
| A server-state library plus local state | Fetching, caching and refreshing server data is handled consistently. | Teams need to be clear about which state belongs to the server and which to the screen. | [Nygard](nygard/server-state-library.md) · [MADR](madr/server-state-library.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/state-management), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
