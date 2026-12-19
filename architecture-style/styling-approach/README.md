# How should we style web interfaces?

The styling approach affects consistency, performance and how easily designers and developers work together. Mixing approaches in one codebase makes styles hard to maintain.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Utility classes, such as Tailwind CSS | Styling is fast and consistent with a shared scale. | Markup gets long, and the conventions take getting used to. | [Nygard](nygard/utility-classes.md) · [MADR](madr/utility-classes.md) |
| Scoped CSS, such as CSS Modules | Styles stay with their components without clashing. | Shared values need design tokens to stay consistent. | [Nygard](nygard/scoped-css.md) · [MADR](madr/scoped-css.md) |
| CSS-in-JS | Styles can use component props and theme values directly. | Some libraries add runtime cost or don't suit server rendering. | [Nygard](nygard/css-in-js.md) · [MADR](madr/css-in-js.md) |
| Our component library's theming only | Interfaces look consistent with little custom CSS. | Designs outside what the library offers are hard to achieve. | [Nygard](nygard/component-library-theme.md) · [MADR](madr/component-library-theme.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/styling-approach), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
