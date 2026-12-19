# How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A transactional email service | Delivery, bounces and reputation are handled for us. | Each new channel, such as SMS or push, needs another service. | [Nygard](nygard/email-service.md) · [MADR](madr/email-service.md) |
| A notification platform for all channels | Email, SMS, push and in-app messages share templates and preferences. | It is another platform to pay for and depend on. | [Nygard](nygard/notification-platform.md) · [MADR](madr/notification-platform.md) |
| Our own shared notification service | Templates, preferences and logging work the same across applications. | We build and run it, including delivery problems. | [Nygard](nygard/shared-service.md) · [MADR](madr/shared-service.md) |
| Each application sends its own | Teams pick what suits them. | Branding, preferences and unsubscribes are inconsistent across products. | [Nygard](nygard/each-application.md) · [MADR](madr/each-application.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Integration](../README.md)
