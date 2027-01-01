---
description: GitHub Actions, mirrors and dependencies
applyTo: '.github/workflows/**,.github/dependabot.yml,.gitlab-ci.yml,bitbucket-pipelines.yml,package.json,.npmrc,.nvmrc'
---

# Workflows

The role and trigger of each workflow are in the [README](../../README.md#github-actions-workflows): keep its table true when one changes.

- Every step has a name saying what it does, and `permissions` are as small as possible.
- Node comes from `.nvmrc`. `engine-strict=true` in `.npmrc` makes `npm install` fail with another version. When it changes, also change `engines` in `package.json`, and the image in `.gitlab-ci.yml` and `bitbucket-pipelines.yml`.
- The checks of `ci.yml` are repeated in `.gitlab-ci.yml` and `bitbucket-pipelines.yml`: a renamed npm script must be changed in all three. Deployment is only on GitHub.
- Never trust the title of a pull request or `github.actor` to decide something in a workflow: both can be forged. `dependabot-auto-merge.yml` explains what to use instead.
- No `pull_request_target`: GitHub blocks it by default on public repositories, and the run fails before it starts. A run started by Dependabot only sees the Dependabot secrets, not the Actions ones.
- `a11y.yml` and `dast.yml` start after the workflow named "CD - Deploy to GitHub Pages": renaming it stops them silently.

## Dependencies

- Exact versions in `package.json`, no `^` or `~`.
- All the `@angular/*` packages move together, and `typescript` stays in the range that `@angular/compiler-cli` and `typescript-eslint` declare in their `peerDependencies`. Until both accept TypeScript 7: `npx npm-check-updates -u --reject typescript`.
- `.npmrc` has `legacy-peer-deps=true`: npm does not report an incompatible version. Check the `peerDependencies` yourself.
- `@types/node` keeps the same major version as `.nvmrc`.
- Dependabot merges patch updates by itself; minor and major ones wait for a review. It ignores TypeScript from 6.1: remove this from `dependabot.yml` once Angular accepts it.
