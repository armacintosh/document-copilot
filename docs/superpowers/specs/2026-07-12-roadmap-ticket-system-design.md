# Roadmap ticket system — design

## Summary

An ongoing backlog for infrastructure/feature ideas dropped in conversation with Claude, stored as independent, well-specced PRD tickets in this repo, plus a portable global skill (`idea-to-ticket`) that recognizes this convention in any repo and drives the same workflow going forward.

## Problem

Right now there's no durable place to capture ideas raised in a Claude session once the session ends. `docs/todos.md` is the *initial build* checklist (now complete) and isn't structured for open-ended, independently-scoped future work. Ideas mentioned in conversation are lost unless manually written down.

## Design

### 1. Repo structure (`roadmap/`)

```
roadmap/
├── roadmap.md              index: table of all tickets (ID, title, status, area, link)
├── TEMPLATE.md             PRD template used to create every new ticket
├── 001-<slug>/
│   └── PRD.md
├── 002-<slug>/
│   └── PRD.md
└── ...
```

- Each ticket is a numbered, sequential subfolder (`NNN-slug`) — stable ID even if the title changes later.
- Each ticket is self-contained: no assumed dependency on other tickets unless its PRD explicitly calls one out.
- `roadmap.md` is the single index — hand-editable table, status flipped as a one-line edit.

### 2. Ticket PRD template

Matches this repo's existing spec style (`docs/architecture.md`, `docs/todos.md`'s checkbox convention):

- **Summary** — one paragraph, what and why
- **Motivation / Problem** — what's broken/missing today
- **Current State** — the actual current code paths, schema, endpoints this touches (grounds the ticket in the real codebase, not a hypothetical one)
- **Proposed Solution** — approach, with alternatives noted only if a real tradeoff exists
- **Scope / Non-Goals** — explicit boundary, keeps the ticket independent
- **Acceptance Criteria** — testable `- [ ]` checklist
- **Testing Plan** — how it'll be verified
- **Open Questions** — must be empty before status moves to "In Progress"

### 3. Status lifecycle

Three states tracked in `roadmap.md`: **Proposed → In Progress → Done**. Status changes are manual (user tells Claude when work starts/finishes) — no automation tied to git/CI.

### 4. Workflow

Default behavior: when the user drops a new idea in conversation, Claude asks any needed clarifying questions, then immediately creates `roadmap/NNN-slug/PRD.md` from the template — filled in against the actual current codebase — and adds a row to `roadmap.md`. No intermediate "raw idea" staging step.

### 5. Cross-project reuse: `idea-to-ticket` global skill

The *process* (turn a conversational idea into a spec'd, indexed ticket) is reusable across projects; the *format* lives in the repo itself (`roadmap/TEMPLATE.md`, `roadmap.md`), not hardcoded into the skill. So:

- Skill lives at `~/.claude/skills/idea-to-ticket/SKILL.md` (global, not project-local).
- On trigger, the skill: (1) checks the current repo for a `roadmap/` folder; (2) if present, reads `roadmap/TEMPLATE.md` and `roadmap.md` to learn that project's exact conventions (template fields, numbering, status values); (3) follows this design's default workflow (ask clarifying questions → write PRD → update index) using whatever conventions that repo's `roadmap/` defines; (4) if no `roadmap/` folder exists in the current repo, offers to scaffold one using this design as the default template before proceeding.
- This means the skill adapts per-project automatically — a different repo with a differently-worded template still works, because the skill reads the template rather than assuming its shape.

## Non-Goals

- No automation linking ticket status to git branches, PRs, or CI.
- No cross-ticket dependency graph/tracking — kept explicitly out of scope to keep tickets independent.
- No enforcement mechanism preventing a ticket from being marked "In Progress" with open questions — this is a convention, not a lint rule.

## Acceptance Criteria

- [ ] `roadmap/roadmap.md` and `roadmap/TEMPLATE.md` exist in this repo, matching the structure above.
- [ ] `~/.claude/skills/idea-to-ticket/SKILL.md` exists, triggers on idea/ticket-capture phrasing, and correctly reads a target repo's `roadmap/` conventions before acting.
- [ ] Creating a test ticket end-to-end (via the skill) produces a correctly-numbered subfolder, a filled-in PRD, and an updated index row.
