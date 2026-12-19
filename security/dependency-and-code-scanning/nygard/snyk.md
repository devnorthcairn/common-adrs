# Scan code and dependencies with Snyk

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we scan code and dependencies for vulnerabilities?

Most applications depend on open-source packages, and vulnerabilities are found in them constantly. Automated scanning catches known issues before release and makes fixing them routine.

**Options considered:**

- GitHub Advanced Security
- Snyk (chosen)
- SonarQube
- GitLab security scanning
- Dependency updates only

## Decision

We will scan code and dependencies with Snyk.

_Add the reasons this answer fits your organization._

## Consequences

- We get developer-friendly fixes across code, dependencies, containers and infrastructure.
- Costs grow with developers and projects scanned.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
