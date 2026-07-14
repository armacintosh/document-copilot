# Roadmap Ticket System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the `roadmap/` PRD-ticket system in this repo and create a portable global `idea-to-ticket` skill that drives the same workflow in any repo that adopts the convention.

**Architecture:** Two independent deliverables — (1) static scaffolding files in this repo (`roadmap/roadmap.md`, `roadmap/TEMPLATE.md`), and (2) a global markdown skill file (`~/.claude/skills/idea-to-ticket/SKILL.md`) that reads whatever `roadmap/` convention it finds in the current repo before acting. No application code, no tests in the pytest/jest sense — "testing" here means creating and then removing a throwaway ticket end-to-end to prove the convention is unambiguous and the skill's instructions are followable.

**Tech Stack:** Markdown only. No build step.

## Global Constraints

- Spec source of truth: `docs/superpowers/specs/2026-07-12-roadmap-ticket-system-design.md`.
- Ticket subfolder naming: `NNN-slug` (zero-padded 3-digit sequential ID + kebab-case slug).
- Status values are exactly: `Proposed`, `In Progress`, `Done` — no others.
- Skill must be global (`~/.claude/skills/`), not project-local (`.claude/skills/`).
- Skill must read the target repo's own `roadmap/TEMPLATE.md` and `roadmap.md` rather than hardcoding this repo's field names, so it adapts to a differently-worded template in another repo.
- If a repo has no `roadmap/` folder, the skill offers to scaffold one using this plan's template as the default — it does not silently no-op or fail.

---

### Task 1: Scaffold `roadmap/` in document-copilot

**Files:**
- Create: `roadmap/roadmap.md`
- Create: `roadmap/TEMPLATE.md`

**Interfaces:**
- Produces: the on-disk convention (`roadmap.md` index table format, `TEMPLATE.md` PRD field list, `roadmap/NNN-slug/PRD.md` path shape) that Task 2's skill must read and Task 3's smoke test must exercise.

- [ ] **Step 1: Create `roadmap/TEMPLATE.md`**

```markdown
# <Title>

**ID:** NNN
**Status:** Proposed
**Area:** <Backend | Frontend | Infra | Data | Other>

## Summary

One paragraph: what this is and why it matters.

## Motivation / Problem

What's broken or missing today. Be concrete — reference actual current
behavior, not a hypothetical.

## Current State

The relevant code paths, schema, endpoints, or docs this ticket touches
today. Link to real files/lines in the repo (e.g. `backend/app/main.py:42`).
This section is what keeps the ticket grounded in the actual codebase
instead of an imagined one.

## Proposed Solution

The approach. Note alternatives only if there's a real tradeoff worth
recording — don't manufacture options for the sake of it.

## Scope / Non-Goals

What this ticket explicitly does NOT cover. Keeps it independent of other
tickets — no ticket should require another ticket to be done first unless
stated here explicitly.

## Acceptance Criteria

- [ ] Testable criterion 1
- [ ] Testable criterion 2

## Testing Plan

How this will be verified — unit/integration/manual, and what "passing"
looks like.

## Open Questions

Anything unresolved. Must be empty before Status moves to "In Progress".
```

- [ ] **Step 2: Create `roadmap/roadmap.md`**

```markdown
# Roadmap

Ongoing backlog of infrastructure and feature tickets for Document Copilot.
Each row links to a self-contained PRD in its own subfolder. See
[`TEMPLATE.md`](TEMPLATE.md) for the ticket format and
[`docs/superpowers/specs/2026-07-12-roadmap-ticket-system-design.md`](../docs/superpowers/specs/2026-07-12-roadmap-ticket-system-design.md)
for the design rationale.

Status values: `Proposed` → `In Progress` → `Done`.

| ID | Title | Status | Area | Link |
| --- | --- | --- | --- | --- |
```

- [ ] **Step 3: Verify both files render as expected**

Run: `cat roadmap/roadmap.md roadmap/TEMPLATE.md`
Expected: both files print with no truncation, table header present in `roadmap.md`, all 8 sections present in `TEMPLATE.md`.

- [ ] **Step 4: Commit**

```bash
git add roadmap/roadmap.md roadmap/TEMPLATE.md
git commit -m "$(cat <<'EOF'
Scaffold roadmap/ ticket system

Adds the PRD template and index for tracking ongoing
infrastructure/feature ideas as independent, spec'd tickets, per
docs/superpowers/specs/2026-07-12-roadmap-ticket-system-design.md.

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: Create the global `idea-to-ticket` skill

**Files:**
- Create: `~/.claude/skills/idea-to-ticket/SKILL.md`

**Interfaces:**
- Consumes: the `roadmap/roadmap.md` index table format and `roadmap/TEMPLATE.md` field list produced in Task 1 (skill must read these from whatever repo it's invoked in, not assume this repo's exact wording).
- Produces: a repeatable procedure other Claude sessions follow when the user says things like "add this to the roadmap" or "spec this out as a ticket."

- [ ] **Step 1: Write the skill file**

```markdown
---
name: idea-to-ticket
description: Use when the user wants to capture a feature/infra idea as a tracked, independent PRD ticket in the current project — phrases like "add this to the roadmap," "spec this out," "make this a ticket," or when working in a repo that has a roadmap/ folder and a new idea comes up in conversation.
---

