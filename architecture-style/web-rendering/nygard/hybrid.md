# Render pages on the server and add interactivity where it is needed

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

**Options considered:**

- In the browser, as a single-page app
- On the server for each request
- Generated when we build the site
- Server-rendered with interactive parts (chosen)

## Decision

We will render pages on the server and add interactivity where it is needed.

_Add the reasons this answer fits your organization._

## Consequences

- Pages load quickly and stay interactive where it matters.
- The framework and its deployment are more complex.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-rendering).
