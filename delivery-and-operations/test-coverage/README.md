# What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A minimum percentage enforced in CI | Untested code can't slip in unnoticed. | Teams may write tests to hit the number rather than to catch bugs. | [Nygard](nygard/minimum-enforced.md) · [MADR](madr/minimum-enforced.md) |
| Coverage must not drop | Coverage only improves, without an arbitrary target. | Legitimate refactoring can be blocked by small drops. | [Nygard](nygard/no-decrease.md) · [MADR](madr/no-decrease.md) |
| Reported but not enforced | Teams see coverage and use judgment. | Coverage drifts down when delivery pressure rises. | [Nygard](nygard/reported-only.md) · [MADR](madr/reported-only.md) |
| Not measured | There is no tooling or debate about numbers. | Gaps in testing are invisible. | [Nygard](nygard/not-measured.md) · [MADR](madr/not-measured.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/test-coverage), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
