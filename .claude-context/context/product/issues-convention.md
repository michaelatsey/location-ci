# GitHub Issues Convention

Scope: location-ci repository. Defines how work items (stories, spikes, chores, bugs)
are titled, labeled, tracked, and considered ready/done.

GitHub Issues is the canonical tracker for living work items. The repository holds
durable specs, designs, and decisions only — decisions under
`.claude-context/context/decisions/` (see "Durable documentation and active
decisions"). Stories are never tracked in repo markdown.

---

## 1. Title format

Plain imperative, no prefix. Labels are the single source for context, type and
priority, so the title repeats none of them. Lower-case after the first word, no
trailing period, short enough to scan in a board column. One primary context per
issue: work spanning two contexts is usually two issues.

Examples:

- Record a rent payment
- Enable GitHub security features
- Payment missing from the tenant history after a retry

---

## 2. Labels

No product context is decided yet. `ctx:platform` covers work on the repository
itself; each product context gets its `ctx:*` label just-in-time, when it enters
active work, and is added to the table below in the same pull request - never up
front.

A label is created in the repository when it is first needed. An issue form does
not add a label that does not exist in the repository (section 10).

### Context (`ctx:*`)

| Label | Context | Role |
|-------|---------|------|
| `ctx:platform` | Repository, CI, tooling | No product context |

### Type (`type:*`)

| Label | Meaning |
|-------|---------|
| `type:story` | User-facing vertical slice delivering business value |
| `type:spike` | Time-boxed technical investigation, no production code committed as outcome |
| `type:chore` | Internal work (tooling, CI, refactor, docs) with no direct user value |
| `type:bug` | Defect against expected behavior |

### Priority (`prio:*`)

| Label | Meaning |
|-------|---------|
| `prio:critical` | Blocks the increment or a critical path |
| `prio:high` | Needed for the increment, next in line |
| `prio:normal` | Planned, not urgent |
| `prio:low` | Nice to have, deferrable |

This is a personal-account repository, so organization-level issue types are
unavailable: the `type:*` labels carry that role.

---

## 3. Issue body structure

Every issue body follows the same six headings:

- Goal — what this achieves, in one or two sentences.
- Context — what is true today that makes it necessary; link the inventory, ADR or
  issue it comes from.
- Scope — what this issue covers.
- Out of scope — what it deliberately does not, so the scope cannot widen silently.
- Done when — invariants, stated as verifiable outcomes, never as steps.
- Proof — the method that will demonstrate those invariants.

---

## 4. Hierarchy and dependencies

A parent issue carries a goal; its sub-issues carry the work
(`gh issue create --parent`, or `gh issue edit --parent` afterwards). Parent
progress is visible through `subIssuesSummary`.

A dependency is not a hierarchy. Use blocked-by when one issue must complete before
another can start, and a parent/sub-issue link when one contains the other.

Dependencies are native: `gh issue create --blocked-by`,
`gh issue edit --add-blocked-by`, and their `--blocking` counterparts. Read them
with `gh api repos/OWNER/REPO/issues/<N>/dependencies/blocked_by`. A textual
`Blocked by: #N` in the body is a fallback, not the convention.

---

## 5. Branch names

`<type>/<scope>/<kebab-case-description>`, type from Conventional Commits, scope the
area the branch works on (for example `chore/repo/claude-code-layer`). Short and
descriptive, no issue number.

---

## 6. Definition of Ready (DoR)

An issue may be pulled into active work only when all of the following hold:

1. Goal and Context are written: what the work achieves, and what makes it necessary.
2. "Done when" and "Proof" are written, and "Done when" is verifiable.
3. Primary context is identified (`ctx:*` label set).
4. Known dependencies are linked (blocking issues, specs, ADRs).
5. Scope is small enough to fit within a single increment slice.

---

## 7. Definition of Done (DoD)

An issue is closed only when all of the following hold:

1. Code is merged into `main` through a pull request (ADR-ORG-002), squash-merged,
   with one closing keyword per issue: `Closes #1` then `Closes #2`, never
   `Closes #1, #2`. An issue that produces no code is closed by a proof comment
   matching its Proof section, then closed with `--reason completed`.
2. Every outcome of "Done when" is verified by the method of "Proof".
3. Tests exist as appropriate to the type (unit / integration / architecture).
4. If the work produced a non-trivial decision, an ADR is recorded per
   decisions-index.md: correct domain prefix (ADR-PROD / ADR-ARCH / ADR-ORG),
   zero-padded per-domain numbering, the standard template, and the ADR is added
   to the index. Existing ADRs are superseded, never edited.
5. No out-of-scope files were changed.

---

## 8. Milestones = Increments

Each milestone maps one-to-one to a product increment and is named
`Increment <N> - <goal>`.

A milestone is created when its increment is scoped and its first issue exists,
never up front: an empty milestone states progress that does not exist. A
milestone carries an increment goal, so an issue belongs to at most one. Roadmap
goals are carried by the issue hierarchy instead (see "Hierarchy and
dependencies"), and a roadmap issue has no milestone.

---

## 9. Relationship to ADRs

Issues track work; ADRs track decisions. When an issue surfaces a non-trivial
decision, it is recorded as an ADR under decisions-index.md governance and linked
from the issue. The issue is not a substitute for the ADR, and the ADR is not a
substitute for the issue.

---

## 10. Issue templates

Four issue forms live in `.github/ISSUE_TEMPLATE/`: story, spike, chore and bug. A
form guides, it does not enforce:

- A form applies its `type:*` label and pre-fills no title. Its body lays out the
  six headings of "Issue body structure", then the one field its type needs, if
  any: steps to reproduce for a bug, a time box for a spike. It ends with a
  `Primary context` field.
- `config.yml` sets `blank_issues_enabled: false`, which hides the blank issue for
  the Read and Triage roles only. The maintainer still sees it, labeled
  "Maintainers only", and an issue created through `gh` or the API goes through no
  form.
- A form field cannot apply a label, and a form's own `type:*` label is added only
  if it exists in the repository. The `Primary context` answer is recorded in the
  body only; the `ctx:*` and `prio:*` labels are set by hand after creation,
  whatever the form shows.

---

## 11. Durable documentation and active decisions

Work is tracked in Issues; durable specs, designs, and decisions live in the
repository. This section is authoritative for where those durable artifacts live;
CLAUDE.md carries the orientation summary.

- Decisions (ADRs) are governed by decisions-index.md and live at
  `.claude-context/context/decisions/`.
- A normative reference points to an active decision: an ADR listed as accepted in
  decisions-index.md and not superseded. A reference kept for history is marked as
  such.
- One authoritative source per rule. A cross-cutting technical decision is an ADR; a
  change to a convention is made in that convention, in the same pull request. Other
  artifacts reference a rule by its identifier; they never restate it.
- `.claude-context/` holds agent context, conventions and decisions, not produced
  product artifacts. Where durable product specs and designs live is not decided
  yet; it is added to this section when it is.
