# location-ci — Project Root Brain

## Vision

A rental application for Cote d'Ivoire, starting with Abidjan. Tenants pay
their rent by mobile money, and each payment builds the tenant's rental history.

---

## Working rules

- **State lives in GitHub Issues.** Never in a repository file, never in memory. What is
  done, in progress or next is read from the issues and their proof comments.
- **Cite what you read.** Before asserting a path, a build or test impact, or a runtime
  behaviour, name the file you established it from. An unread claim is a defect.
- **Never route around a guard.** If a test or an architecture rule blocks you, do not
  rename, exclude or relax it to get green: either fix the code, or delete the guard
  explicitly and record why in an ADR.
- **Read the provider's current documentation before wiring an external
  service.** Keys, headers and endpoints change without notice, and both the
  repository and any model's knowledge of them are dated. Never configure a
  provider from memory.
- **Workflow.** Issue -> branch -> pull request -> squash-merge into `main` with one
  closing keyword per issue (ADR-ORG-002, ADR-ORG-004). Titles, labels, body structure,
  DoR and DoD: `.claude-context/context/product/issues-convention.md`.
- **Start and stay at the repository root.** Claude Code reads `.claude/settings.json`
  from the session's working directory, so this repository's permission rules apply
  only there. Do not start a session in a subdirectory, and do not `/cd` into one.

---

## Navigation — Where to find context

| Need | Load |
|------|------|
| Issues convention, and where durable artifacts live | `.claude-context/context/product/issues-convention.md` |
| Any decision, and why | `.claude-context/context/decisions/decisions-index.md` |
| Reviewer role and how a review answers | `AGENTS.md` |
| Review output contract | `.claude-context/context/ai-os/review-output.schema.json` |
| Taking one issue to a pull request | `.claude/skills/fix-issue/SKILL.md` |
| Claude Code permissions and hooks | `.claude/settings.json` |

---

## Conventions

- Branches: `main` is the only long-lived branch and is never committed to directly;
  work happens on `<type>/<scope>/<description>`, merged by pull request.
- Commits follow Conventional Commits 1.0.0: `<type>(<scope>): <description>`, the
  description in the imperative, no trailing period. `feat` and `fix` carry their
  specification meaning; `build`, `chore`, `ci`, `docs`, `perf`, `refactor`, `style`,
  `test` and `revert` are also used. The scope names the area of the codebase the commit
  touches (`issues`, `security`, `repo`), independently of the branch scope. A breaking
  change is marked with `!` before the colon, a `BREAKING CHANGE:` footer, or both.
- ADRs: `ADR-PROD-*` / `ADR-ARCH-*` / `ADR-ORG-*` (see decisions-index.md). Conceptual
  ADRs are written during design validation; technical ADRs once infrastructure
  constraints are known. An accepted ADR is superseded, never edited.
- Language: all repository files in English. UI labels localized, French first.
- Versioned files: plain text, no decorative emojis.
- Secrets are never written to a settings file, a repository file, or a conversation.

---

## Stack

Not decided yet. Each choice will be recorded as an ADR and listed in
`decisions-index.md`; this file does not restate them.

The stack is an implementation constraint, not a source of domain decisions. Never let a
stack name drive a modelling choice.
