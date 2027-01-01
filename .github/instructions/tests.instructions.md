---
description: Unit tests and accessibility
applyTo: '**/*.spec.ts,src/test-setup.ts,vitest.config.ts,scripts/a11y.sh'
---

# Tests

- Vitest with jsdom, next to the file it tests. Import `describe`, `it`, `expect` and `vi` from `vitest`.
- At least 80% of statements, functions and lines, enforced by `npm run test:coverage`.
- `provideHttpClientTesting()` in the providers, never `HttpClientTestingModule`. No real network call.
- jsdom has neither layout nor `IntersectionObserver` (replaced in `test-setup.ts`): a passing test says nothing about the display. Check a visual change in a browser, in a wide and a narrow window.
- `TranslationService` loads nothing by itself: a test of the loading calls `initialize()`.

## Accessibility

`npm run a11y` must find no violation. It needs a site already served on port 4200 and Google Chrome, and downloads the matching ChromeDriver in `.cache/`. It waits 2 seconds, the time for the entrance animation to end: keep this delay in `a11y.yml` and `.gitlab-ci.yml` too. Axe does not open the menus: check the keyboard and the focus by hand when changing the navigation.
