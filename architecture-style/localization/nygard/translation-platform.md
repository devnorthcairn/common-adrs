# Manage translations in a translation management platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we support multiple languages?

Supporting more languages opens up users and markets, but every piece of text then needs translating and every release needs checking. Preparing the code early is much cheaper than retrofitting.

**Options considered:**

- One language for now
- Translation files managed in the code
- A translation management platform (chosen)
- Machine translation reviewed by people

## Decision

We will manage translations in a translation management platform.

_Add the reasons this answer fits your organization._

## Consequences

- Translators work in a proper tool, and missing text is tracked.
- It adds a subscription and a sync step to releases.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/localization).
