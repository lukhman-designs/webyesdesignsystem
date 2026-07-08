---
name: webyes-design-system
description: Implements WebYes UI components exactly as specified in the Figma design system, with zero hallucination. Use this skill whenever building, editing, or reviewing any WebYes screen or component in code, generating UI from the Figma file, writing a PR that touches UI, or answering any question about WebYes buttons, forms, cards, modals, tokens, or design tokens. Always consult this skill before writing WebYes UI code, even if the request seems simple (e.g. "add a button") — the component inventory and token rules here override general design instincts or memory of similar-looking components from other projects.
---

# WebYes Design System — AI Skill (v1.1)

> **Living document.** Owned and versioned — see Ownership & update triggers below.
> Generated 2026-07-06 from the Figma source of truth.
> **v1.1 (2026-07-07):** added ownership & update triggers, gap resolution statuses, icon accessibility guidance.

**Source file:** [WebYes Design System 2.0 (Figma)](https://www.figma.com/design/5MeKIDB4LQn8CRT53rWoSW/WebYes-Design-system-2.0)
**In-file companions:** 📇 INVENTORY (truth table) · 💻 DEV HANDOFF (code contracts) · 🤖 AI READINESS (system checklist) · 🗄️ ARCHIVE (deprecated — never pull from here)

---

## Ownership & update triggers

**Owner:** Lukhman P (lukhman@mozilor.com) — Design System owner, Mozilor Technologies.
**Co-maintainer:** Rahul (design tokens).

The owner is the only person who resolves Gap items, approves deprecations, and bumps the version of this doc.

**Re-run the extraction and bump the version when ANY of these happen:**
- A component set is added, renamed, or archived, or a variant property/value changes in Figma
- A token is added, renamed, or retired in any variable collection (Brand / Alias / Mapping), or a text/effect style changes
- Anything is moved to 🗄️ ARCHIVE or marked 🚫 DEPRECATED
- A Gap item below is resolved (flip its status in the same edit)
- Quarterly review — even if nothing changed, re-verify and re-date the doc
- Kickoff of any major feature build that will consume the design system

**How to re-run:** ask Claude (with the Figma MCP) to re-extract the component inventory from the source file, diff it against this page, update the affected rows/sections, and add a one-line changelog entry at the top. Never hand-edit inventory rows from memory.

---

## Overview

This skill teaches an AI tool (Claude, Cursor, etc.) or a developer how to implement WebYes UI **exactly as specified in Figma — with zero hallucination**. WebYes is an enterprise SaaS platform (accessibility scanning) by Mozilor Technologies.

Use this skill when: building any WebYes screen or component in code, reviewing a PR against the design system, or generating UI from the Figma file via MCP.

**The contract is simple: every component is resolved by its Figma node-id, every value is a semantic token, every state is a documented variant.** If any of those three cannot be satisfied, stop and ask — do not approximate.

---

## Tech stack assumptions

- **React + TypeScript**, components in `src/components/ui/<name>.tsx` (per the 💻 DEV HANDOFF contracts in Figma).
- **Tailwind CSS** for styling. Design tokens are exported from the Figma variable collections into the Tailwind theme (via CSS custom properties), keeping the **Mapping-collection semantic names**: e.g. `Text/body` → `text-body`, `Surface/raised` → `bg-surface-raised`, `Border/focus` → `ring-border-focus`, `Spacing/md` → `p-md`/`gap-md`, `Border radius/l` → `rounded-l`.
- Variant props in code mirror Figma variant properties 1:1 (`Variant=Primary` → `variant="primary"`, `Size=Medium` → `size="md"`).
- ⚠️ The exact Tailwind theme mapping is **not yet committed by engineering** — treat the token *names* as the contract, the utility-class spelling as provisional.

---

## Design tokens (how to read the "Key tokens" column)

Three variable collections, consumed top-down:

**Brand** (primitives: `blue/500`, `grey/150`, scales) → **Alias** (`Primary/500`, `Neutral/200`, `Spacing/md`, `Border radius/l`) → **Mapping** (semantics: `Text/body`, `Surface/raised`, `Border/focus`, `icons/default`, `Button/Primary/bg`).

**Code consumes Mapping (and Alias for spacing/radius) — never Brand primitives, never raw hex/px.**

Typography via shared text styles (`Heading/S`, `Body/M (Default)/Regular`, `Number/3XL`). Shadows via effect styles (`Shadow/SM…2XL`).

**State vocabulary (file-wide):** `Default · Hover · Active · Focused · Disabled` + `Invalid / Warning / Success` (validation) + `Open / Selected / Expanded / Checked` (where relevant).

---

## Component Inventory

Status legend: ⚡ = prototype-wired in Figma. **Code Connect: all components are "Not yet mapped"** — engineering will fill in real code paths; do not guess implementations.

| Component | Node-ID | Variant properties | Key tokens | Code Connect |
|---|---|---|---|---|
| Button ⚡ | 739:1216 | Variant(10: Primary/Secondary/Tertiary/Ghost/Danger±/Success±) · State(5) · Type(Icon + text, Icon only) · Size(S/M/L) + Label:text, Show icon left/right:bool, Icon left/right:swap | Button/Primary/bg, Border radius/m, Spacing/3·/4, icons/on-action | Not yet mapped |
| Link ⚡ | 1417:2976 | Weight(Regular/Bold) · Appearance(Default/Subtle/Inverse) · State(6 incl. Visited) · Icon(None/Trailing) + Label:text | Text/link, Spacing/xs | Not yet mapped |
| Icon Button/Close ⚡ | 1555:4595 | State(Default/Hover/Active) | icons/default, Surface/page | Not yet mapped |
| Form/Text Field ⚡ | 1761:788 | Appearance(Standard/Subtle) · Size(Default 44/Compact 36) · State(8) + label/message/icon/value props | Border/default→focus, Surface/normal, Text/placeholder, Border radius/s | Not yet mapped |
| Form/Text Area ⚡ | 1762:640 | Appearance(2) · State(8) + Resize handle:bool | same as Text Field | Not yet mapped |
| Form/Select Field ⚡ | 1763:725 | Type(Single/Multi) · State(6 incl. Open) | Border/default→focus, Surface/white | Not yet mapped |
| Form/Label | 1758:318 | Required:bool, Label text:text | Text/body, Text/error | Not yet mapped |
| Form/Message | 1758:340 | Type(Helper/Error/Warning/Success/Counter) + Message text:text | Text/secondary·error, Spacing/xs | Not yet mapped |
| Form/Checkbox Group | 1765:713 | State(Default/Invalid) + legend/message bools | Text/error, Spacing/sm | Not yet mapped |
| Form/Radio Group | 1765:856 | Orientation(V/H) · State(Default/Invalid/Disabled) | Surface/action, Text/error | Not yet mapped |
| Form/Toggle Field | 1765:895 | Size(Regular/Large) · Checked(2) + Show message:bool | Text/secondary, Spacing/xs | Not yet mapped |
| Form/Range ⚡ | 1762:658 | State(Default/Hover/Focused/Disabled) | Neutral/200 track, Surface/action fill | Not yet mapped |
| Form/Header | 1766:734 | Title/Description:text, Show description/required legend:bool | Text/heading·secondary·error | Not yet mapped |
| Form/Section Header | 1766:740 | Title/Description:text + bool | Text/heading·secondary | Not yet mapped |
| Form/Footer | 1766:777 | Align(Left/Right) + Show secondary:bool | Spacing/md·2xl | Not yet mapped |
| CheckBox ⚡ | 920:2629 | Checked(2) · State(Default/Hover/Focused) · Label(2) | Border/default, Border radius/m | Not yet mapped |
| Radio Button ⚡ | 904:1621 | Size(16/24/32) · Checked(2) · State(6 incl. Invalid) | Border/strong, Surface/page | Not yet mapped |
| Toggle ⚡ | 1240:199 | Size(Regular/Large) · State(4) · Checked(2) + Label:text | Surface/white, Spacing/sm | Not yet mapped |
| Dropdown / Selector ⚡ | 1177:36 | State(8: Default/Hover/Open/Open Hover/Focused/Selected/Disabled/Invalid) + Leading Icon:bool | Border/default, Text/placeholder, Border radius/s | Not yet mapped |
| Dropdown / List Item ⚡ | 1177:47 | State(5 incl. Selected Hover) | Text/body, Surface/white | Not yet mapped |
| Dropdown / List Panel | 1208:201 | — (container) | Surface/white, Primary/50, Border/default | Not yet mapped |
| Pill | 1269:162 | Size(sm/md/lg) · Variant(Neutral/info/Success/Warning/Critical) · Type(Text/Leading Icon/Trailing Icon) + Label:text, icon swaps | Surface/subtle, Text/body, Spacing/inset-sm | Not yet mapped |
| Tag ⚡ | 2035:53 | Label(3 baked) · State(Default/Hover) · Size(M/S) | information/50·700, Border radius/m | Not yet mapped |
| Tooltip | 1574:2345 | Placement(10) | Surface/inverse, Border radius/l | Not yet mapped |
| Toast | 1574:1896 | Tone(error/success/info/Warning) | Surface/inverse, Text/on-action, Border radius/l | Not yet mapped |
| Banner | 2390:404 | Tone(Info/Warning) | tone surfaces + text pairs | Not yet mapped |
| Tab Item ⚡ | 972:1730 | State(5) · Icon(2) | Text/body·action, Border/interactive, Spacing/md | Not yet mapped |
| Tab Bar/With Icon · /Without Icon | 972:2263 · 972:2280 | — (compose Tab Items) | Border/subtle·interactive | Not yet mapped |
| Pagination ⚡ (bar + Page Button + Navigator) | 1281:2332 · 1281:2166 · 1281:2191 | Truncation(4)/Pages/Selected · State(4)+Selected(2) · Direction(2)+State(5) | Surface/action, Text/action·inverse, Border radius/s | Not yet mapped |
| Loader · Loader/Inline ⚡ | 1312:1896 · 1349:574 | — · Type(2) | Surface/selected | Not yet mapped |
| Progress Bar | 1271:3101 | Appearance(6) · Size(sm/md/lg) | Success/150·600 (default tone) | Not yet mapped |
| Code Block | 1336:455 | Theme(Dark/Light) · Line Numbers(2) · Header(2) | Code Block/* family only | Not yet mapped |
| Card (base) | 1820:43 | Style(Outlined/Tinted/Elevated) | Surface/raised, Border/subtle, Spacing/2xl·lg, Border radius/l | Not yet mapped |
| Card/Header | 1820:2 | Title/Subtitle/Action props | Text/heading·secondary·action | Not yet mapped |
| Card/Metric | 1820:104 | Style(Tinted/Outlined) + 8 content props | Primary/50, Number/3XL, Spacing/2xl | Not yet mapped |
| Card/Notice | 1820:145 | Tone(Neutral/Information/Warning/Error) + text/action props | Surface/normal·information·warning·error-subtle | Not yet mapped |
| Card/Chart + Card/Legend Item | 1823:56 · 1823:52 | — | Primary/300·600, Number/3XL | Not yet mapped |
| Card/Locked | 1823:125 | Highlight(2) | Border/interactive, Neutral/100 | Not yet mapped |
| Card/Table | 1823:126 | — | Surface/normal, Text/link | Not yet mapped |
| Card/Page Preview | 1823:159 | Page title:text | Number/M, Warning/500 score bar | Not yet mapped |
| Card/Stat Overview | 1833:203 | Layout(Gauge/Progress) · Style(Tinted/Outlined) + content props | Primary/50, Number/3XL | Not yet mapped |
| Chart/Radial Gauge | 1832:129 | Tone(Success/Primary/Warning/Error) + Value/Label props | Neutral/100 track, tone/500 arc | Not yet mapped |
| Chart/Progress Bar | 1832:142 | Tone(4) + Show fill:bool | Neutral/100, tone/500 | Not yet mapped |
| Modal | 1807:437 | Size(Small 400/Medium 600/Large 800/X-Large 968/Mobile) · Appearance(Default/Warning/Danger) + Show footer:bool, Body text:text | Surface/raised, Border radius/l, Shadow/XL | Not yet mapped |
| Modal/Header | 1804:71 | Appearance(3) + Title:text, Show close/Keyline:bool | Text/heading, Spacing/lg, Border/subtle | Not yet mapped |
| Modal/Footer | 1804:111 | Layout(Default/With extra) + Show secondary/Keyline:bool | Button/Primary/bg, Spacing/lg | Not yet mapped |
| Modal/Blanket | 1804:46 | — (50% overlay) | Surface/inverse @50% | Not yet mapped |
| Slide-over panels | 2390:409 · 2390:424 | — (templates, 657px) | ⚠️ largely un-tokenized (see Gaps) | Not yet mapped |
| Table | 2390:215 | — (organism) | Surface/normal·hover, Border/subtle | Not yet mapped |
| Table / Row ⚡ | 2100:3684 | State(Default/Hover) | Surface/hover, Border/subtle, Spacing/2xl | Not yet mapped |
| Top Bar | 2390:35 | State(Default/Scanning) | Surface/page, Button/Primary/bg | Not yet mapped |
| Sidenav ⚡ (+ Menu Item, Menu Item Expanded) | 2028:1406 · 2028:1351 · 2028:1364 | State(Expanded/Collapsed) · State(Default/Hover/Active) | Border radius/m, Text/heading, Spacing/xs | Not yet mapped |
| Icon library | ✅ Icons page | 1,168 components, `Icon/Name/16·24·32`, consumed via instance-swap props | icons/default·action·disabled·on-action | Not yet mapped |

---

## Icon accessibility (decorative vs functional)

WebYes is an accessibility product — icons must be exemplary. Every one of the 1,168 `Icon/Name/Size` components falls into exactly one of these roles when implemented:

1. **Decorative (the default).** Icon sits next to visible text that carries the meaning — button icons, field icons, menu-item icons, Pill/Toast/Banner/Form-Message status icons. Code: `aria-hidden="true" focusable="false"`, never a tab stop, no title attribute.
2. **Functional (icon-only controls).** The icon IS the control — Icon Button/Close, `Type="Icon only"` Buttons, collapsed Sidenav items, Pagination arrows, Tag remove ✖. Code: the *control* gets `aria-label` matching the visible tooltip text (tooltip must appear on hover AND focus). The icon inside remains `aria-hidden`.
3. **Informative without text (avoid).** A status icon standing alone (e.g. a table status column with no label) needs `role="img"` + `aria-label` — but this pattern violates our "never color/icon alone" rule; prefer adding a visible text label (Pill) instead.

**Color & sizing rules:** recolor icons only via the `icons/*` tokens (`icons/default · action · disabled · error · warning · success · on-action`) — never raw hex. Meaningful icons keep ≥ 3:1 contrast against their background. Use the built 16/24/32 sizes; never freely rescale.

---

## Auto-layout & sizing conventions

- **Fields (Text Field/Area/Select/Groups):** vertical auto layout, gap `Spacing/xs` (4) between label/field/message; field container fills the component width (Fill); component width is Fixed 280 by default and safe to stretch.
- **Button:** horizontal auto layout, Hug×Hug; padding `Spacing/3`/`Spacing/4` (12/16), gap 6; heights S/M/L = 32/40/48.
- **Cards:** vertical auto layout, padding `Spacing/2xl` (24) all sides, gap `Spacing/lg` (16), Hug height × Fixed width; Card/Table collapses side padding to 0 so rows bleed full-width.
- **Modal:** vertical, zero padding on the shell (header/body/footer carry their own `Spacing/lg` padding); width Fixed per Size, height Hug (Mobile: Fixed 812, body grows).
- **Tabs/menu items/rows:** horizontal auto layout with token-bound padding; rows are Fill-width inside their parents.
- Anything documented as `absolute (w×h)` (Radio, CheckBox glyph, Loader, gauges, Range, Blanket) is intentionally fixed-size — do not add auto layout in code, replicate the fixed box.

---

## Rules of Engagement

1. **Resolve by node-id, never by eye.** Every pull starts from the node-id in this inventory (or the 📇 INVENTORY page in Figma) via the Figma MCP. Never freehand a component from a screenshot or memory.
2. **Semantic tokens only.** Use the token name (`Text/body`, `Border/focus`, `Spacing/md`) — never a hardcoded hex/px, and never a Brand primitive when a Mapping semantic exists. If a needed value has no token, flag it; don't invent one.
3. **No Code Connect = no invented code.** Every component is currently "Not yet mapped". Implement from the Figma structure + the 💻 DEV HANDOFF contract; explicitly flag `// TODO: Code Connect not yet mapped` rather than pretending a source file exists.
4. **Undocumented = ask.** If a variant, state or prop isn't listed here or visible in the Figma set, ask — do not extrapolate (e.g. don't invent a `Disabled` checkbox; it doesn't exist yet, see Gaps).
5. **States are CSS, not components.** `Default/Hover/Active/Focused` map to pseudo-classes (`:hover`, `:active`, `:focus-visible`); `Disabled` to the attribute; `Invalid` to `aria-invalid`. The Figma state variants are the visual spec, not separate DOM branches.
6. **Never pull from 🗄️ ARCHIVE** or anything named `🚫 DEPRECATED`. One truth per concept: Button = 739:1216, text input = Form/Text Field, modal = 1807:437.
7. **Check the Gap register before implementing.** Every Open Question below carries a status: 🔴 BLOCKED items must not be implemented until the owner resolves them; 🟡 CAVEAT items may proceed exactly as their instruction says — no further improvisation; ✅ RESOLVED-BY-RULE items are closed by a standing rule in this doc.

---

## Do's and Don'ts

**✅ Do:** `<Button variant="danger" size="md">Delete page</Button>` — resolved from node 739:1216; Danger variant exists; label is a verb.
**❌ Don't:** style a Primary button red with `bg-[#da1e28]` because the mock "looks red" — that's a hardcoded hex AND a fake variant. Use `variant="danger"`, which consumes `Button/Danger/bg`.

**✅ Do:** build a form field as Label + control + Message where the Error message *replaces* the helper in the same slot (Form/Text Field, State=Invalid → `aria-invalid` + `Form/Message Type=Error`).
**❌ Don't:** stack a red helper line *under* the grey helper, or colour the label red — no such state exists in the set.

**✅ Do:** put a dashboard KPI in `Card/Stat Overview (Layout=Gauge, Style=Tinted)` with the gauge tone from `Chart/Radial Gauge`.
**❌ Don't:** tint every card on the page Primary/50 — Tinted is reserved for the one–two hero metrics (see the Do/Don't board on the L - Card page).

---

## Open Questions / Gaps — with resolution path

**Protocol:** each item has a status and an explicit instruction for devs/AI. Resolution flow: comment on the source page → owner (Lukhman) decides → Figma is updated → this doc is re-extracted → status flipped and version bumped.

🔴 BLOCKED = do not implement the flagged thing at all. 🟡 CAVEAT = implement, but only as instructed. ✅ RESOLVED-BY-RULE = no action needed.

1. 🟡 CAVEAT — **Modal set has a stray 14th variant** (`Appearance=Default(slot)` with a `body` SLOT prop; the old draft appears merged in). → Implement Modal using only the 13 documented variants; never reference `Default(slot)`. Owner: delete or rename it in Figma.
2. 🔴 BLOCKED (those two sets only) — **Sidenav duplicates:** `Menu Item Expanded — Overview` and `— Overview 2` are near-identical with non-standard state values (`Submenu`, `Variant2`). → Implement Sidenav, Menu Item and Menu Item Expanded normally; do NOT implement the two Overview sets until the owner merges them.
3. ✅ RESOLVED-BY-RULE — **`Figma parts / Navigator`** (Pagination internal, 1247:1316) uses lowercase states + `isDisabled`. → Internal-only: never implement it directly; consume the Pagination bar. Cosmetic normalization pending in Figma.
4. 🟡 CAVEAT — **Loader/Inline** Type values are `Default` / `r`. → Implement `Type=Default` only; the `r` variant is off-limits until the owner renames it.
5. 🟡 CAVEAT — **Pagination bar** `Selected` values are data samples (First/Last/5/16/10/12). → In code, model as `currentPage: number` + `totalPages`; take visuals from Page Button / Navigator states. The Figma values are demo data, not an enum.
6. 🟡 CAVEAT — **Tag** bakes labels as variants (`Label=Content/Design/Dev`) and lacks Focused/Disabled despite being interactive. → In code, `label` is a string prop (not an enum), and DO add `:focus-visible` + disabled treatment per the dev accessibility spec — an approved divergence; note it in the PR. Owner: fix the Figma set.
7. 🟡 CAVEAT — **Casing drift in older sets:** Toast tones (`error` vs `Warning`), Progress Bar appearances (lowercase), Pill `info`. → Code uses lowercase values everywhere (`tone="warning"`); map Figma variant values case-insensitively. Owner: align Figma casing.
8. 🔴 BLOCKED as reusable components — **Slide-over panels** are componentized product screens with largely un-tokenized internals. → Use them as layout reference only; build actual slide-overs from Modal/Blanket + tokens + the dev a11y dialog contract. Owner: tokenize or demote to templates.
9. 🔴 BLOCKED — **CheckBox has no Disabled or Invalid variant** (validation lives at group level). → Do not invent a disabled checkbox; if a flow needs one, escalate to the owner before implementing.
10. 🟡 CAVEAT — **Progress Bar tones:** only default/success token bindings were verified. → Implement `default` and `success` freely; verify token bindings in Figma (or ask) before shipping the other 4 appearances.
11. 🔴 BLOCKED — **File uploader does not exist yet** (page is WIP; definition of done is posted there). → Do not improvise an uploader; wait for the component or request it from the owner.
12. 🟡 CAVEAT — **Tailwind theme mapping unconfirmed.** → Token names are the contract; write code against them, but confirm utility-class spelling with engineering before merging theme-level code.

---

## Feedback

If you hit a component that's ambiguous, missing, or behaves differently than documented here, don't guess and don't silently work around it — flag it back to the owner (Lukhman) so it gets added to the Gap register above and the source stays trustworthy for the next person.
