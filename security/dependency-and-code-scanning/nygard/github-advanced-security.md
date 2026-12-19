# Scan code and dependencies with GitHub Advanced Security

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

**Options considered:**

- GitHub Advanced Security (chosen)
- Snyk
- SonarQube
- GitLab security scanning
- Dependency updates only

## Decision

We will scan code and dependencies with GitHub Advanced Security.

_Add the reasons this answer fits your organization._

## Consequences

- Code, dependency and secret scanning are built into pull requests.
- It needs GitHub Advanced Security licenses for private repositories.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
