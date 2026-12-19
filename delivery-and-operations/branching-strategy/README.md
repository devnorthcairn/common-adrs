# How should we branch and merge code?

The branching model decides how often work is integrated, how changes are reviewed and how releases are cut. A shared model keeps pipelines and expectations consistent across teams.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Trunk-based development | Changes integrate continuously and merge conflicts stay small. | We need strong automated tests and feature flags for unfinished work. | [Nygard](nygard/trunk-based.md) · [MADR](madr/trunk-based.md) |
| Short-lived feature branches | Every change is reviewed before it reaches the main branch. | Branches that live too long cause painful merges. | [Nygard](nygard/short-lived-feature-branches.md) · [MADR](madr/short-lived-feature-branches.md) |
| Gitflow | Planned releases, hotfixes and development work are kept separate. | The extra branches slow delivery and suit scheduled releases more than continuous delivery. | [Nygard](nygard/gitflow.md) · [MADR](madr/gitflow.md) |
| Release branches | We can support several released versions at once. | Fixes must be applied to every supported branch. | [Nygard](nygard/release-branches.md) · [MADR](madr/release-branches.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/branching-strategy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
