---
status: accepted
date: YYYY-MM-DD
---

# Render web pages in the browser as a single-page app

## Context and Problem Statement

Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

## Considered Options

* In the browser, as a single-page app
* On the server for each request
* Generated when we build the site
* Server-rendered with interactive parts

## Decision Outcome

Chosen option: "In the browser, as a single-page app", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because interactions feel fast once the app has loaded, and hosting is simple
* Bad, because the first load is slower, and search engines see less content

## Pros and Cons of the Options

### In the browser, as a single-page app

* Good, because interactions feel fast once the app has loaded, and hosting is simple
* Bad, because the first load is slower, and search engines see less content

### On the server for each request

* Good, because pages show content quickly and are easy for search engines to read
* Bad, because we run and scale servers for rendering

### Generated when we build the site

* Good, because pages are fast, cheap to host and very reliable
* Bad, because content that changes often needs rebuilds or client-side loading

### Server-rendered with interactive parts

* Good, because pages load quickly and stay interactive where it matters
* Bad, because the framework and its deployment are more complex

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/web-rendering).
