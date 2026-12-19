# How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automated pull requests, merged promptly | Updates are small and security fixes arrive quickly. | The steady stream of pull requests needs good tests and attention. | [Nygard](nygard/automated-prompt.md) · [MADR](madr/automated-prompt.md) |
| Automated pull requests, batched on a schedule | Update work is predictable and less disruptive. | Fixes wait for the next batch unless urgent ones skip the queue. | [Nygard](nygard/automated-batched.md) · [MADR](madr/automated-batched.md) |
| Planned upgrade work | Upgrades get focused time and testing. | Dependencies fall far behind between upgrades, so each one is bigger and riskier. | [Nygard](nygard/upgrade-sprints.md) · [MADR](madr/upgrade-sprints.md) |
| Only when we need a fix or feature | There is no routine update work. | Known vulnerabilities linger, and eventual upgrades are painful. | [Nygard](nygard/when-needed.md) · [MADR](madr/when-needed.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
