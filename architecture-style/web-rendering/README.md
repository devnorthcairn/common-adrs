# Where should our web pages be rendered?

Where pages are rendered affects load speed, search visibility, hosting cost and complexity. The right answer depends on whether a product is a content site, an app behind sign-in, or both.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| In the browser, as a single-page app | Interactions feel fast once the app has loaded, and hosting is simple. | The first load is slower, and search engines see less content. | [Nygard](nygard/client-side.md) · [MADR](madr/client-side.md) |
| On the server for each request | Pages show content quickly and are easy for search engines to read. | We run and scale servers for rendering. | [Nygard](nygard/server-side.md) · [MADR](madr/server-side.md) |
| Generated when we build the site | Pages are fast, cheap to host and very reliable. | Content that changes often needs rebuilds or client-side loading. | [Nygard](nygard/static.md) · [MADR](madr/static.md) |
| Server-rendered with interactive parts | Pages load quickly and stay interactive where it matters. | The framework and its deployment are more complex. | [Nygard](nygard/hybrid.md) · [MADR](madr/hybrid.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/web-rendering), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
