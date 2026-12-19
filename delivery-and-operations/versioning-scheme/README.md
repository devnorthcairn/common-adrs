# How should we number releases?

Consistent version numbers make releases traceable for support, customers and dependent systems. A shared scheme avoids confusion between products.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Semantic versioning | Version numbers tell consumers whether a change is breaking. | Teams must judge consistently what counts as breaking. | [Nygard](nygard/semver.md) · [MADR](madr/semver.md) |
| Calendar versioning | It is obvious how recent a release is. | The number doesn't say whether a change is breaking. | [Nygard](nygard/calver.md) · [MADR](madr/calver.md) |
| Build numbers or commit ids | It is fully automatic and exactly traceable. | It means little to customers or support staff. | [Nygard](nygard/build-numbers.md) · [MADR](madr/build-numbers.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/versioning-scheme), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
