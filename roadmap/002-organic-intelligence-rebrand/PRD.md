# Apply "Organic Intelligence" Design System (Rewild/Cora Branding)

**ID:** 002
**Status:** Implemented
**Area:** Frontend

## Summary

Re-skin the entire frontend — chat UI (message list, bubbles, composer,
sidebar, thread list) and all other app surfaces — with the "Organic
Intelligence" design tokens defined in
[`docs/client-specs/rewild-cora-design.md`](../../docs/client-specs/rewild-cora-design.md).
This replaces the current neutral/monochrome shadcn theme with the
brand's warm-neutral color palette, serif/sans typography pairing, and
spacing/shape scale. Decorative treatments from the spec (glassmorphism,
watercolor textures) are explicitly out of scope for this ticket — see
Non-Goals.

## Motivation / Problem

The app currently ships with the default shadcn "radix-nova" theme: a
strict light-only, monochrome (neutral base color) look using Geist and
Geist Mono, defined entirely as OKLCH CSS variables in
`frontend/src/index.css:12-51`. There is no brand identity applied — it
reads as generic tooling UI rather than the "painterly, editorial,
Humanist AI" identity specified for the product. The client has supplied
a concrete design spec (colors, type scale, spacing, radii) that needs
to be translated into this app's existing Tailwind v4 / CSS-variable
theming system.

## Current State

- `frontend/src/index.css` (121 lines) is the single source of theme
  tokens:
  - `:root` block (lines 12–51) defines `--background`, `--foreground`,
    `--card`, `--primary`, `--secondary`, `--muted`, `--accent`,
    `--destructive`, `--border`, `--input`, `--ring`, `--sidebar-*`, and
    `--radius` (0.625rem), all in OKLCH.
  - `@theme inline` block (lines 53–93) maps those into Tailwind
    utilities (`--color-*`, `--font-*`, `--radius-sm/md/lg/xl/2xl/3xl`).
  - Fonts are imported at lines 4–5 via `@fontsource-variable/geist` and
    `@fontsource-variable/geist-mono`, mapped to `--font-sans` /
    `--font-heading` / `--font-mono` (lines 54–56).
  - A comment at lines 7–9 notes dark mode is intentionally unused
    (`.dark` class never applied) — this ticket keeps that as-is; only
    light-mode tokens are in scope.
- No `tailwind.config.js` exists — Tailwind v4 is configured purely via
  this CSS file plus the `@tailwindcss/vite` plugin
  (`frontend/vite.config.ts:2,7`).
- `frontend/components.json` pins the shadcn style to `radix-nova` /
  `baseColor: neutral` / `cssVariables: true`.
- shadcn primitives live in `frontend/src/components/ui/` (`button.tsx`,
  `card.tsx`, `input.tsx`, `badge.tsx`, `sidebar.tsx`, etc.) and a
  chat-specific primitive layer (`chat-container.tsx`, `message.tsx`,
  `prompt-input.tsx`, `prompt-suggestion.tsx`, `scroll-area.tsx`,
  `code-block.tsx`, `markdown.tsx`).
- Feature-level chat components build on those primitives:
  `frontend/src/components/chat/ChatLayout.tsx`, `MessageList.tsx`,
  `MessageBubble.tsx`, `AssistantMessage.tsx`, `AssistantMarkdown.tsx`,
  `ChatInput.tsx`, `ThreadSidebar.tsx`, `UserMenu.tsx`, plus
  `frontend/src/pages/chat/ChatThreadPage.tsx` and `ChatEmptyPage.tsx`.
- The target spec, `docs/client-specs/rewild-cora-design.md`, defines
  colors (Canvas Cream `#FBFBF9`, Deep Forest `#1F3A3D`, Stone Text
  `#2B2B2B`, Ink Black `#1A1A19`, Sky Wash `#8BB6D4`, Moss Muted
  `#6E7F75`, Sand Haze `#F2F0E9`, plus a full Material-style token set),
  typography (Source Serif 4 for display/headline, Inter for body/UI,
  italic-serif accents in headlines), an 8px spacing unit with
  120px/64px section gaps, and a shape scale (8px standard radius, 16px
  for large containers, full-round for icons/avatars only).

## Proposed Solution

1. **Fonts:** Add `Source Serif 4` alongside the existing Inter-family
   setup. Replace Geist/Geist Mono sans usage with Inter per the spec
   (spec does not define a mono font — keep Geist Mono for code blocks
   in `code-block.tsx` since the spec has no opinion there). Map
   `--font-sans: 'Inter', ...` and add `--font-serif: 'Source Serif 4',
   ...` in `frontend/src/index.css`.
