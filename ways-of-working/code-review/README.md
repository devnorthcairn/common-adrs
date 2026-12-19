# How should code changes be reviewed before they merge?

Code review catches defects, spreads knowledge and keeps standards consistent. A shared rule makes expectations clear and can be enforced by branch protection.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| One approving reviewer | Every change gets a second pair of eyes without slowing delivery much. | Reviews can become a formality without clear expectations. | [Nygard](nygard/one-reviewer.md) · [MADR](madr/one-reviewer.md) |
| Two approving reviewers | Risky changes get more scrutiny. | Changes wait longer, and reviewers become a bottleneck. | [Nygard](nygard/two-reviewers.md) · [MADR](madr/two-reviewers.md) |
| Pair or ensemble programming | Review happens as code is written, and knowledge spreads quickly. | It takes more people's time per change and doesn't suit every task. | [Nygard](nygard/pair-programming.md) · [MADR](madr/pair-programming.md) |
| Review depends on risk | Low-risk changes move quickly and high-risk changes get scrutiny. | We need clear, shared rules for what counts as risky. | [Nygard](nygard/review-by-risk.md) · [MADR](madr/review-by-risk.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/code-review), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
