# Decisions Index (ADRs)

> Every non-trivial decision is recorded as an ADR. An ADR is short, immutable once
> accepted, and superseded (never edited) when reversed.

## Domains

| Prefix | Domain | Folder |
|--------|--------|--------|
| `ADR-PROD` | Product / business scope | `decisions/product/` |
| `ADR-ARCH` | Technical architecture | `decisions/architecture/` |
| `ADR-ORG`  | AI OS / organization | `decisions/ai-os/` |

A domain's folder is created with its first ADR. The stack is not decided yet: no
`ADR-ARCH` exists.

## Numbering

`ADR-<PREFIX>-NNN-short-kebab-title.md` — NNN is a zero-padded sequence per domain
(e.g. `ADR-ORG-001-repository-is-public.md`). A number is never reused.

## Template

```
# ADR-XXX-NNN — Title

Status: proposed | accepted | superseded by ADR-...
Date: YYYY-MM-DD

## Context
What forces this decision. The problem, the constraints.

## Decision
What we chose, stated plainly.

## Consequences
What becomes easier, what becomes harder, what is now forbidden.

## Alternatives considered
Options rejected and why.
```

## Index

| ADR | Title | Status |
|-----|-------|--------|
| ADR-ORG-001 | The repository is public; no business model, pricing, commercial terms or client information in it; secret scanning and push protection become a priority | accepted |
| ADR-ORG-002 | GitHub flow: short-lived branches → PR → `main` (default, only long-lived branch), squash, branch deleted after merge; repository settings and a ruleset on `main` to align | accepted |
| ADR-ORG-003 | Claude Code may commit and push on working branches and open PRs, never on `main`; merge stays human; auto-merge not used; GitHub through `gh` only, no GitHub MCP server; a separate GitHub identity not decided | accepted |
| ADR-ORG-004 | Autonomous delivery with a second reviewer from another provider: agreement replaces approval within a two-cycle cap; commit, push and PR creation run without a prompt in auto mode; escalation points where the maintainer is always asked | accepted |
| ADR-ORG-005 | Merge commands (`gh pr merge`, the REST merge endpoint and the GraphQL merge mutations through `gh api`) denied in `.claude/settings.json` as a second layer next to the auto-mode classifier, not a boundary; no ruleset on `main` yet; separate GitHub identity for Claude Code deferred | accepted |
