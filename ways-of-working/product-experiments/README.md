# How should we test product changes with users?

How product changes are tested decides how confidently we know they help users. More rigorous approaches give better evidence but take longer and need more traffic.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A/B tests for significant changes | Decisions rest on measured effects rather than opinion. | Tests need enough traffic, careful set-up and time to reach a result. | [Nygard](nygard/ab-tests.md) · [MADR](madr/ab-tests.md) |
| Gradual rollouts watched on metrics | Problems are caught early with limited exposure. | It shows harm more than it proves benefit. | [Nygard](nygard/gradual-rollout.md) · [MADR](madr/gradual-rollout.md) |
| User research before building | Weak ideas are dropped before engineering time is spent. | What people say in research doesn't always match what they do. | [Nygard](nygard/research-first.md) · [MADR](madr/research-first.md) |
| Ship and gather feedback | Changes reach users quickly with little overhead. | Feedback comes from vocal users and is hard to measure. | [Nygard](nygard/ship-and-listen.md) · [MADR](madr/ship-and-listen.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/product-experiments), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
