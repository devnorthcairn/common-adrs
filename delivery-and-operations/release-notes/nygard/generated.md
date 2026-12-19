# Generate release notes from commits or pull requests

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we tell people what changed in a release?

Release notes tell users and support teams what changed and why it matters. The audience decides whether they can be generated or need writing.

**Options considered:**

- Generated from commits or pull requests (chosen)
- Written for users each release
- Announced in the product
- A changelog file in the repository

## Decision

We will generate release notes from commits or pull requests.

_Add the reasons this answer fits your organization._

## Consequences

- Notes are produced automatically for every release.
- They read as developer detail unless commits are written for users.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/release-notes).
