# ADR-ORG-001 — The repository is public

Status: accepted
Date: 2026-12-05
Refs: adapted from michaelatsey/saas-btp ADR-ORG-001.

## Context
The repository is public on GitHub so that its contents can be read, as `README.md` states.
`LICENSE` and `README.md` already state that public visibility grants no reuse right, and
`SECURITY.md` routes vulnerability reports to GitHub's private reporting. Secret scanning and
push protection are currently disabled on the repository.

A public repository is read by anyone: whatever it holds is published, including its history.

## Decision
The repository is public. It holds the product's code, conventions and decisions, and nothing
that is not meant to be published: no business model, no pricing, no commercial terms, no
client or partner information. Those live outside the repository.

## Consequences
- Any committed secret would be public: secret scanning and push protection become a priority.
- A business or commercial question raised by an issue or a pull request is settled outside the
  repository; the repository records only what the product needs from the answer.
- Public visibility grants no reuse right: `LICENSE` stays the statement of record.

## Alternatives considered
- Private repository: hides the code, but the contents could no longer be read without access,
  which is why the repository is public.
