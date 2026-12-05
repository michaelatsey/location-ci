# ADR-ORG-002 — GitHub flow branch model

Status: accepted
Date: 2026-12-05
Refs: adapted from michaelatsey/saas-btp ADR-ORG-002.

## Context
The repository starts with a single branch, `main`, its default branch. GitHub applies closing
keywords only to pull requests that target the default branch. A second long-lived branch
(an integration branch promoted into `main`) makes every promotion a squash that leaves `main`
holding commits absent from the other branch, and the two diverge although they hold the same
content.

The repository settings currently allow merge commits, rebase merges and squash merges, and do
not delete a branch once it is merged.

## Decision
Adopt the GitHub flow: short-lived branches -> pull request -> `main` (default branch), squash
merge, branch deleted after merge. `main` is the only long-lived branch, and nothing is
committed to it directly.

## Consequences
- Closing keywords work on every pull request; issues close automatically at merge.
- No promotions, hence no squash divergence.
- The repository settings are to be aligned with this decision: squash merge only, and merged
  branches deleted automatically. Until then the maintainer chooses the squash merge by hand.
- A ruleset on `main` (pull request required, linear history) is the server-side enforcement of
  this decision. It is not configured yet; until it is, nothing on the server stops a direct
  push to `main`.

## Alternatives considered
- An integration branch as default, `main` as release branch: closing keywords would work, but
  each squash promotion recreates the divergence, and it needs two rulesets and a guard against
  deleting the integration branch.
