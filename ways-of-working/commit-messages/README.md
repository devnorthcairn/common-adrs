# How should we write commit messages?

Commit history is how teams later find out what changed and why. A shared convention makes history searchable and can drive release notes and versioning.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Conventional Commits | Changelogs and version numbers can be generated automatically. | Everyone must learn the format, and it needs checking in CI. | [Nygard](nygard/conventional-commits.md) · [MADR](madr/conventional-commits.md) |
| A summary with a work item reference | Every change traces back to why it was made. | Commits without a work item need a convention too. | [Nygard](nygard/work-item-link.md) · [MADR](madr/work-item-link.md) |
| Squash merges using the pull request title | History has one clear entry per change. | Detail from individual commits is lost from the main branch. | [Nygard](nygard/squash-pr-title.md) · [MADR](madr/squash-pr-title.md) |
| A clear summary line, no fixed format | There is nothing to learn or enforce. | Messages vary, and history is harder to scan or automate. | [Nygard](nygard/free-form.md) · [MADR](madr/free-form.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/commit-messages), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
