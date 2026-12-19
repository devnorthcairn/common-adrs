# Scan code and dependencies with GitLab security scanning

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

**Options considered:**

- GitHub Advanced Security
- Snyk
- SonarQube
- GitLab security scanning (chosen)
- Dependency updates only

## Decision

We will scan code and dependencies with GitLab security scanning.

_Add the reasons this answer fits your organization._

## Consequences

- Scans run in GitLab pipelines with results in merge requests.
- The fullest features need GitLab Ultimate.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
