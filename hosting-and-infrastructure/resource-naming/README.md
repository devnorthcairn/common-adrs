# How should we name cloud resources?

Consistent names make resources easy to find, secure and cost. Many resource names can't be changed after creation, so the convention needs agreeing early.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our own pattern with environment and purpose | Anyone can tell what a resource is and where it belongs. | The pattern must fit each resource type's naming limits. | [Nygard](nygard/our-pattern.md) · [MADR](madr/our-pattern.md) |
| The provider's recommended convention | There is a documented standard to follow and tooling that supports it. | It may not fit how we organize teams and products. | [Nygard](nygard/provider-convention.md) · [MADR](madr/provider-convention.md) |
| Rely on tags, keep names simple | Names stay short, and tags can change without recreating resources. | Tags must be enforced, or resources become hard to identify. | [Nygard](nygard/tags-not-names.md) · [MADR](madr/tags-not-names.md) |
| Each team chooses | Teams move fast without coordination. | Shared tooling, cost reports and audits struggle with mixed names. | [Nygard](nygard/team-choice.md) · [MADR](madr/team-choice.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/resource-naming), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
