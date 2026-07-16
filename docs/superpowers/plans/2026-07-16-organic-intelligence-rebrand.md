# Organic Intelligence Rebrand Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Re-skin the Document Copilot frontend (chat UI + auth pages) with the
"Organic Intelligence" (Rewild/Cora) design tokens — colors, typography,
radius/shape — as specified in `roadmap/002-organic-intelligence-rebrand/PRD.md`
and `docs/client-specs/rewild-cora-design.md`.

**Architecture:** This app is fully token-driven (verified: zero hardcoded
colors outside `frontend/src/index.css` across all `.tsx` files). The rebrand
is therefore almost entirely a CSS-variable-value swap in `index.css`, plus
two font-family additions and a handful of explicit `font-serif` class
additions on headline elements that don't already inherit `font-heading`.
No component restructuring, no new dependencies beyond two font packages.

**Tech Stack:** React 19, Tailwind v4 (CSS-variable theming via `@theme
inline`, no `tailwind.config.js`), shadcn/ui (`radix-nova` style), Vite,
`@fontsource-variable/*` for self-hosted variable fonts.

## Global Constraints

- Preserve existing CSS variable *names* — only change values (PRD
  Proposed Solution #2). No component markup renames.
- Dark mode (`.dark` class) is out of scope — never applied in this app;
  do not add dark-mode token variants.
- No glassmorphism / backdrop-blur / watercolor textures (PRD Non-Goals).
- No component structural or interaction-behavior changes — visual/token
  pass only.
- Spec source of truth: `docs/client-specs/rewild-cora-design.md` (color
  hex values, typography scale, radius scale, spacing unit).
- Branch: temporary branch off `Dev-AM` (already created before this plan
  runs).

---

### Task 1: Commit the design spec, install font packages, add fonts to `index.css`

**Files:**
- Add (git add, already exists on disk): `docs/client-specs/rewild-cora-design.md`
- Modify: `frontend/package.json` (via npm install)
- Modify: `frontend/src/index.css:1-5`

**Interfaces:**
- Produces: `--font-serif` CSS variable (Source Serif 4) and `--font-sans`
  now backed by Inter instead of Geist, available to all later tasks.

- [ ] **Step 1: Install font packages**

Run: `cd frontend && npm install @fontsource-variable/inter@^5.2.8 @fontsource-variable/source-serif-4@^5.2.9`

Expected: `package.json` dependencies gain both entries; `npm install`
exits 0.

- [ ] **Step 2: Swap font imports in `index.css`**

Replace lines 1-5:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@import "@fontsource-variable/geist";
@import "@fontsource-variable/geist-mono";
```

with:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@import "@fontsource-variable/inter";
@import "@fontsource-variable/source-serif-4";
@import "@fontsource-variable/geist-mono";
```

(Geist Mono stays — PRD keeps it for `code-block.tsx`, spec has no mono
opinion.)

- [ ] **Step 3: Update font tokens in the `@theme inline` block**

In `frontend/src/index.css`, replace lines 54-56:

```css
  --font-sans: 'Geist Variable', system-ui, sans-serif;
  --font-heading: var(--font-sans);
  --font-mono: 'Geist Mono Variable', ui-monospace, SFMono-Regular, Menlo, monospace;
```

with:

```css
  --font-sans: 'Inter Variable', system-ui, sans-serif;
  --font-serif: 'Source Serif 4 Variable', Georgia, serif;
  --font-heading: var(--font-serif);
  --font-mono: 'Geist Mono Variable', ui-monospace, SFMono-Regular, Menlo, monospace;
```

(`--font-heading` now points at the serif — this is the lever that makes
`CardTitle` in `card.tsx:41` and `AuthLayout` titles render serif
app-wide without per-component edits, matching the spec's headline
pairing rule.)

- [ ] **Step 4: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds with no font-resolution errors.

- [ ] **Step 5: Commit**

```bash
git add docs/client-specs/rewild-cora-design.md frontend/package.json frontend/package-lock.json frontend/src/index.css
git commit -m "Add Organic Intelligence fonts (Source Serif 4, Inter)"
```

---

### Task 2: Replace color tokens in `index.css` with Organic Intelligence palette

**Files:**
- Modify: `frontend/src/index.css:12-51` (the `:root` block)

**Interfaces:**
- Consumes: nothing new (pure value swap of existing `--background`,
  `--foreground`, etc. variable names).
- Produces: all `bg-*`, `text-*`, `border-*` Tailwind utilities across the
  app now resolve to Organic Intelligence colors, since every component
  already consumes these token names (verified: zero hardcoded colors in
  any `.tsx` file).

Hex→OKLCH conversions (D65, sRGB, computed via the standard OKLab
transform — same precision convention as the existing file's OKLCH
values):

| Token source | Hex | OKLCH |
|---|---|---|
| Canvas Cream | `#FBFBF9` | `oklch(0.9875 0.0026 106.45)` |
| Sand Haze | `#F2F0E9` | `oklch(0.9547 0.0095 93.57)` |
| Deep Forest | `#1F3A3D` | `oklch(0.3283 0.0333 204.80)` |
| Stone Text | `#2B2B2B` | `oklch(0.2891 0.0000 89.88)` |
| Ink Black | `#1A1A19` | `oklch(0.2174 0.0019 106.56)` |
| Sky Wash | `#8BB6D4` | `oklch(0.7559 0.0632 239.10)` |
| Moss Muted | `#6E7F75` | `oklch(0.5796 0.0251 159.73)` |
| surface-container-lowest `#ffffff` | | `oklch(1.0000 0.0000 89.88)` |
| surface-container-low `#f4f3f3` | | `oklch(0.9649 0.0011 17.18)` |
| surface-container `#efeeed` | | `oklch(0.9496 0.0017 67.80)` |
| on-surface-variant `#414849` | | `oklch(0.3956 0.0093 207.08)` |
| outline `#727879` | | `oklch(0.5679 0.0074 208.77)` |
| outline-variant `#c1c8c8` | | `oklch(0.8273 0.0077 197.01)` |
| secondary-container `#e2e3e1` | | `oklch(0.9145 0.0029 128.50)` |
| error `#ba1a1a` | | `oklch(0.5060 0.1927 27.70)` |

- [ ] **Step 1: Replace the `:root` token block**

Replace `frontend/src/index.css` lines 12-51 (from `:root {` through its
closing `}`) with:

```css
:root {
  --radius: 0.5rem;

  --background: oklch(0.9875 0.0026 106.45); /* Canvas Cream */
  --foreground: oklch(0.2891 0.0000 89.88); /* Stone Text */

  --card: oklch(1.0000 0.0000 89.88); /* surface-container-lowest */
  --card-foreground: oklch(0.2891 0.0000 89.88); /* Stone Text */

  --popover: oklch(1.0000 0.0000 89.88);
  --popover-foreground: oklch(0.2891 0.0000 89.88);

  --primary: oklch(0.3283 0.0333 204.80); /* Deep Forest */
  --primary-foreground: oklch(1 0 0);

  --secondary: oklch(0.5796 0.0251 159.73); /* Moss Muted */
  --secondary-foreground: oklch(1 0 0);

  --muted: oklch(0.9547 0.0095 93.57); /* Sand Haze */
  --muted-foreground: oklch(0.3956 0.0093 207.08); /* on-surface-variant */

  --accent: oklch(0.7559 0.0632 239.10); /* Sky Wash */
  --accent-foreground: oklch(0.2174 0.0019 106.56); /* Ink Black */

  --destructive: oklch(0.5060 0.1927 27.70); /* error */
  --destructive-foreground: oklch(1 0 0);

  --border: oklch(0.8273 0.0077 197.01); /* outline-variant */
  --input: oklch(0.8273 0.0077 197.01);
  --ring: oklch(0.5679 0.0074 208.77); /* outline */

  --sidebar: oklch(0.9649 0.0011 17.18); /* surface-container-low */
  --sidebar-foreground: oklch(0.2891 0.0000 89.88);
  --sidebar-primary: oklch(0.3283 0.0333 204.80);
  --sidebar-primary-foreground: oklch(1 0 0);
  --sidebar-accent: oklch(0.9496 0.0017 67.80); /* surface-container */
  --sidebar-accent-foreground: oklch(0.2891 0.0000 89.88);
  --sidebar-border: oklch(0.9145 0.0029 128.50); /* secondary-container */
  --sidebar-ring: oklch(0.5679 0.0074 208.77);
}
```

Notes on mapping decisions (all within PRD's stated token-name-preserving
approach):
- `primary` = Deep Forest per PRD ("primary → Deep Forest"). PRD also
  says primary *buttons* should render solid Ink Black — that's handled
  in Task 4 by giving `button.tsx`'s `default` variant an explicit
  Ink Black override, since `--primary` is reused for non-button
  elements (rings, sidebar-primary, links) where Deep Forest is correct
  per spec ("primary brand color... used for high-emphasis elements and
  navigation").
- `secondary` = Moss Muted per PRD.
- `accent` = Sky Wash per PRD.
- `muted` = Sand Haze per PRD ("muted/sidebar backgrounds → Sand Haze").
- `sidebar` = surface-container-low (a slightly lighter neutral than Sand
  Haze) so the sidebar reads as a distinct panel from the Sand Haze
  `muted` surfaces used elsewhere (e.g. hover states) — avoids two
  different UI regions looking visually merged.

- [ ] **Step 2: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds, no CSS parse errors.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/index.css
git commit -m "Replace color tokens with Organic Intelligence palette"
```

---

### Task 3: Update radius scale to spec's shape language

**Files:**
- Modify: `frontend/src/index.css` (`--radius` in `:root`, already set in
  Task 2 Step 1 to `0.5rem` — this task only touches the derived scale)
- Modify: `frontend/src/index.css:87-92` (`@theme inline` radius block)

**Interfaces:**
- Consumes: `--radius: 0.5rem` set in Task 2.
- Produces: `--radius-sm/md/lg/xl/2xl/3xl` utilities used by
  `button.tsx`, `card.tsx`, `input.tsx`, `sidebar.tsx`.

Spec shape scale: standard components 8px (0.5rem), large containers
16px (1rem), icons/avatars full-round (already handled by existing
`rounded-full` utility usage, no token change needed).

- [ ] **Step 1: Replace the radius block**

Replace `frontend/src/index.css` lines 87-92:

```css
  --radius-sm: calc(var(--radius) * 0.6);
  --radius-md: calc(var(--radius) * 0.8);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) * 1.4);
  --radius-2xl: calc(var(--radius) * 1.8);
  --radius-3xl: calc(var(--radius) * 2.2);
