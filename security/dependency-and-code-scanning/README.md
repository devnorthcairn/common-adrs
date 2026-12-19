# How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| GitHub Advanced Security | Code, dependency and secret scanning are built into pull requests. | It needs GitHub Advanced Security licenses for private repositories. | [Nygard](nygard/github-advanced-security.md) · [MADR](madr/github-advanced-security.md) |
| Snyk | We get developer-friendly fixes across code, dependencies, containers and infrastructure. | Costs grow with developers and projects scanned. | [Nygard](nygard/snyk.md) · [MADR](madr/snyk.md) |
| SonarQube | We get code quality and security findings in one place. | Dependency scanning is less complete than dedicated tools. | [Nygard](nygard/sonarqube.md) · [MADR](madr/sonarqube.md) |
| GitLab security scanning | Scans run in GitLab pipelines with results in merge requests. | The fullest features need GitLab Ultimate. | [Nygard](nygard/gitlab-security.md) · [MADR](madr/gitlab-security.md) |
| Dependency updates only | Known vulnerable packages are flagged and updated with little effort. | Flaws in our own code are not scanned. | [Nygard](nygard/dependabot-only.md) · [MADR](madr/dependabot-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
