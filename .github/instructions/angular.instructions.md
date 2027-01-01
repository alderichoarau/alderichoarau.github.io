---
description: Components, services, styles and images
applyTo: 'src/app/**,src/main.ts,src/styles.scss,src/assets/**'
---

# Angular

## Components and services

- Standalone components, `ChangeDetectionStrategy.OnPush`, `inject()` rather than constructor parameters, readonly signals. ESLint enforces all four.
- The app is zoneless: state that changes outside a template event must be a signal, or the screen does not update. Never bring `zone.js` back into the build; only the tests load it.
- No deprecated API: `@typescript-eslint/no-deprecated` is an error. Fix the call, do not disable the rule.
- `@if`, `@for` (with `track`) and `@switch`, never `*ngIf` or `*ngFor`.
- No asynchronous work in a constructor. What must be ready before the first display goes through `provideAppInitializer()` in `app.config.ts`, as the translations do.
- Import across folders with `@core/`, `@features/`, `@app/` or `@root/`, not `../../`. An alias is declared twice, in `tsconfig.json` and in `vitest.config.ts`: change both.

## Styles

- No `@angular/animations`: it is deprecated. Use CSS keyframes.
- An animation, or a transition of `transform`, goes in `@media (prefers-reduced-motion: no-preference)`. The general rule of `styles.scss` does not stop a transition that is `!important`.
- A transition names its properties, never `all`.
- The content of a `mat-menu` is displayed in an overlay, outside the component. A scoped selector such as `.language-switcher .flag-icon` never reaches it: style it in the `::ng-deep .mat-mdc-menu-panel` block of `navigation.component.scss`.
- `.cta-button` is shared, in `styles.scss`, with `!important`: a component only adjusts its size.
- Fonts are loaded by the `<link>` tags of `index.html`. Do not add an `@import` in `styles.scss`, it would load them twice.

## Images

- `NgOptimizedImage` (`ngSrc`) for every image. `width` and `height` are the real dimensions of the file.
- When the box does not have the proportions of the image (avatar, flags), use `fill` in a container that has a `position` and a size.
- `priority` only for the avatar, the largest image of the first screen.
- WebP, at about three times the displayed size, not more.