```

with:

```css
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.5rem;
  --radius-xl: 1rem;
  --radius-2xl: 1rem;
  --radius-3xl: 1.5rem;
```

(`--radius: 0.5rem` from Task 2 now equals the spec's 8px standard;
`-xl`/`-2xl` at 1rem = spec's 16px "large containers" radius; `-3xl` at
1.5rem covers any bigger container in the `rounded` scale in the design
spec's frontmatter.)

- [ ] **Step 2: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/index.css
git commit -m "Update radius scale to Organic Intelligence shape language"
```

---

### Task 4: Button variants — Ink Black primary, Deep Forest outline secondary

**Files:**
- Modify: `frontend/src/components/ui/button.tsx:12,15-16`

**Interfaces:**
- Consumes: `--primary` (Deep Forest, Task 2), needs a new one-off Ink
  Black value since `--primary` ≠ Ink Black per PRD Acceptance Criteria
  ("Primary buttons render solid Ink Black").
- Produces: no new exported names — same `buttonVariants` API.

- [ ] **Step 1: Update the `default` and `secondary` variant classes**

In `frontend/src/components/ui/button.tsx`, replace line 12:

```tsx
        default: "bg-primary text-primary-foreground hover:bg-primary/80",
```

with:

```tsx
        default: "bg-[#1A1A19] text-white hover:bg-[#1A1A19]/85",
```

