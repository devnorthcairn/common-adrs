# Where should we host source code?

Source control is where code, reviews and history live, and it anchors pipelines and access control. One platform keeps permissions, audits and developer workflows consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| GitHub | We get the largest ecosystem of integrations, actions and developer familiarity. | Advanced security features need GitHub Advanced Security licenses. | [Nygard](nygard/github.md) · [MADR](madr/github.md) |
| GitLab | Source control, CI/CD and security scanning live in one product. | Its marketplace of third-party integrations is smaller than GitHub's. | [Nygard](nygard/gitlab.md) · [MADR](madr/gitlab.md) |
| Azure Repos | Code sits alongside Azure Boards and Azure Pipelines. | Fewer third-party tools and integrations target it than GitHub. | [Nygard](nygard/azure-repos.md) · [MADR](madr/azure-repos.md) |
| Bitbucket | Code integrates closely with Jira and other Atlassian tools. | Its CI/CD and integration ecosystem is smaller than the alternatives. | [Nygard](nygard/bitbucket.md) · [MADR](madr/bitbucket.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/source-control), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
