# Which package manager should JavaScript projects use?

Using one package manager keeps lockfiles, CI caching and onboarding consistent. Mixing them leads to different dependency trees on different machines.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| npm | It comes with Node.js and every tool supports it. | Installs are slower and use more disk space than the alternatives. | [Nygard](nygard/npm.md) · [MADR](madr/npm.md) |
| pnpm | Installs are fast and disk-efficient, and workspaces are well supported. | Its strict dependency layout can break packages that rely on loose access. | [Nygard](nygard/pnpm.md) · [MADR](madr/pnpm.md) |
| Yarn | Workspaces are mature and installs are fast. | Major versions differ a lot, so teams must agree which one. | [Nygard](nygard/yarn.md) · [MADR](madr/yarn.md) |
| Bun | Installs and scripts are very fast. | It is newer, and some tools and hosts support it less well. | [Nygard](nygard/bun.md) · [MADR](madr/bun.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/javascript-package-manager), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
