---
status: accepted
date: 2026-11-09
supersedes: []
superseded_by:
governs:
  - specs/architecture.md
---

# 0003: `main` is the default branch and holds only released trees

This record was written after the fact, from the `main-default` plan (`plans/main-default.md`)
and the body of pull request #28, which merged it. Decided by the project owner.

## Question
Which branch is the repository's default, given that `npx skills add` installs the skill from the
default branch?

## Constraints
- `npx skills add` installs whatever the default branch holds.
- Work merges into `develop` continuously; `main` receives released, stamped trees through the
  develop-to-main Release PR.

## Options

### A: `develop` as the default
- **Buys:** the default branch is where pull requests are opened.
- **Costs:** skill users received every merge as it landed, with a bundle reporting
  `0.0.0-g<sha>`.

### B: `main` as the default
- **Buys:** skill users receive only released, stamped bundles.
- **Costs:** pull requests opened against the default branch land on `main`, so two workflows are
  needed to keep the develop-to-main flow: a required check that a PR into `main` comes from
  `develop` or `hotfix/*`, and a retarget workflow that moves other PRs onto `develop`.

## Choice
B, so that skill installs get released trees only.

- A lost because it shipped every unreleased merge to skill users.

## Revisit if
The skill installer stops installing from the default branch, or skill users are meant to track
unreleased work.
