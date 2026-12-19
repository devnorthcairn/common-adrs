# How should we tell people what changed in a release?

Release notes tell users and support teams what changed and why it matters. The audience decides whether they can be generated or need writing.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Generated from commits or pull requests | Notes are produced automatically for every release. | They read as developer detail unless commits are written for users. | [Nygard](nygard/generated.md) · [MADR](madr/generated.md) |
| Written for users each release | Users get clear, relevant explanations. | Someone must write them every time. | [Nygard](nygard/written-per-release.md) · [MADR](madr/written-per-release.md) |
| Announced in the product | Users see changes where they work. | Only notable changes are covered, so a full record is kept elsewhere. | [Nygard](nygard/in-product.md) · [MADR](madr/in-product.md) |
| A changelog file in the repository | Developers and integrators find changes alongside the code. | End users rarely see it. | [Nygard](nygard/changelog-file.md) · [MADR](madr/changelog-file.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/release-notes), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
