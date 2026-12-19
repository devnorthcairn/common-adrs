# Render web pages on the server for each request

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

**Options considered:**

- In the browser, as a single-page app
- On the server for each request (chosen)
- Generated when we build the site
- Server-rendered with interactive parts

## Decision

We will render web pages on the server for each request.

_Add the reasons this answer fits your organization._

## Consequences

- Pages show content quickly and are easy for search engines to read.
- We run and scale servers for rendering.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-rendering).
