# Which component library should our web interfaces use?

A shared component library makes interfaces consistent and accessible, and speeds up building screens. It also affects how products look next to the platforms they run in.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Fluent UI | Interfaces match Microsoft 365 and Teams, with accessibility built in. | Strong custom branding takes extra effort. | [Nygard](nygard/fluent.md) · [MADR](madr/fluent.md) |
| Material UI | We get a large, well-documented set of components. | Interfaces look like Google's style unless heavily themed. | [Nygard](nygard/material.md) · [MADR](madr/material.md) |
| Headless components with Tailwind CSS | We get full control over look and feel. | We own consistency and accessibility across components. | [Nygard](nygard/headless-tailwind.md) · [MADR](madr/headless-tailwind.md) |
| Our own design system | Interfaces match our brand exactly. | Building and maintaining components is a long-term investment. | [Nygard](nygard/own-design-system.md) · [MADR](madr/own-design-system.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/ui-component-library), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
