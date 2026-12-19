# Scan code with SonarQube

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

**Options considered:**

- GitHub Advanced Security
- Snyk
- SonarQube (chosen)
- GitLab security scanning
- Dependency updates only

## Decision

We will scan code with SonarQube.

_Add the reasons this answer fits your organization._

## Consequences

- We get code quality and security findings in one place.
- Dependency scanning is less complete than dedicated tools.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
