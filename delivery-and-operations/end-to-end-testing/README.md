# Which tool should we use for browser end-to-end tests?

Browser tests catch problems in the journeys users actually take. A shared tool lets teams share helpers, run tests in the same way and support each other.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Playwright | Tests run fast across Chromium, Firefox and WebKit with reliable waiting. | Teams need to learn its patterns to keep tests stable. | [Nygard](nygard/playwright.md) · [MADR](madr/playwright.md) |
| Cypress | We get an excellent developer experience with time-travel debugging. | Multi-tab and some cross-origin scenarios are limited. | [Nygard](nygard/cypress.md) · [MADR](madr/cypress.md) |
| Selenium | It supports the widest range of browsers and languages. | Tests are slower and need more effort to keep reliable. | [Nygard](nygard/selenium.md) · [MADR](madr/selenium.md) |
| Manual testing only | There's no test code to maintain. | Regression testing is slow and gets skipped under pressure. | [Nygard](nygard/manual-testing.md) · [MADR](madr/manual-testing.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/end-to-end-testing), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
