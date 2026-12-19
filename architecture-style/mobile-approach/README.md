# How should we build mobile apps?

The mobile approach decides how many codebases a team maintains and how closely apps match each platform. It also shapes hiring and how much is shared with web development.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Native, with Swift and Kotlin | Apps get the best performance and immediate access to platform features. | We build and maintain two codebases. | [Nygard](nygard/native.md) · [MADR](madr/native.md) |
| React Native | One codebase serves iOS and Android, sharing skills with React web work. | Some platform features need native modules. | [Nygard](nygard/react-native.md) · [MADR](madr/react-native.md) |
| Flutter | One codebase gives a consistent look on iOS and Android. | The team needs Dart skills, which are less common. | [Nygard](nygard/flutter.md) · [MADR](madr/flutter.md) |
| .NET MAUI | One C# codebase targets mobile and desktop. | Its ecosystem and community are smaller than the alternatives. | [Nygard](nygard/maui.md) · [MADR](madr/maui.md) |
| Progressive web app | There's one web codebase and no app store release process. | Access to device features and app store visibility is limited. | [Nygard](nygard/pwa.md) · [MADR](madr/pwa.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/mobile-approach), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
