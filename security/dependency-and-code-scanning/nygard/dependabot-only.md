# Rely on automated dependency updates for vulnerability fixes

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
- GitLab security scanning
- Dependency updates only (chosen)

## Decision

We will rely on automated dependency updates for vulnerability fixes.

_Add the reasons this answer fits your organization._

## Consequences

- Known vulnerable packages are flagged and updated with little effort.
- Flaws in our own code are not scanned.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-and-code-scanning).