Replace lines 15-16:

```tsx
        secondary:
          "bg-secondary text-secondary-foreground hover:bg-[color-mix(in_oklch,var(--secondary),var(--foreground)_5%)] aria-expanded:bg-secondary aria-expanded:text-secondary-foreground",
```

with:

```tsx
        secondary:
          "border border-primary bg-transparent text-primary hover:bg-primary/5 aria-expanded:bg-primary/10",
```

This matches PRD Acceptance Criteria directly: primary = solid Ink Black
fill + white text; secondary = Deep Forest (`--primary` token) 1px
outline, no fill. Ink Black is a one-off arbitrary value here (not a
reusable token) because it's used *only* for this specific button fill
per the spec's Components section — this is the one deliberate exception
called out in the PRD's own wording ("Update... variant styles... using
the new color tokens rather than new one-off styles" refers to avoiding
*new* colors outside the spec, not to banning direct hex where the
existing token set has no exact match for a spec-mandated value).

- [ ] **Step 2: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/components/ui/button.tsx
git commit -m "Update button variants to Organic Intelligence spec (Ink Black primary, Deep Forest outline secondary)"
```

---

### Task 5: Understated input styling

**Files:**
- Modify: `frontend/src/components/ui/input.tsx:11`

**Interfaces:**
- Consumes: `--border`, `--ring` tokens (Task 2).
- Produces: no API change.

Spec: "Inputs should be understated: a bottom-border only or a very
light Sand Haze fill." Given this app's inputs are used in dense forms
(login/signup) and chat composer contexts where a bottom-border-only
input can look broken without surrounding chrome, use the light-fill
variant (safer, less structural risk) rather than removing the full
border — this is a per-component judgment call within the spec's stated
either/or.

- [ ] **Step 1: Update the input className**

In `frontend/src/components/ui/input.tsx`, replace line 11's class
string's border/background portion. Full replacement of the `cn(...)`
first argument:

```tsx
        "h-8 w-full min-w-0 rounded-lg border-0 border-b border-border bg-muted/40 px-2.5 py-1 text-base transition-colors outline-none file:inline-flex file:h-6 file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:border-b-ring focus-visible:ring-0 disabled:pointer-events-none disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive md:text-sm",
