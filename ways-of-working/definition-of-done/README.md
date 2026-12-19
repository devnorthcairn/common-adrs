# When should work count as done?

A shared definition of done stops work being reported as finished when it still needs testing, deployment or checking. It also makes progress comparable across teams.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Merged after review and tests | Done is quick to reach and easy to check. | Work can be done but still not usable by anyone. | [Nygard](nygard/merged.md) · [MADR](madr/merged.md) |
| Deployed to a test environment | Others can try the work before it reaches users. | Problems that only show in production are found later. | [Nygard](nygard/deployed-test.md) · [MADR](madr/deployed-test.md) |
| Deployed to production | Done means users can get the change. | Teams need a reliable path to production to finish anything. | [Nygard](nygard/deployed-production.md) · [MADR](madr/deployed-production.md) |
| Released and checked in production | Done means the change is working for users, not just shipped. | Items stay open longer while monitoring and checks happen. | [Nygard](nygard/released-verified.md) · [MADR](madr/released-verified.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/definition-of-done), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
