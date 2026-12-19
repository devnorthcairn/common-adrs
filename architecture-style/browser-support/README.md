# Which browsers should our web apps support?

Browser support decides which web features we can use and how much testing every release needs. Writing it down settles arguments about old browsers before they come up.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Current versions of the major browsers | We can use modern web features with little extra testing. | Users on old or locked-down devices may be unable to use the app. | [Nygard](nygard/evergreen.md) · [MADR](madr/evergreen.md) |
| Browsers used by a set share of our users | Support follows real usage and is easy to explain. | The list needs reviewing as usage data changes. | [Nygard](nygard/by-usage.md) · [MADR](madr/by-usage.md) |
| Current browsers plus versions customers require | Customers on managed or older devices are not left out. | Older browsers add testing and can hold back modern features. | [Nygard](nygard/customer-requirements.md) · [MADR](madr/customer-requirements.md) |
| One standard browser | Testing is simple. | It only works where we control the devices people use. | [Nygard](nygard/one-browser.md) · [MADR](madr/one-browser.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/browser-support), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
