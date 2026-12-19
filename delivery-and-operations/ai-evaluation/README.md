# How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automated evaluation sets in CI | Changes to prompts or models are measured before release. | Building and maintaining good evaluation sets takes real effort. | [Nygard](nygard/automated-evals.md) · [MADR](madr/automated-evals.md) |
| People review sampled outputs | Reviewers catch problems that metrics miss. | It is slow and doesn't scale to every change. | [Nygard](nygard/human-review.md) · [MADR](madr/human-review.md) |
| Monitoring and user feedback in production | We learn how features perform with real use. | Problems are found after users meet them. | [Nygard](nygard/production-feedback.md) · [MADR](madr/production-feedback.md) |
| Manual testing before release | It needs no special tooling. | Results vary between testers, and regressions are easy to miss. | [Nygard](nygard/manual-testing.md) · [MADR](madr/manual-testing.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
