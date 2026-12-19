# Manage translations in files in the codebase

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we support multiple languages?

Supporting more languages opens up users and markets, but every piece of text then needs translating and every release needs checking. Preparing the code early is much cheaper than retrofitting.

**Options considered:**

- One language for now
- Translation files managed in the code (chosen)
- A translation management platform
- Machine translation reviewed by people

## Decision

We will manage translations in files in the codebase.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple and needs no extra tools.
- Translators work in code files, and missing translations are easy to miss.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/localization).
