# Contributing to K-Universe

Thanks for your interest. This file is the org-wide default; individual repos may add their own `CONTRIBUTING.md` that takes precedence.

## Setup

```bash
git clone https://github.com/k-universe-dev/<repo>.git
cd <repo>
pnpm install
```

Requires Node 20+ and pnpm (the repo pins its version via `packageManager`). Do not use `npm` or `yarn`.

## Dev commands

```bash
pnpm dev          # run apps in watch mode
pnpm build        # build all packages
pnpm test         # run tests
pnpm lint         # lint
pnpm type-check   # typecheck
```

## Branch naming

- `feature/<short-desc>`
- `fix/<short-desc>`
- `hotfix/<short-desc>`

Default branch is `main`. Open PRs against `main`.

## Commit convention

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): subject`.
Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `build`.

## Changesets

User-facing changes to published packages need a changeset:

```bash
pnpm changeset
```

Pick the affected packages and bump level (patch/minor/major), write a short summary. Commit the generated file with your PR. Versioning and `CHANGELOG.md` are automated on release — never hand-edit changelogs.

## PRs

- Keep them focused.
- CI (lint, type-check, test, build) must pass.
- A CODEOWNER review is required before merge.