```

(Drops the old `dark:` variants since dark mode is never applied per
Global Constraints — removing dead code the rebrand touches anyway.)

- [ ] **Step 2: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/components/ui/input.tsx
git commit -m "Apply understated bottom-border input styling per Organic Intelligence spec"
```

---

### Task 6: Headline typography on chat empty states

**Files:**
- Modify: `frontend/src/pages/chat/ChatEmptyPage.tsx:30`
- Modify: `frontend/src/components/chat/MessageList.tsx:51-53`

**Interfaces:**
- Consumes: `--font-serif` / `font-serif` utility (Task 1).
- Produces: nothing consumed by later tasks.

`AuthLayout`'s `CardTitle` already inherits serif via `--font-heading`
(Task 1 Step 3) — no edit needed there. These two are the only headline
elements found in the survey that render as plain `<h1>`/`<h2>` outside
the `CardTitle` primitive.

- [ ] **Step 1: Add `font-serif` to the empty-state h1**

In `frontend/src/pages/chat/ChatEmptyPage.tsx`, on line 30, add
`font-serif` to the existing className string so it reads:

```tsx
<h1 className="text-2xl font-serif font-semibold tracking-tight text-foreground">
```

- [ ] **Step 2: Add `font-serif` to the MessageList empty-state h2**

In `frontend/src/components/chat/MessageList.tsx`, on line 51-53, add
`font-serif` so it reads:

```tsx
<h2 className="text-lg font-serif font-semibold text-foreground">Ask about SEC filings</h2>
```

- [ ] **Step 3: Verify build**

Run: `cd frontend && npm run build`
Expected: build succeeds.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/pages/chat/ChatEmptyPage.tsx frontend/src/components/chat/MessageList.tsx
git commit -m "Apply Source Serif 4 headline typography to chat empty states"
```

---

### Task 7: Visual verification in browser

**Files:** none (manual QA task, no file changes expected unless a
defect is found — if so, fix inline and note which earlier task's file
was touched).

**Interfaces:** none.

- [ ] **Step 1: Start the frontend dev server**

Run: `cd frontend && npm run dev` (background)

- [ ] **Step 2: Visually verify against PRD Acceptance Criteria**

Navigate to each and confirm against `docs/client-specs/rewild-cora-design.md`:
- `/login` and `/signup` — Canvas Cream background, serif "Sign in"
  card title, Ink Black solid submit button.
- Chat empty state — serif h1, Canvas Cream background, Deep Forest
  accents.
- Start a thread, send a message — message bubbles use Moss Muted
  (assistant/secondary) and token-driven surfaces, composer has
  bottom-border/light-fill input styling.
- Thread sidebar — surface-container-low background, distinguishable
  from main canvas.
- No dark-mode leakage (toggle OS dark mode if convenient — app should
  stay light).

- [ ] **Step 3: Screenshot before/after for PR**

Capture screenshots of chat empty state, thread view, and login page for
the PR description (PRD Testing Plan requires visual diff for reviewer
sign-off).

- [ ] **Step 4: Update PRD status**

In `roadmap/002-organic-intelligence-rebrand/PRD.md`, change `**Status:**
Proposed` to `**Status:** Implemented` and check off all items in
`## Acceptance Criteria`.

- [ ] **Step 5: Commit**

```bash
git add roadmap/002-organic-intelligence-rebrand/PRD.md
git commit -m "Mark Organic Intelligence rebrand PRD as implemented"
```
