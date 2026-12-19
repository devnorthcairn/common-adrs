# Generate web pages as static files when we build the site

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

**Options considered:**

- In the browser, as a single-page app
- On the server for each request
- Generated when we build the site (chosen)
- Server-rendered with interactive parts

## Decision

We will generate web pages as static files when we build the site.

_Add the reasons this answer fits your organization._

## Consequences

- Pages are fast, cheap to host and very reliable.
- Content that changes often needs rebuilds or client-side loading.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-rendering).