# Idea to Ticket

Turn a conversational idea into a spec'd, indexed PRD ticket in the
current repo's `roadmap/` convention — without hardcoding any single
project's template. The format lives in the repo; this skill only drives
the process.

## Procedure

1. **Locate the convention.** Check the current repo root for a `roadmap/`
   folder.
   - If it exists: read `roadmap/TEMPLATE.md` (the PRD field list) and
     `roadmap/roadmap.md` (the index table format and current status
     values) in full before doing anything else. These files are the
     source of truth for field names, ticket numbering, and status
     values in *this* repo — do not assume they match any other repo's
     wording.
   - If it does not exist: tell the user no `roadmap/` convention was
     found and offer to scaffold one (index file + template) using the
     structure in this skill's fallback template below. Do not silently
     skip ticket creation.

2. **Clarify the idea.** Ask the user any questions needed to fill in the
   template's required fields accurately — most templates will need a
   problem statement, a proposed solution, and explicit non-goals. Ask
   one question at a time. Prefer grounding the ticket in the *current*
   codebase: read the actual files/behavior the idea touches before
   writing the "current state" section, rather than describing a
   hypothetical.

3. **Determine the next ID.** Read `roadmap/roadmap.md`'s index table,
   find the highest existing numeric ID, and use the next sequential
   number, zero-padded to match the existing width (default: 3 digits,
   e.g. `004`). Derive a kebab-case slug from the ticket title.

4. **Write the ticket.** Create `roadmap/NNN-slug/PRD.md` (or whatever
   filename convention that repo's existing tickets use — check an
   existing ticket subfolder if one exists, otherwise default to
   `PRD.md`) using the repo's own `TEMPLATE.md` field-for-field. Fill in
   every field — do not leave template placeholder text in place. Set
   the initial status to whatever this repo's index calls its first
   lifecycle state (default: `Proposed`).

5. **Update the index.** Add one row to `roadmap/roadmap.md`'s table:
   ID, title, status, area (if the table has that column), and a
   relative link to the new `PRD.md`.

6. **Confirm.** Tell the user the ticket path and ask if they want to
   review it before moving on — do not treat ticket creation as
   implicitly approved for implementation. Creating the ticket is not
   the same as starting work on it.

## Status changes

When the user says a ticket's work has started or finished, update only
the `Status` field in that ticket's own file (if the template has one)
and the corresponding row in `roadmap/roadmap.md`. Do not infer status
changes from git activity — only from explicit user instruction.

## Fallback template (used only if no `roadmap/` exists yet)

If scaffolding a new `roadmap/` folder, use this default structure:

`roadmap/roadmap.md`:

    # Roadmap

    | ID | Title | Status | Area | Link |
    | --- | --- | --- | --- | --- |

Status values: `Proposed` → `In Progress` → `Done`.

`roadmap/TEMPLATE.md`: Summary, Motivation / Problem, Current State,
Proposed Solution, Scope / Non-Goals, Acceptance Criteria (checkbox
list), Testing Plan, Open Questions.
```

- [ ] **Step 2: Verify the skill file is valid**

Run: `head -5 ~/.claude/skills/idea-to-ticket/SKILL.md`
Expected: frontmatter with `name: idea-to-ticket` and a `description:` line present.

- [ ] **Step 3: No commit needed**

`~/.claude/skills/` is outside this git repo (global, cross-project) — nothing to commit here.

---

### Task 3: Smoke-test the end-to-end flow

**Files:**
- Create (temporary): `roadmap/000-smoke-test/PRD.md`
- Modify (temporary): `roadmap/roadmap.md`

**Interfaces:**
- Consumes: `roadmap/TEMPLATE.md` and `roadmap/roadmap.md` from Task 1, the procedure from Task 2's skill file.
- Produces: confirmation that the convention is unambiguous enough to follow mechanically, then leaves the repo clean (no permanent smoke-test artifact).

- [ ] **Step 1: Manually simulate the skill's procedure**

Using `roadmap/TEMPLATE.md` as the template, create `roadmap/000-smoke-test/PRD.md` with placeholder content for a fake idea (e.g. "Add response-time logging to `/health`"), and add a matching row to `roadmap/roadmap.md`.

Run: `ls roadmap/000-smoke-test/ && cat roadmap/000-smoke-test/PRD.md`
Expected: `PRD.md` exists and contains all 8 sections from `TEMPLATE.md`, each with real (non-placeholder) content.

- [ ] **Step 2: Verify the index row**

Run: `grep "000" roadmap/roadmap.md`
Expected: one row present, linking to `000-smoke-test/PRD.md`.

- [ ] **Step 3: Remove the smoke-test artifacts**

```bash
rm -rf roadmap/000-smoke-test
git checkout -- roadmap/roadmap.md
```

Run: `git status --short roadmap/`
Expected: no output (clean — Task 1's commit already captured the real scaffolding, and the smoke test left no trace).

- [ ] **Step 4: No commit needed**

This task is verification-only; Task 1's commit already covers the permanent state.
