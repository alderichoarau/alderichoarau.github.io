# AGENTS.md

Instructions for AI coding agents (Claude Code, GitHub Copilot coding agent, code review, etc.)
working in this repository.

## Project

Angular 22 portfolio site (standalone components, signals, zoneless change detection), built with
Node 26 and tested with Vitest. Deployed to GitHub Pages; also mirrored (read-only, do not act on
mirror-side changes) to GitLab and Bitbucket -- see the "Mirrors" section in `README.md`.

## Commands

- `npm ci` -- install dependencies
- `npm run lint` -- ESLint
- `npm run format:check` -- Prettier check
- `npm test` / `npm run test:coverage` -- Vitest
- `npm run build:prod` -- production build (must succeed before considering a change done)
- `npm run a11y` -- axe-core audit of a site already served on <http://localhost:4200>

## Language

- Everything in Git is in English: code, comments, commit messages, branch names, docs.
- Text shown on the site is in French and English, in `src/assets/i18n/fr.json` and `en.json`, never
  written in a template. Both files have exactly the same keys. French is the default.

## Commits and releases

- Do not commit, push, open a pull request, or start a deployment or release unless asked to.
- Conventional commits (`feat:`, `fix:`, `refactor:`, `chore:`, `docs:`...), signed.
- Never add a `Co-Authored-By` trailer, a "Generated with" line, or a session link to a commit or a
  pull request.
- Do not change `version` in `package.json` by hand: `release-prepare.yml` does it.

## Architecture

```
src/
  app/
    core/components/   navigation, footer
    core/services/     data, translation, scroll animations, SEO
    features/          one folder per section of the page
  assets/i18n/         fr.json, en.json
  index.html           SEO tags, Content Security Policy
  styles.scss          Material theme, CSS variables, shared classes
```

A single page: no router, no server, no form. Do not add a dependency for something Angular, CSS or
the browser already does.

## Comments

Comment only what the code cannot say: a reason, a constraint, a trap. No comment that repeats the
line below it.

## Rules of each part

The rules of this file are for the whole project. Before changing one of these parts, also read its
file: GitHub Copilot adds it by itself, from its `applyTo`, and `CLAUDE.md` imports them all.

- `.github/instructions/angular.instructions.md`: components, services, styles, images.
- `.github/instructions/hosting.instructions.md`: GitHub Pages, Content Security Policy, service
  worker.
- `.github/instructions/tests.instructions.md`: unit tests, accessibility.
- `.github/instructions/workflows.instructions.md`: GitHub Actions, mirrors, dependencies.

A rule is written once: here when it concerns everything, otherwise in the file of its part.

## Reviewing dependency-update pull requests

When reviewing a Dependabot PR (title contains "patch-updates group", "minor-updates group", or
"major-updates group"), a passing CI run is not sufficient on its own -- CI does not catch every
behavioral change a dependency bump can introduce. For each bumped package in the PR:

1. Read that package's changelog/release notes between the old and new version for breaking
   changes, deprecations, or behavior changes -- not just the version number bumped.
2. Search this repository for actual usage of that package's APIs, and check whether anything used
   here is affected by what changed.
3. Run `npm run lint`, `npm run test:coverage`, and `npm run build:prod` yourself rather than
   assuming the PR's own CI result is enough.

Leave a PR review comment summarizing what you checked and why, and end it with a clear
recommendation: either that the update looks safe to merge, or specifically what needs a human
look before merging and why. Do not approve or merge the PR yourself unless explicitly asked to.
