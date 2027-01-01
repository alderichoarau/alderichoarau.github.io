---
description: GitHub Pages, Content Security Policy and service worker
applyTo: 'src/index.html,src/404.html,angular.json,ngsw-config.json'
---

# Hosting

The site is static, on GitHub Pages: no server, no HTTP header of our own, no server-side rendering. `provideClientHydration()` has no use here.

`npm run build` and `npm run build:prod` both make the production build. The site is in `docs/browser`, not `docs`: serve that folder to test the real build.

## Content Security Policy

It is in a `<meta>` tag of `index.html`. `ng serve` does not show every problem: after changing it, or adding an external address, test the production build and read the browser console.

- A new external origin must be added to its directive.
- `script-src` stays without `'unsafe-inline'`. This is why `inlineCritical` is `false` in `angular.json`: with `true`, the build adds an inline `onload` that the policy blocks, and the stylesheet is never applied.
- `style-src` needs `'unsafe-inline'`: Angular adds the styles of components while the page runs, and a static site cannot give a nonce.
- `angular.json` is strict JSON: no comments.

## Budgets

The build fails above 1.3 MB for the first load, and warns above 900 kB. Find what grew before raising them.
