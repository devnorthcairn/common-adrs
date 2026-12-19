# How should we balance our automated tests?

The mix of automated tests decides how quickly feedback arrives and how much confidence each release has. A shared strategy keeps pipelines fast and tests worth maintaining.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Mostly unit tests, fewer end-to-end tests | Tests are fast and pinpoint failures. | Unit tests can miss problems where components meet. | [Nygard](nygard/test-pyramid.md) · [MADR](madr/test-pyramid.md) |
| Mostly integration tests | Tests reflect real behavior with fewer mocks. | They run slower and need realistic test environments. | [Nygard](nygard/testing-trophy.md) · [MADR](madr/testing-trophy.md) |
| Mostly end-to-end tests | Tests check what users actually do. | Suites are slow and brittle, and failures are hard to diagnose. | [Nygard](nygard/end-to-end-heavy.md) · [MADR](madr/end-to-end-heavy.md) |
| Based on the risk of each area | Effort goes where failures would hurt most. | Teams need shared judgment about what is risky. | [Nygard](nygard/risk-based.md) · [MADR](madr/risk-based.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/test-strategy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
