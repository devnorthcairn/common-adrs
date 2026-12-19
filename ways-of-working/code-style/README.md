# How should we keep code style consistent?

Consistent code is easier to read, review and change. Automating style removes a common source of review noise.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automatic formatters and linters enforced in CI | Style is rarely debated in reviews. | Introducing it to existing code creates one large formatting change. | [Nygard](nygard/formatter-in-ci.md) · [MADR](madr/formatter-in-ci.md) |
| Shared editor settings | It is light-touch and easy to adopt. | Nothing stops inconsistent code being merged. | [Nygard](nygard/editor-config-only.md) · [MADR](madr/editor-config-only.md) |
| A written style guide | Conventions beyond formatting can be explained. | It relies on reviewers remembering and applying it. | [Nygard](nygard/written-guide.md) · [MADR](madr/written-guide.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/code-style), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
