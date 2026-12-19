---
status: accepted
date: YYYY-MM-DD
---

# Scan code and dependencies with GitHub Advanced Security

## Context and Problem Statement

How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

## Considered Options

* GitHub Advanced Security
* Snyk
* SonarQube
* GitLab security scanning
* Dependency updates only

## Decision Outcome

Chosen option: "GitHub Advanced Security", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because code, dependency and secret scanning are built into pull requests
* Bad, because it needs GitHub Advanced Security licenses for private repositories

## Pros and Cons of the Options

### GitHub Advanced Security

* Good, because code, dependency and secret scanning are built into pull requests
* Bad, because it needs GitHub Advanced Security licenses for private repositories

### Snyk

* Good, because we get developer-friendly fixes across code, dependencies, containers and infrastructure
* Bad, because costs grow with developers and projects scanned

### SonarQube

* Good, because we get code quality and security findings in one place
* Bad, because dependency scanning is less complete than dedicated tools

### GitLab security scanning

* Good, because scans run in GitLab pipelines with results in merge requests
* Bad, because the fullest features need GitLab Ultimate

### Dependency updates only

* Good, because known vulnerable packages are flagged and updated with little effort
* Bad, because flaws in our own code are not scanned

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
