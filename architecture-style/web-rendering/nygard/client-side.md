# Render web pages in the browser as a single-page app

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

**Options considered:**

- In the browser, as a single-page app (chosen)
- On the server for each request
- Generated when we build the site
- Server-rendered with interactive parts

## Decision

We will render web pages in the browser as a single-page app.

_Add the reasons this answer fits your organization._

## Consequences

- Interactions feel fast once the app has loaded, and hosting is simple.
- The first load is slower, and search engines see less content.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-rendering).
