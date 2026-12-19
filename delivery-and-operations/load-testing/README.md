# How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automated load tests on every release | Performance regressions are caught before they ship. | Tests need a realistic environment and add time to the pipeline. | [Nygard](nygard/every-release.md) · [MADR](madr/every-release.md) |
| Before major releases or peak periods | Effort goes where the risk is highest. | Gradual slowdowns between tests go unnoticed. | [Nygard](nygard/before-major-releases.md) · [MADR](madr/before-major-releases.md) |
| Gradual rollouts watched in production | Real traffic shows real behavior. | Some users can be affected before a problem is spotted. | [Nygard](nygard/in-production.md) · [MADR](madr/in-production.md) |
| Only when problems appear | No time is spent on load testing up front. | Users find performance problems first. | [Nygard](nygard/when-problems-appear.md) · [MADR](madr/when-problems-appear.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/load-testing), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
