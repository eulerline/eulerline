# Eulerline: instructions for coding agents

## Before anything else

Read the component map in [eulerline/design](https://github.com/eulerline/design) (`component-map.md`) before proposing scope. Work that does not fit one row of it is rejected.

## This repository is public

Everything in a file, commit, issue or pull request here can be read by anyone. Nothing private is copied into one.

## Stack

Design stage: Markdown, and JSON Schema files with examples in `docs/schemas/`. The planned implementation language is Go (see `docs/design-notes.md`). There is nothing to build yet.

## Work item source

- The plan is the open GitHub issues on this repository.
- exec-plan: `docs/exec-plan.md`. A story is added there when an issue is taken up, and links to the issue.

## Repo hosting and git

GitHub, `eulerline/eulerline`. Use the `gh` CLI for pull requests.

Main is protected by the `protect-main` ruleset: a pull request, a passing `ci` check from GitHub Actions, and a branch that is up to date with main. Nobody can bypass it, administrators included.

## Delivery path

- Port: `forge.env` is present (`FORGE_PLATFORM=github`).
- Landing: PR + required checks. Landings go via a pull request and the required check; there is no integration queue in this repository.

An agent publishes the pull request and stops. It does not merge, and it does not bring a queue script in from anywhere else: a queue runs the gate of the repository it was written for.

## Governance

`.claude/gate.json` declares the rung (`adopting`) and the protected paths. Editing a protected path needs a tracked work item. Everything else is free to edit. A change to the rung or to the protected list is a reviewed pull request, never a silent edit.

## Test command

None yet. CI (`.github/workflows/ci.yml`) checks that inline relative links and heading anchors in Markdown files resolve, that cited invariant ids are defined, and that every schema in `docs/schemas/` is valid and has at least one example that matches it.

## Lint command

None yet.

## Gotchas and patterns

- CI is strict; testing before CI is best effort. Nothing a developer's machine reports is treated as proof.
- When a decision in `docs/design-notes.md` changes, change that file in the same pull request and say why.