2. **Color tokens:** Replace the OKLCH values in the `:root` block of
   `frontend/src/index.css` with the spec's palette, converting hex to
   OKLCH to stay consistent with the existing token format (`background`
   → Canvas Cream, `foreground`/`on-surface` → Stone Text or Ink Black
   per usage, `primary` → Deep Forest, `secondary` → Moss Muted,
   `accent` → Sky Wash, `muted`/`sidebar` backgrounds → Sand Haze /
   surface-container tones, `destructive` → the spec's `error` value).
   Preserve the existing variable *names* so no component markup needs
   to change — only values.
3. **Radius/shape:** Update `--radius` and the derived
   `--radius-sm/md/lg/xl` scale in the `@theme inline` block to match
   the spec's 8px (standard) / 16px (large containers) / full (icons,
   avatars) shape language.
4. **Spacing:** Audit chat layout components (`ChatLayout.tsx`,
   `MessageList.tsx`, `ChatThreadPage.tsx`) and any marketing/other
   pages for hardcoded gap/padding values that should follow the spec's
   8px base unit and larger section gaps; adjust Tailwind spacing
   utility usage where it diverges materially (not a token-file change,
   since Tailwind's default spacing scale already follows an 4px/8px
   pattern — this is a per-component review, not a global variable).
5. **Component-level typography:** Apply `font-serif` (Source Serif 4)
   to headline-level text (e.g. empty-state heading in
   `ChatEmptyPage.tsx`, any page titles) and keep body/UI text on
   `font-sans` (Inter), per the spec's serif/sans pairing rule.
6. **Buttons/inputs/cards:** Update `button.tsx`, `card.tsx`,
   `input.tsx` variant styles only as needed to reflect the spec's
   flat/solid primary button (Ink Black fill), ghost/outline secondary
   (1px Deep Forest border), and understated input styling (bottom-
   border or light fill) — using the new color tokens rather than new
   one-off styles.
7. Verify dark mode remains inert (spec is a single light palette; no
   `.dark` variant work required).

## Scope / Non-Goals

- **In scope:** color tokens, typography tokens/usage, radius/shape
  tokens, and spacing adjustments across the whole frontend app (chat
  UI and any other existing pages/components that consume the shared
  theme).
- **Out of scope (this ticket):**
  - Glassmorphism / translucent backdrop-blur card treatments described
    in the spec's "Elevation & Depth" section.
  - Watercolor-inspired background textures / illustrations.
  - Any new marketing/landing pages, illustrations, or imagery.
  - Dark mode theming (spec provides only one palette; current app has
    dark mode disabled and this ticket does not change that).
  - Changing component *structure* or interaction behavior — this is a
    visual token/styling pass only.
  - A follow-up ticket should be filed separately if/when the
    glassmorphism and texture treatments are wanted.

## Acceptance Criteria

- [x] `frontend/src/index.css` color tokens are replaced with values
      derived from `docs/client-specs/rewild-cora-design.md`, with the
      whole app (chat + any other pages) re-themed via those shared
      variables — no component hardcodes a spec color as a one-off.
- [x] Source Serif 4 is loaded and applied to headline/display text;
      Inter is applied to body and UI text app-wide.
- [x] Radius tokens reflect the spec's 8px/16px/full shape scale.
- [x] Primary buttons render solid Ink Black with white text; secondary
      buttons render as Deep Forest outline/ghost.
- [x] No glassmorphism, backdrop-blur, or watercolor texture assets are
      introduced by this ticket.
- [x] Dark mode remains disabled/unaffected (no visual regression if a
      user's OS is in dark mode, since `.dark` is never applied).
- [x] Chat UI (empty state, thread view, message bubbles, composer,
      sidebar) and at least one non-chat page are visually verified
      against the new palette in a browser.

## Testing Plan

- Manual: run the frontend dev server, visit the chat empty state,
  start a thread, send a message, and confirm colors/typography/radii
  match the spec across `ChatEmptyPage`, `ChatThreadPage`,
  `MessageBubble`, `AssistantMessage`, `ChatInput`, `ThreadSidebar`.
- Manual: spot-check any other existing top-level pages/routes for
  theme consistency (no orphaned hardcoded colors left over from the
  old neutral theme).
- Visual diff (before/after screenshots) attached to the PR for
  reviewer sign-off, since this is a purely visual change with no
  automated test coverage for styling.

## Open Questions

- None — palette, typography, and shape values are fully specified in
  `docs/client-specs/rewild-cora-design.md`. Exact hex→OKLCH conversions
  and per-token mapping decisions are left to implementation but do not
  block scoping this ticket.
