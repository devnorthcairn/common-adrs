# How should code be split across repositories?

Repository structure affects how code is shared, how builds run and how ownership works. Changing it later is disruptive, so it is worth agreeing early.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| One repository for everything | Cross-cutting changes are atomic and code sharing is easy. | Builds and permissions need tooling to scale. | [Nygard](nygard/monorepo.md) · [MADR](madr/monorepo.md) |
| One repository per service or app | Ownership, permissions and pipelines are clear and independent. | Changes across services need coordinated pull requests. | [Nygard](nygard/repo-per-service.md) · [MADR](madr/repo-per-service.md) |
| One repository per team | Teams control their own code and workflows. | Shared code between teams needs packaging. | [Nygard](nygard/repo-per-team.md) · [MADR](madr/repo-per-team.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/repository-structure), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
