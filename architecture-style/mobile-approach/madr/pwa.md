---
status: accepted
date: YYYY-MM-DD
---

# Deliver mobile experiences as a progressive web app

## Context and Problem Statement

How should we build mobile apps?

The mobile approach decides how many codebases a team maintains and how closely apps match each platform. It also shapes hiring and how much is shared with web development.

## Considered Options

* Native, with Swift and Kotlin
* React Native
* Flutter
* .NET MAUI
* Progressive web app

## Decision Outcome

Chosen option: "Progressive web app", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because there's one web codebase and no app store release process
* Bad, because access to device features and app store visibility is limited

## Pros and Cons of the Options

### Native, with Swift and Kotlin

* Good, because apps get the best performance and immediate access to platform features
* Bad, because we build and maintain two codebases

### React Native

* Good, because one codebase serves iOS and Android, sharing skills with React web work
* Bad, because some platform features need native modules

### Flutter

* Good, because one codebase gives a consistent look on iOS and Android
* Bad, because the team needs Dart skills, which are less common

### .NET MAUI

* Good, because one C# codebase targets mobile and desktop
* Bad, because its ecosystem and community are smaller than the alternatives

### Progressive web app

* Good, because there's one web codebase and no app store release process
* Bad, because access to device features and app store visibility is limited

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/mobile-approach).
