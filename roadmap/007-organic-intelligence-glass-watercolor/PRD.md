# Organic Intelligence Decorative Layer (Glassmorphism & Watercolor Textures)

**ID:** 007
**Status:** Proposed
**Area:** Frontend

## Summary

Add the "Elevation & Depth" decorative treatments from
[`docs/client-specs/rewild-cora-design.md`](../../docs/client-specs/rewild-cora-design.md)
that ticket 002 explicitly deferred: translucent backdrop-blur ("glass")
card surfaces and watercolor-inspired background textures. This is the
layer that moves the app's visual feel from "correct tokens, flat
surfaces" (002's scope) toward the painterly reference look of the
`cora.ai` marketing site — soft, blurred glass panels floating over a
painted, textured canvas rather than flat solid-color cards.

## Motivation / Problem

Ticket 002 implemented the Organic Intelligence color, typography, and
radius tokens across the frontend (`frontend/src/index.css`,
`button.tsx`, `input.tsx`, and headline typography in the chat empty
states) and shipped as a token-only pass. After reviewing the result
against the `cora.ai` reference site, the client/stakeholder expectation
is for a more distinctive "painterly, sophisticated, editorial" surface
treatment — the flat Canvas Cream backgrounds and solid `bg-card` panels
read as correct-but-plain compared to the reference's glass cards over a
watercolor backdrop. 002's own PRD flagged this gap up front and
deferred it on purpose:

> Decorative treatments from the spec (glassmorphism, watercolor
> textures) are explicitly out of scope for this ticket — see
> Non-Goals... A follow-up ticket should be filed separately if/when the
> glassmorphism and texture treatments are wanted.

This ticket is that follow-up.

## Current State

- Ticket 002 is implemented (`roadmap/002-organic-intelligence-rebrand/PRD.md`,
  Status: Implemented) and merged the color/font/radius token layer this
  ticket builds on top of.
- `frontend/src/components/ui/card.tsx` renders a flat, solid `bg-card`
  panel with a `ring-1 ring-foreground/10` border (lines 14-17) — no
  transparency or blur.
- `frontend/src/index.css` has no background texture, gradient, or blur
  utilities defined; `--background` is a single flat Canvas Cream value.
- The spec's "Elevation & Depth" section
  (`docs/client-specs/rewild-cora-design.md:136-143`) calls for: the
  canvas layer being Canvas Cream or a watercolor texture; secondary
  containers (cards, info blocks) using semi-transparent white
  backgrounds with 20-40px backdrop blur; soft 1px low-opacity Deep
  Forest outlines instead of shadows; primary buttons staying flat/solid
  (already correct per 002).
- The spec's Components section (`docs/client-specs/rewild-cora-design.md:160-163`)
  additionally calls for card fill at 80% opacity, 24px backdrop blur,
  32px internal padding, left-aligned content.
- No watercolor/texture image assets currently exist anywhere in
  `frontend/public` or `frontend/src/assets`.

## Proposed Solution

1. **Glass card surface:** Update `frontend/src/components/ui/card.tsx`
   to a semi-transparent fill (`bg-card/80`) with `backdrop-blur-xl`
   (~24px) and replace the existing `ring-foreground/10` with a
   low-opacity Deep Forest border (`border border-primary/10`) per the
   spec's "Soft Outlines" rule. Apply consistently — no component-level
   one-offs.
2. **Background texture:** Source or generate a watercolor-style
   background image/gradient (Canvas Cream → Sand Haze, soft painterly
   texture, no client-supplied illustration currently exists — needs a
   sourcing decision, see Open Questions) and apply it as the `body` /
   app-shell background so glass cards have something to show through.
3. **Scoped rollout:** Apply the glass treatment to card-based surfaces
   in the existing chat app UI — `AuthLayout`'s card, any `Card`-based
   chat UI elements — consistent with 002's scope (existing pages/components
   only, no new marketing pages).
4. Verify performance/readability: backdrop-blur is GPU-intensive on
   some devices and can hurt text contrast — spot-check text legibility
   over the textured background at the spec's 80% opacity.

## Scope / Non-Goals

- **In scope:** backdrop-blur glass styling for existing card surfaces,
  a watercolor/painterly background texture for the app shell, contrast/
  readability verification.
- **Out of scope:**
  - New marketing or landing pages (this ticket only touches the
    existing authenticated app UI, same surfaces as 002).
  - Favicon/logo asset work (tracked separately, not part of either 002
    or this ticket).
  - Any change to the color/typography/radius tokens themselves — those
    are considered settled by 002.
  - Dark mode (still disabled app-wide, unchanged from 002).

## Acceptance Criteria

- [ ] `Card` (and any component reusing its styles) renders with
      semi-transparent fill + backdrop blur per spec, not a flat solid
      background.
- [ ] Card borders use a low-opacity Deep Forest outline instead of the
      previous solid ring/shadow.
- [ ] The app shell background shows a watercolor-style texture/gradient
      rather than a single flat color.
- [ ] Text over glass cards remains readable (manual contrast check) at
      the spec's stated 80% card opacity.
- [ ] No regression to 002's token work (colors/typography/radii
      unchanged).
- [ ] Visually verified in a browser against
      `docs/client-specs/rewild-cora-design.md`'s Elevation & Depth and
      Components sections.

## Testing Plan

- Manual: run the frontend dev server, check `AuthLayout` (login/signup)
  and any chat-UI `Card` usage for the glass effect and background
  texture.
- Manual contrast check on card text against the blurred/textured
  background.
- Visual diff (before/after screenshots) attached to the PR, same as
  002's testing approach — no automated styling test coverage.

## Open Questions

- No watercolor/texture image asset currently exists in the repo or has
  been supplied by the client. Options: (a) request a real asset from
  the client/design team, (b) generate a CSS-only gradient approximation
  (cheaper, less faithful to "painterly" feel), (c) source a placeholder
  texture for the pilot. This must be resolved before implementation
  starts — blocks moving Status to "In Progress."
- Backdrop-blur browser/perf support should be spot-checked (Safari has
  historically had quirks with `backdrop-filter` performance) — not
  blocking for scoping, but should inform implementation.
