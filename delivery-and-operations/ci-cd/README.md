# Which tool should build, test and deploy our code?

Automated build, test and deployment makes releases repeatable and reduces manual errors. One CI/CD tool lets teams share templates, security controls and expertise.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| GitHub Actions | Pipelines live next to the code, with a large library of reusable actions. | Third-party actions need reviewing and pinning to keep the supply chain safe. | [Nygard](nygard/github-actions.md) · [MADR](madr/github-actions.md) |
| GitLab CI/CD | Pipelines, environments and security scans are built into GitLab. | It works best when code is also hosted in GitLab. | [Nygard](nygard/gitlab-ci.md) · [MADR](madr/gitlab-ci.md) |
| Azure Pipelines | We get mature release pipelines with approvals and Azure integration. | YAML and classic pipelines differ, which can confuse teams. | [Nygard](nygard/azure-pipelines.md) · [MADR](madr/azure-pipelines.md) |
| Jenkins | We get almost unlimited flexibility from a self-hosted tool. | We own its servers, plugins, upgrades and security. | [Nygard](nygard/jenkins.md) · [MADR](madr/jenkins.md) |
| CircleCI | We get fast, hosted pipelines that work with several source control platforms. | It is another vendor and bill alongside source control. | [Nygard](nygard/circleci.md) · [MADR](madr/circleci.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ci-cd), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
