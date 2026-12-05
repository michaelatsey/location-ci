# ADR-ORG-004 — Autonomous delivery with a second reviewer, merge stays human

Status: accepted
Date: 2026-12-05
Refs: adapted from michaelatsey/saas-btp ADR-ORG-004; ADR-ORG-003.

## Context
The maintainer works alone and needs to ship fast without lowering quality. Under ADR-ORG-003,
Claude Code can take an issue from reading to pull request. If every plan, commit, push and pull
request stops for the maintainer's approval, each issue interrupts the maintainer four or five
times before the merge, and none of those stops protects `main`: permission rules match command
text and can be bypassed by a differently written command.

A model from another provider fails in ways uncorrelated with Claude's, which makes it a useful
second reviewer. GitHub applies the same principle to its own coding agent: its pull requests
must be reviewed and merged by a human.

## Decision

### 1. A second reviewer from another provider
A model from another provider than the author's reviews, read-only, every plan, issue
breakdown, design artifact and diff that would otherwise need the maintainer's approval. Codex
is the first choice. The reviewer never writes to the repository. Its output follows one
committed schema (`.claude-context/context/ai-os/review-output.schema.json`: verdict, blocking
and non-blocking findings, each tied to a requirement, a decision or a convention), so the tool
can be replaced without changing the workflow.

### 2. Agreement replaces approval, within a cap
A step that needs approval advances without the maintainer when the author and both reviewers
(the fresh-context Claude review and the second reviewer) keep no blocking finding. A finding
counts as blocking only if it affects correctness, a stated requirement or a recorded decision.
After two review cycles on the same artifact, a remaining blocking finding goes to the
maintainer. While no second reviewer is available, every step that would advance on agreement
stops for the maintainer.

### 3. Commit, push and pull request without a prompt
Within the authority of ADR-ORG-003, Claude Code commits and pushes on working branches, and
opens pull requests, without a permission prompt. `.claude/settings.json` carries no `ask` rule
on these commands and no `allow` rule: in auto mode the classifier reviews each action; in
manual mode the commands still prompt.

### 4. Where the maintainer is always asked
- The validation of every design artifact, and of the decisions it raises.
- Every merge.
- Any irreversible action: destructive schema change, deletion of data or files outside a
  working branch, anything touching production.
- Any disagreement still open after the review cap.
- Any question only the client or the business can answer; it is never guessed.

## Consequences
- An issue interrupts the maintainer once, at the merge, unless an escalation point is hit.
- The pull request carries what the maintainer needs to decide without re-running anything:
  verification output, every review finding and what was done with it, and what was
  deliberately left out.
- The quality of unattended work rests on verification: tests written first, local verification
  shown in the pull request and, once configured, required checks on `main`.
- `/fix-issue` (`.claude/skills/fix-issue/SKILL.md`) implements the agreement rule and the
  escalation points.
- Usage of the second reviewer counts against its provider's limits.
- Auto-merge is not used (ADR-ORG-003); it may be revisited once interruptions and review times
  have been measured.

## Alternatives considered
- Approval by the maintainer at every step: safe, but four or five stops per issue, none of which
  protects `main`.
- Auto-merge on green checks: fewest stops, but no required check exists yet, so a green run
  proves little.
- A second Claude subagent only: free and already in place, but its blind spots correlate with
  the author's.
- A custom orchestrator between the two models: more to build and maintain than one skill.
