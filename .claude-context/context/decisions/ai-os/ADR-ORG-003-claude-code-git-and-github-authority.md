# ADR-ORG-003 — Claude Code's git and GitHub authority, merge stays human

Status: accepted
Date: 2026-12-05
Refs: adapted from michaelatsey/saas-btp ADR-ORG-003 and ADR-ORG-004 section 3; ADR-ORG-002.

## Context
The target workflow, from Anthropic's guidance for Claude Code, is an explicitly invoked
`/fix-issue` skill that implements, tests, commits, pushes and opens the pull request, with
reviews run in a fresh context. Claude Code works in this repository under the maintainer's
GitHub identity: GitHub cannot tell an action of Claude Code from one of the maintainer.

Permission rules are enforced by Claude Code itself, whereas instructions only shape what
Claude attempts. Permission rules match the command text, so they are not a security boundary.

## Decision
- Claude Code may run `git commit` and `git push` on working branches, and open pull requests
  into `main`. It never commits or pushes to `main`.
- Merging stays human: the maintainer reads every pull request before merging it. Auto-merge is
  not used.
- GitHub is reached through `gh` only; no GitHub MCP server is enabled, so no API path stands
  outside the permission rules that cover `gh`.
- Whether Claude Code works under a GitHub identity of its own is not decided here.

## Consequences
- What runs with or without a permission prompt is decided by ADR-ORG-004, section 3; how a merge
  by Claude Code is refused is decided by ADR-ORG-005.
- Without a ruleset on `main` (ADR-ORG-002), the rule "never on `main`" is held by instructions,
  the auto-mode classifier and the maintainer, not by the server.

## Alternatives considered
- Claude Code produces code only, the maintainer commits, pushes and opens the pull request:
  safe, but excludes the workflow above.
- Local commits only, push and pull request by the maintainer: fewer steps for Claude Code, but
  still a manual hand-off on every issue.
