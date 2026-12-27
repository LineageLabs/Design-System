# Changelog

All notable changes to this design system are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/). Versions use calendar-based numbering (`YYYY.MM.patch`).

---

## [2026.12.4] — 2026-12-27

### Added
- **Text contrast floor (`DESIGN-SYSTEM.md` §3 "Text contrast").** 4.5:1 for text in both modes (3:1 for large text), 3:1 for focus rings, measured on the surface the text sits on. Also: navy text is light-mode only, no opacity-dimmed text, focus is an outline rather than a box-shadow. Came out of the way.space dark-mode audit (LineageLabs/way-space#584), which found the gaps below in shipped UI.
- **Accent ink tokens `--brand-ink-{lavender,green,yellow,coral,blue}`** in `tokens/colors.css` (`:root` and `.dark`), with `--color-brand-ink-*` in the `@theme inline` block and an `ink:` section in `tokens/brand-colors.yaml`. Each is `color-mix(in srgb, var(--brand-offset-X) N%, var(--foreground))` (lavender 60, green 45, yellow 45, coral 50, blue 60) and is the token for text in an offset accent. Raw green and yellow read 1.7:1 as text on a white card.

### Changed
- **Light `--muted-foreground`: `oklch(0.551 0.027 264.364)` → `oklch(0.48 0.027 264.364)`.** shadcn Gray's value reads 3.84:1 on the sand `--background`; the new one reads 5.2:1 (6.5:1 on a card). Dark is unchanged.
- **Light `--ring` and `--sidebar-ring`: `oklch(0.707 0.022 261.325)` → `oklch(0.551 0.027 264.364)`.** The old ring read 2.1:1 on the sand base, under the 3:1 a focus indicator needs.
- **Demo pages follow the tokens.** The light blocks of `index.html`, `example-landing.html`, `example-mobile.html` and `example-reviews.html` take the new `--muted-foreground` and `--ring`; the §4 Gray theme table lists `--muted-foreground` and the new light `--ring`.
- **"When NOT to Use" (§3 and `brand-colors.yaml`)** adds: text in a raw offset accent.

---

## [2026.12.3] — 2026-12-04

### Changed
- **Code font is JetBrains Mono, Nerd Font first.** The Code row of `DESIGN-SYSTEM.md` §2 changes from `"Geist Mono", "SF Mono", "Fira Code", Consolas, monospace` to `"JetBrainsMono Nerd Font", "JetBrains Mono", ui-monospace, SFMono-Regular, Consolas, monospace`, and the separate "Blueprint mono" row is folded into it. Geist Mono was documented and never shipped. The Nerd Font build is used where a visitor has it installed; everyone else gets the self-hosted JetBrains Mono, which has the same letters. `components/blueprint.css` (`.mono-label`, `.mono-code`, `.hex-plus`), `components/shadcn-customizations.yaml`, `index.html` and `example-mobile.html` use the new stack.
- **`fonts/fonts-mono.css` replaces `fonts/fonts-blueprint.css` as the home of the JetBrains Mono declarations.** The old file stays and imports the new one, so existing imports keep working. §2 Installation, §2 Rule 5, `fonts/README.md` and `CLAUDE.md` now say to import it when an app renders code or uses the blueprint module.

### Added
- **`code, pre, kbd, samp` rule in `components/components.css`.** The specification's CSS setup had this rule; the shared stylesheet did not, so apps got their framework's default monospace.
- **Decision 010 (`docs/DECISIONS.md`)**: system font for body text; JetBrains Mono, Nerd Font first, for code.

### Fixed
- **Body text no longer names Geist Sans.** `components/components.css` set `'Geist Sans', system-ui, …` on `body`, against the system-font rule in §2; the stack now starts at `system-ui`. `index.html` and the example pages already did.

---

## [2026.12.2] — 2026-12-04

### Fixed
- **Every changelog entry has its own version again.** Two numbers were each used twice, because two branches picked the same "next patch" before merging. Renumbered in date order: `2026.09.0` (2026-09-26, avatar standing ring) → `2026.09.1`; `2026.09.1` (2026-09-30, toasts) → `2026.09.2`; `2026.10.1` (2026-10-13, entity shapes) → `2026.10.2`; `2026.10.2` (2026-10-15, embeddable badges) → `2026.10.3`. No tag, release, commit message or document referred to any of the four. The `2024.02.0`–`2024.02.5` entries (a year typo for 2026) and the skipped `2026.02.16` are left as they are: they are unique and the Changelog Rule in `CLAUDE.md` uses that range as its example.
- **Changelog Rule (`CLAUDE.md`) says what to do when branches collide.** New step 6: a version is used once, so re-check the number against `main` before merging and take the next free one.

---

## [2026.12.1] — 2026-12-04

### Fixed
- **One Cardinal Rules list, not two.** `DESIGN-SYSTEM.md` §1 listed eight rules and `CLAUDE.md` ten, in different orders, so "rule 8" meant "Shape says what it is" in one file and "Minimal color by default" in the other. §1 now carries the same ten rules in the same order as `CLAUDE.md` (it gains "Minimal color by default" and "Prevent mobile overflow", which were already binding via `CLAUDE.md`, §3 and §8). No rule changes meaning. Old → new numbers in `DESIGN-SYSTEM.md` §1: 1+2 → 2, 3 → 5, 4 → 6, 5 → 7, 6 → 3, 7 → 4, 8 → 10. Changelog entries below that cite a Cardinal Rule number use the numbering of their day.
- **"Never edit shadcn source" now says where our own primitives are edited.** The rule (Cardinal Rule 7, and rule 1 in `components/shadcn-customizations.yaml`) read as forbidding any edit inside `components/ui/`, while this repo ships customised primitives in exactly that folder. Reworded: apps never edit their vendored copy or a CLI-installed component; this repo's `components/ui/` is the one place the primitives change.
- **Decision log caught up (`docs/DECISIONS.md`).** 001 gains an amendment noting the base color is Gray with the Maia style, not the original Neutral theme. 002 gains an amendment pointing at the current palette in `tokens/brand-colors.yaml` in place of the original hex values. 003 no longer cites "rule 8" for the color-is-not-enough rule; it points at §11. 004 drops the note that 003 was "claimed by the open PR (#9)". 005 says its Rule 5 / Rule 6 are the §2 typography rules.
- **Changelog order.** The `2026-10-13` and `2026-09-26` entries sat below older ones; both are moved so dates descend.

---

## [2026.12.0] — 2026-12-02

### Removed
- **The discontinued sibling product brand.** way.space is now the only product this design system serves, so every trace of the retired sibling brand is gone:
  - `index.html`: the retired wordmark's Logo subsection (light, dark and size demos) is deleted. Its description, its animated-reveal demo and the wordmark spec table now belong to the **Way\*Space** wordmark, so nothing the Way\*Space wordmark depends on was lost. The site header and the Animations "Logo Reveal" demo show Way\*Space.
  - Logo assets: the dark and light wordmark PNGs and the square social-profile lockups (1024×1024 masters and 512×512 copies) are deleted from `assets/logos/`.
  - `assets/logos/README.md`, `DESIGN-SYSTEM.md` (§Logo Animation, §10): the "Square Social Lockup" and "Full wordmark lockup (PNG)" sections and their file rows are removed (the full-lockup PNGs were documented but never shipped).

### Changed
- **The Way mark and the Way\*Space wordmark stand on their own.** `index.html`, `DESIGN-SYSTEM.md`, `assets/logos/README.md` and the `way-mark.svg` comment describe the Way mark as the Way\*Space symbol and specify the wordmark directly (Poppins 700, `-0.07em`, plain text, navy on light / near-white on dark) instead of by reference to a sibling.
- **Module docs name way.space alone.** `components/README.md`, `components/blueprint.css`, `fonts/fonts-blueprint.css` and `docs/DECISIONS.md` no longer contrast way.space with a second app.
- **Changelog history.** Past entries no longer name the retired brand; they say "the product wordmark" / "the product badge". One bullet that only recorded the never-shipped lockup PNGs was dropped.

---

## [2026.11.0] — 2026-11-20

### Added
- **Profile Card (`DESIGN-SYSTEM.md` §6, new subsection).** One person in a directory grid: a 56px band whose color encodes standing only (green verified human, blue proven builder, neutral otherwise; the offset accent mixed 38% into the raised surface so it adapts in dark mode), a status pill top right that repeats the band in words, the circular avatar overlapping the band, name / mono handle / short line / two-line bio, up to three "Known for" rows, and one stretched link with no nested interactive elements. No stars, scores or rank on the card. Origin: way.space `BuilderCard` (LineageLabs/way-space#970).
- **Invitation Tile (§6).** A dashed-outline last cell that invites the reader to join the grid; one per grid, never a filled card.
- **View Switch (§6).** A segmented pill of plain links with `aria-current="page"` when the view lives in the URL; `role="tablist"` only for in-place panels.
- **Directory List, A–Z (§6).** Surname-first groups, a letter jump strip with inert pills for empty letters, Lora letter headings over a 2px rule, dotted-leader rows with a fixed shrink order (the name never truncates), two CSS columns from `md`, never paginated. Origin: way.space `BuilderPhoneBook`.
- **Explainer Popover (§6).** A 20px ⓘ button opening a native `popover="auto"` with the label and one plain-language sentence; closes on scroll and resize; distinct from `Tooltip`. Origin: way.space `FacetHint` (LineageLabs/way-space#463).
- **Pagination (§6).** A link-only pill pager with a fixed-width page window, `rel="prev"`/`rel="next"`, and the page in the URL. Origin: way.space `Pagination`.
- **Faceted list layout (§8 Layout Patterns).** Sticky 16rem filter aside on the grid item itself, internal scroll for tall filter lists, a "Filters (n)" disclosure above the results below `lg` (not a `Sheet`), all state in the URL.
- **Headline punctuation (§2, new subsection).** A full stop on a sentence-headline, never on a label; labels are sentence case, never raw slugs. A way.space rule since LineageLabs/way-space#141, now shared.
- **Decision 009 (`docs/DECISIONS.md`)**: a directory card's color encodes standing only, and list state lives in the URL.

### Changed
- **§2 Rule 1 gains one exception.** A person's name on a profile card, and the letter headings of an A–Z directory list, are set in Lora while staying `h3` / `h2`. Tool, product and section card titles stay Poppins.
## [2026.10.3] — 2026-10-15

### Added
- **Embeddable Badges (`DESIGN-SYSTEM.md` §10, new subsection).** Two badges, one per host:
  - the **README badge**: a 20px shields-style twin with the Way mark + `way.space`; light/dark via `<picture>`.
  - the **website card**: a 54px Product Hunt-style card with the Way mark in a disc, a `LISTED ON` eyebrow over the Way\*Space wordmark, a hairline divider and the grade in a small chip. Light (white), paper (`#E8E5DE`) and dark (navy) themes, chosen by the embedder.

  Rules: say "listed", never "featured" or any endorsement word; grade colors follow the OG mapping (A green · B blue · C yellow · D coral); a failed lookup never claims a state; no web fonts (the card's text is pre-outlined Poppins); links carry `utm_source=badge` plus a per-host `utm_medium` and `utm_campaign`. Badges come with claiming a tool: their snippets live on a maintainer-only page, never on a public one.
- **Reference renders in `assets/badges/`** (`readme-*.svg`, `card-*.svg`), shown in a new "Embeddable badges" demo at the end of the `index.html` Logo section. §12 File Map lists the folder.
- **Decision 008 (`docs/DECISIONS.md`)**: badges say "listed", never "featured"; one badge per host. Originated in way.space (LineageLabs/way-space#943, LineageLabs/way-space#944, LineageLabs/way-space#945).

---

## [2026.10.2] — 2026-10-13

### Added
- **Entity Shapes (`DESIGN-SYSTEM.md` §11, new subsection; new Cardinal Rule 8).** The frame's shape says what it holds: software (tools, apps, frameworks, products) sits in a rounded-square logo tile; participants (people, builders **and organizations**) are always circles (`.img-avatar`). Fallbacks keep the shape (in-tile dot vs. initials in the circle). Unframed Simple Icons glyphs and our own marks are exempt. The §11 Border-radius table gains a software-logo row, and the Avatar row now reads "person or organization". `index.html` gains an "Entity Shapes" demo (6b) next to Avatar / Thumbnail; `CLAUDE.md` gains Cardinal Rule 10, and `components/shadcn-customizations.yaml` scopes `Avatar: rounded-full` to participants. Logged as Decision 007. Originated in way.space (LineageLabs/way-space#915).

---

## [2026.10.1] — 2026-10-06

### Added
- **Fact Pill Row, a page-header pattern (`DESIGN-SYSTEM.md` §6, new subsection).** A detail page's headline facts (score, vote tally, canonical links) are one `flex-wrap` row of pills sharing a fixed-height shell (`h-11 rounded-full bg-card ring-1 ring-foreground/10`) and a 32px decorative icon slot, so they are pixel-equal. An action that edits a fact (vote toggles with `aria-pressed`) sits inside that fact's pill after a hairline divider, and only for people allowed to act. Link pills are ordered website-first for hosted products and repo-first for code. Labels use `min-w-0 truncate`, so nothing overflows at 320px. Origin: way.space `HeroPill` (#591/#592).
- **Third-Party Logo Tile (`DESIGN-SYSTEM.md` §11, new subsection).** Every third-party logo sits in one tile:
  - always light in both themes, via `var(--brand-highlight-light)`, never a literal `#fff`
  - `ring-1 ring-foreground/10`, about 12% padding
  - `object-contain`, never `object-cover`
  - radius scaled to size, and a fixed 32 / 40 / 56–64 / 80–96px scale
  - an in-tile fallback dot
  - not-live tools dim the mark, not the tile
  - alt text rules: `"{Name} logo"` standalone, `alt=""` next to the name.

  Origin: way.space `ToolLogo` (#458).
- **Decision 006 (`docs/DECISIONS.md`)**: header facts render as one equal-height pill row; third-party logos are always tiled.
## [2026.10.0] — 2026-10-06

### Added
- **Self-hosted web fonts (`fonts/`).** Lora (upright + italic, variable 400–700), Poppins (300/600/700/800) and JetBrains Mono (variable, for the blueprint module) ship as `latin` + `latin-ext` woff2 files with their OFL licences, declared in `fonts/fonts.css` (core) and `fonts/fonts-blueprint.css` (optional, with `components/blueprint.css`). `fonts/README.md` carries provenance (the woff2 instances Google Fonts serves — Lora v37, Poppins v24, JetBrains Mono v24), the subset choice and the refresh recipe. New **§2 Rule 6 — Fonts Are Self-Hosted**: never a `fonts.googleapis.com` / `fonts.gstatic.com` `<link>` or `preconnect`. A Google Fonts load sends every visitor's IP and user agent to Google before any consent (LG München I, 3 O 17493/20) and, with per-site cache partitioning, buys nothing back. Installation snippet, Rule 5, `CLAUDE.md` step 4 and config table, `index.html` and the three example pages all switch to the local stylesheet. Logged as Decision 004. Originated in way.space #847.

### Changed
- **Lora italic is back — as display emphasis only.** The `[2026.02.x]` "Lora is never italic" rule is replaced by §2 "Lora italic": a display headline (`.h0` / `h1`) stays upright, but a word or two inside it may be `<em>` set in the **real Lora italic face** that `fonts/fonts.css` now ships — never a synthetic slant, never a whole headline, never on Poppins `h2`–`h4`. This is the house style way.space already uses in hero headlines ("Agent tools you can *actually trust.*"); until now it loaded only upright Lora and let the browser skew it. `components/components.css` gains an explicit `.h0 em, h1 em { font-style: italic }`; the h1 comment, Font Stack table, `CLAUDE.md` Cardinal Rule 3 and config table are updated.

---

## [2026.09.2] — 2026-09-30

### Added
- **Toast (Action Feedback) convention (`DESIGN-SYSTEM.md` §6, new subsection).** The rule is that results of an action float and standing conditions stay inline. It covers: viewport anchor (bottom-right; full-width with the 16px gutter on a phone); content (verb plus the affected item in bold); Undo for any action with an inverse, bound at creation because the toast outlives the page; timing (success 5s, warning/Undo 8s, errors sticky until dismissed, paused on hover/focus); a stack cap of 4 that never drops a sticky error; a11y (two always-rendered live regions, `role="alert"` for errors and polite `role="status"` for the rest, Dismiss button, Escape, focus never dropped to `<body>`); reduced motion; card style with offset-accent status icons; and a `pointer-events: none` container with interactive toasts. Origin: way.space #761 (`AdminToaster.svelte`).
- **Decision 004 (`docs/DECISIONS.md`)**: action results float as toasts; standing conditions stay inline.

---

## [2026.09.1] — 2026-09-26

### Added
- **Avatar standing ring.** New `.img-avatar-ring-{proven|curated|member}` pattern in `DESIGN-SYSTEM.md` §11 — a two-stop `box-shadow` ring around `.img-avatar` (2px `--card` gap, then a 2px ring) marking a person's standing: proven (`--brand-offset-green`), curated (`--brand-offset-lavender`), or member (1px `color-mix(in srgb, var(--foreground) 10%, transparent)` hairline). No new color tokens — reuses the existing adaptive brand-offset set. Requires a `title`/`sr-only` label and a visible badge alongside the ring; color is never the only carrier of standing. Originated in way.space's `BuilderAvatar` component (builders redesign, 2026-09-26). Logged as Decision 003 in `docs/DECISIONS.md`.

---

## [2026.09.0] — 2026-09-03

### Changed
- **Icon library is now Lucide; Hugeicons is retired.** [Lucide](https://lucide.dev/) replaces Hugeicons as the default icon set across the system — `lucide-react` (React) / `@lucide/svelte` (Svelte). It is the set **shadcn/ui already ships with**, so an icon pulled in by a shadcn component and one added by hand are now the same family at the same weight, instead of two icon dependencies drawn to different rules. Updated in `DESIGN-SYSTEM.md` (§1 stack table, Framework Variants, Theme Configuration, Cardinal Rule 7, §9 Icons), `CLAUDE.md` (config table, Cardinal Rule 4, install block), `components/shadcn-customizations.yaml`, `components/README.md`, `tokens/colors.css` (`iconLibrary=` stamp), `index.html`, and `example-mobile.html`. The old "fallback to Lucide only if unavailable" escape hatch is gone — there is nothing to fall back from.
- **Stroke weight collapses to a single value: Lucide's default `2`.** §9 Rule 6's per-context ladder (`1.5` inline, `1.75` emphasized, `2` quick-action tile, `2.5` FAB) was calibrated to Hugeicons' lighter `1.5` default and does not transfer: applied to Lucide it yields a set rendering at two weights, which reads as an accident rather than emphasis. Vary `size` per context and leave `strokeWidth` alone; a heavier weight is now an explicit one-off design decision, never a per-context default. Default Stroke in the §9 table moves `1.5` → `2`.

### Added
- **Simple Icons for brand marks (§9, new subsection).** Lucide deliberately carries no third-party logos, so [Simple Icons](https://simpleicons.org/) (`simple-icons`) is now the documented source for brand/vendor marks — GitHub, X, Bluesky, and the like — and only for glyphs that genuinely are somebody's brand; anything generic stays a Lucide icon. The package ships path data rather than components, so the section prescribes wrapping it once per app (way.space: `BrandIcon.svelte`) instead of inlining `<path d>` per call site, with `fill="currentColor"` for theme adaptation. Includes the accessibility rule the way.space review surfaced: a mark inside an already-labelled link is decorative (`aria-hidden`, no `role`); only a standalone mark takes `role="img"` **plus** a `<title>` — never `role="img"` and `aria-hidden` together.
- **Svelte icon guidance (§9).** Import per icon (`@lucide/svelte/icons/<kebab-name>`), never the barrel — ~1,900 icons otherwise enter the module graph. And a note that Svelte Lucide icons are *components*, not path data: an icon carried as data (a nav model, a `kind → icon` map) needs a capitalised binding (`{@const Icon = item.icon}`, or a `$derived`) before it renders, which also makes any module holding such a map Svelte-importing.

---

## [2026.07.1] — 2026-07-11

### Added
- **The Way mark — new shared brand symbol.** A single flat mark (three `currentColor` strokes — an X crossing plus a descender — topped by one offset-blue point) that serves as the shared symbol for the product wordmarks, **Way\*Space** included, and stands in for the `*` in them. Vectored from the "Junction" concept. New SVG assets: `assets/logos/svg/way-mark.svg` (navy strokes `#0E1233` + blue point `#006CDB`, light surface), `assets/logos/svg/way-mark-dark.svg` (near-white strokes `#FAFAFA` + blue point `#2886E6`), and `assets/logos/svg/way-mark-mono.svg` (`currentColor` strokes + point). Geometry: `viewBox 0 0 100 100`, `stroke-width 12`, `stroke-linecap butt`, point `r 8.5`.
- **`.way-mark` inline component (index.html).** New CSS (`.way-mark` at `0.92em` square, plus `.way-mark-dot`, `.dark`/`.logo-badge-dark` point overrides, and `--onnavy` / `--mono` showcase modifiers) that embeds the mark inline in the wordmarks — strokes inherit the text color, the point stays brand offset blue per mode. Inside the wordmark the mark is raised (`transform: translateY(-0.16em)`) and pulled tighter to the words (`margin: 0 -0.05em`) via a badge-scoped rule (`.logo-badge .way-mark`, `.logo-badge-dark .way-mark`), so the standalone symbol/scale demos keep their own centering.
- **Way\*Space wordmark.** New sibling wordmark for `way.space` in the index.html Logo section (light + dark, three sizes each), reusing the same Way mark and Poppins 700 / `-0.07em` treatment as the existing product wordmark.
- **Way mark showcase + scales in index.html.** New "The Way mark" subsection with four symbol tiles (Brand · light/dark, Monotone · navy/light) and a favicon-safe scale row (64 / 32 / 24 / 16px).
- **Way mark favicon (solid circle).** New `assets/logos/svg/way-mark-favicon.svg` — the mark reversed out of a solid navy disc (`#0E1233`, near-white strokes `#FAFAFA`, offset-blue point `#2886E6`), mark filling ~65% of the disc (`scale 0.96`) so it reads at 16px. Rasterized to `assets/logos/icons/favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png` (180), `icon-192.png`, `icon-512.png`, plus a 512 master in `assets/logos/png/512/way-mark-favicon.png`. Wired into `index.html`'s `<head>` (`rel="icon"` SVG + PNG fallbacks + `apple-touch-icon`) and showcased in a new "Favicon" block in the Logo section (64 / 32 / 16 on light and dark, with the `<link>` snippet). Documented in `DESIGN-SYSTEM.md` §10 and `assets/logos/README.md`.

### Changed
- **The product wordmark now uses the Way mark in place of the text `*`.** All 10 wordmark instances in `index.html` (including the site header and the animated/scroll-reveal demos) now embed the inline mark SVG instead of a `<span class="logo-badge-asterisk">*</span>`. The now-unused `.logo-badge-asterisk` color rules were removed.
- **Corrected the wordmark spec table (index.html).** Retitled to cover the Way\*Space wordmark too, and fixed stale rows: removed the border / `9999px` pill / `Poppins 600` / `-0.08em` and the obsolete "asterisk color-cycling" post-reveal; now documents Poppins 700 / `-0.07em`, the mark point tokens (`--brand-offset-blue-light` / `-dark`), inline mark size (`0.92em`), and "no post-reveal".
- **Logo docs rewritten around the shared mark.** `DESIGN-SYSTEM.md` (§Logo Animation, §10 Assets & Logos) and `assets/logos/README.md` now lead with "The Way mark", describe the asterisk-as-mark wordmarks and Way\*Space, list the new SVG/PNG files, and update the usage rules (new "Mark intact" rule for the Way-mark wordmarks; the green `*` rule now scoped to Lineage\*Labs).

---

## [2026.07.0] — 2026-07-11

### Added
- **Square social-profile logos (removed in 2026.12.0).** Added 1:1 three-line lockup PNGs of the product wordmark for social media avatars (1024×1024 masters, with 512×512 copies in `assets/logos/png/512/`). The wordmark stacks across three lines, set in Poppins 700 with `-0.07em` tracking. The `*` sits on its own centered line as a pivot, enlarged ~1.5×, in brand offset blue (`#006CDB` light / `#2886E6` dark). Dark variant: navy `#0E1233` background, near-white `#FAFAFA` text. Light variant: sand `#E8E5DE` background, navy `#0E1233` text. Documented in `assets/logos/README.md`.

---

## [2026.06.0] — 2026-06-22

### Added
- **`StepProgress` — segmented step progress bar.** New `components/ui/step-progress/` component for multi-step user flows (wizards, onboarding, checkout): one `rounded-full` segment per step filled up to the current step, an optional `Step N of M` caption, and optional phase-group labels beneath. Neutral-only (`--foreground` / `--foreground/15`) per the minimal-color philosophy; `role="progressbar"` with full `aria-value*`. Exports a pure `stepProgressState({ current, total, groups })` helper for testing/derivation. Documented in `DESIGN-SYSTEM.md` §6.

---

## [2026.05.0] — 2026-05-06

### Added
- **Lineage Labs and product-wordmark PNG logos.** Added `assets/logos/lineage-labs.png` and `assets/logos/lineage-logo.png`, plus a dark and a light product-wordmark PNG (removed in 2026.12.0), for use in contexts where SVG is not supported.

---

## [2026.04.0] — 2026-04-25

### Changed
- **Brand wordmark: lowercase `w` → capital `W`.** Updated visible logo text in `index.html`, spec headings in `DESIGN-SYSTEM.md`, and HTML/CSS examples in `assets/logos/README.md`. Capital `W` is the new canonical spelling. Historical changelog entries are left untouched as point-in-time records.

---

## [2026.03.39] — 2026-03-09

### Changed
- **Product badge: removed border/outline.** `.logo-badge` and `.logo-badge-dark` no longer have `border`, `padding`, or `border-radius`. The logo is now plain text.
- **Product-badge asterisk color: green → blue.** `*` now uses `--brand-offset-blue-light` (`#006CDB`) in light mode and `--brand-offset-blue-dark` (`#2886E6`) in dark mode. Previously used `--brand-offset-green`.

### Removed
- **Product-badge asterisk color cycling animation.** The `startAsteriskCycle()` GSAP function and `badgeCycles` Map have been removed from `index.html`. The `*` is now static blue — no post-reveal animation. Updated `assets/logos/README.md` and `DESIGN-SYSTEM.md`.

---

## [2026.03.38] — 2026-03-09

### Changed
- **Product logo badge: `font-weight` 600 → 700, `letter-spacing` -0.08em → -0.07em, `line-height` 22px → 1.5.** Updated `.logo-badge` and `.logo-badge-dark` in `index.html`, spec table in `DESIGN-SYSTEM.md`, CSS snippets and spec table in `assets/logos/README.md`.

### Fixed
- **Stale `#F0F0F0` hex references in `assets/logos/README.md`.** Updated to `#FAFAFA` to match current `--brand-highlight-light` value (changed in [2026.03.36]).

---

## [2026.03.37] — 2026-03-09

### Added
- **`.maia-btn-default` button variant.** New default button using frosted `--brand-highlight-light` surface — 50% opacity in light mode, 10% in dark mode. Hover bumps to 65% / 18%. Text uses `--foreground`. Intended as the standard button choice unless context calls for a specific variant. Added to `index.html` (CSS + demo), `components/shadcn-customizations.yaml`, and `DESIGN-SYSTEM.md` style overrides table.

---

## [2026.03.36] — 2026-03-09

### Changed
- **`--brand-highlight-light`** `#F0F0F0` → `#FAFAFA`. Updated in `tokens/colors.css`, `tokens/brand-colors.yaml`, `DESIGN-SYSTEM.md`, `index.html`, `example-mobile.html`, `example-pitchdeck.html`.

### Removed
- **`--brand-highlight-blue` (`#4751B0`).** Token removed entirely. All 60+ references across `index.html`, `example-mobile.html`, `example-pitchdeck.html`, `example-landing.html`, `example-reviews.html` migrated to `var(--brand-offset-blue)`. Removed from `tokens/colors.css`, `tokens/brand-colors.yaml`, `DESIGN-SYSTEM.md`, and Tailwind `@theme` mapping.

### Added
- **`.h0-alt` and `.h1-alt` CSS classes.** Poppins Light (300) alternates for display and page-title headings. Same sizing as `.h0` / `h1` but with a lighter, sans-serif personality. Added to `index.html` (CSS + typography demo), `DESIGN-SYSTEM.md` (Font Stack table, CSS Setup, Installation snippet), and `CLAUDE.md` (Google Fonts weight list). Poppins 300 weight added to Google Fonts link.

---

## [2026.03.35] — 2026-03-09

### Removed
- **`--brand-surface-grey-light`, `--brand-surface-grey-dark`, `--brand-surface-grey`.** Grey surface tokens removed from `tokens/colors.css`, `tokens/brand-colors.yaml`, `DESIGN-SYSTEM.md`, `index.html`, and `example-mobile.html`.
- **`--brand-surface-blue`.** Blue surface token removed from all files. The `--brand-highlight-blue` token (`#4751B0`) remains for accent use.

### Changed
- **`--brand-surface-light`** `#F0F0F0` → `#E8E5DE`. Updated across all token files, docs, and demo pages.
- **`--brand-offset-coral-light`** `#F0936B` → `#FF7236`. Updated in `tokens/colors.css`, `tokens/brand-colors.yaml`, `DESIGN-SYSTEM.md`, `index.html`, `example-mobile.html`.
- **`--brand-offset-coral-dark`** `#E99F80` → `#FF814C`. Updated in same files.
- **`--brand-offset-yellow`** `#FFD27D` → `#F8BC4D`. Updated in all files.
- **`--brand-offset-lavender-light`** `#A6A1E2` → `#7267E2`. Updated in all files including `example-pitchdeck.html`.
- **`--background` now uses brand surfaces.** Light mode: `#FAFAFA` → `#E8E5DE` (= `--brand-surface-light`). Dark mode: `oklch(0.13 0.028 261.692)` → `#0E1233` (= `--brand-surface-dark`). Applied in `tokens/colors.css`, `index.html`, `example-mobile.html`, and `DESIGN-SYSTEM.md`.

### Added
- **`--brand-offset-blue-light`** `#006CDB` — new blue offset primitive.
- **`--brand-offset-blue-dark`** `#2886E6` — new blue offset primitive.
- **`--brand-offset-blue`** — new adaptive semantic token, switches between light/dark primitives. Added to `tokens/colors.css`, `tokens/brand-colors.yaml`, `DESIGN-SYSTEM.md`, `index.html`, `example-mobile.html`.

---

## [2026.03.34] — 2026-03-04

### Added
- **Svelte framework guidance.** `DESIGN-SYSTEM.md` Section 1 now includes a "Framework Variants" table mapping React vs. Svelte installs for UI components (`shadcn-svelte`) and icons (`@hugeicons/svelte`). Section 9 (Icons) adds a "Svelte Projects" subsection with install/import snippets. `CLAUDE.md` "Starting a New Project" code block adds inline `⚠ Svelte:` callouts for both the shadcn-svelte CLI and the icon package swap.

---

## [2026.03.33] — 2026-03-03

### Fixed
- **Lineage\*Labs logo asterisk green — correct primitive per surface context.** Three bugs corrected in `index.html`:
  - `.logo-badge-dark .logo-badge-asterisk` was sharing a rule with `.logo-badge` and using adaptive `var(--brand-offset-green)`, which in light mode resolved to `#A0D246` (the dark, saturated green) on a `#0E1233` navy background. Separated into its own rule using `var(--brand-offset-green-dark)` (always `#D5FD8D`, the bright lime) since `.logo-badge-dark` is always on navy.
  - `.logo-text-dark { color: var(--brand-surface) }` resolved to `#0E1233` in dark mode (same as the navy background → invisible text). Changed to `var(--brand-surface-light)` (always `#F0F0F0`).
  - Removed redundant `.dark .logo-text .logo-asterisk` rule — `var(--brand-offset-green)` already switches automatically via the primitive system. Updated: `index.html`.

---

## [2026.03.32] — 2026-03-03

### Changed
- **Brand color swatches updated to display primitive names.** Each swatch that has a `-light` or `-dark` primitive now shows both the adaptive variable name (primary) and the primitive name (secondary, slightly dimmed via `.swatch-prim` class). Surfaces section split into "Surfaces — Light" and "Surfaces — Dark" panels; added missing `--brand-surface-grey-dark` (#252963) swatch. Updated: `index.html`.

---

## [2026.03.31] — 2026-03-03

### Added
- **Brand color primitive tokens.** Ten new immutable CSS custom properties — one per unique brand hex, suffixed `-light` or `-dark` — defined once in `:root` and never redefined in `.dark`: `--brand-surface-light` / `--brand-surface-dark`, `--brand-surface-grey-light` / `--brand-surface-grey-dark`, `--brand-offset-lavender-light` / `--brand-offset-lavender-dark`, `--brand-offset-green-light` / `--brand-offset-green-dark`, `--brand-offset-coral-light` / `--brand-offset-coral-dark`. Use these when an element needs a specific shade regardless of colour mode (e.g. forced-dark components without a `.dark` ancestor). Updated: `tokens/colors.css`, `index.html`.

### Changed
- **Brand semantic tokens now delegate to primitives via `var()`.** The 5 adaptive variables (`--brand-surface`, `--brand-surface-grey`, `--brand-offset-lavender`, `--brand-offset-green`, `--brand-offset-coral`) in both `:root` and `.dark` now reference the new primitives instead of holding literal hex values. Adaptive behaviour is identical; every unique hex now has its own unambiguous name. Updated: `tokens/colors.css`, `index.html`.
- **Hardcoded `#D5FD8D` replaced with `var(--brand-offset-green-dark)`.** `.logo-text-dark .logo-asterisk` in `index.html` previously hardcoded the dark green because no named variable existed for it. Now uses the new primitive. Updated: `index.html`.
- **`tokens/brand-colors.yaml` updated.** Added `css_var_light` and `css_var_dark` fields to all five dual-mode colors. Updated offset comments to document the three-variable pattern (adaptive + two primitives). Updated: `tokens/brand-colors.yaml`.
- **`DESIGN-SYSTEM.md` §3 Brand Colors rewritten.** Replaced stale `--brand-highlight-light-green`, `--brand-highlight-grass-green`, `--brand-highlight-dark-green` references (these variables no longer exist) with the current `--brand-highlight-*` and `--brand-offset-*` system. Added "Two-Tier Token System" sub-section explaining when to use primitives vs adaptive tokens. Updated surface and offset tables to show both hex values and all three CSS variable names. Updated icons section rules to remove stale grass-green references. Updated wordmark table: asterisk dark column changed from hardcoded `#D5FD8D` to `var(--brand-offset-green-dark)`. Updated: `DESIGN-SYSTEM.md`.

---

## [2026.03.30] — 2026-03-03

### Changed
- **Wordmark reveal animation — glow phase removed.** `playWordmarkReveal` previously had a Phase 3 `text-shadow` pulse (`0 → 20px → 0`, `rgba` based on light/dark mode). Removed Phase 3 and the `glowColor` variable entirely. Animation now has two phases only: character stagger blur-in (Phase 1) and asterisk scale pop (Phase 2). Updated: `index.html`.

### Fixed
- **Wordmark replay inconsistency.** `resetWordmark` used `clearProps:"all"` on char `<span>` elements, which removed the `display:inline-block` style set by `splitWordmarkChars` directly on the DOM (not via GSAP). After reset, chars reverted to `display:inline`, causing GSAP `x`/`y` transforms to behave differently on replay versus the initial ScrollTrigger-driven play. Fix: use specific `clearProps:"opacity,filter,transform,x,y,scale"` on chars to preserve `display:inline-block`. Also added `gsap.killTweensOf([el, ...chars])` to cleanly stop in-progress tweens, and moved the `opacity:0` re-hide into `resetWordmark` (removing redundant `gsap.set` calls from both replay handlers). Updated: `index.html`.
- **Wordmark anim-tags cleaned.** Removed `glow pulse` anim-tag badge from the Lineage*Labs Animated Reveal `comp-demo-label`. Removed Phase 3 row from the wordmark animation spec table. Updated: `index.html`.

---

## [2026.03.29] — 2026-03-03

### Added
- **Images section — hero and section image composition demos.** Expanded Demo 1 (Hero) with two new sub-demos: text overlay (`.img-hero-wrap` + `.img-hero-scrim` + `.img-hero-content`) and split panel (`.img-hero-split` grid). Expanded Demo 2 (Section Image) with side-by-side text grid (`.img-text-grid` + `.img-text-grid-body`) and figure+caption (`<figure>` + `.img-figure` + `.img-caption`). Added "Image Composition Patterns" rules table (5 rows) before the existing rules tables. Updated: `index.html`.
- **New CSS utilities (13 classes):** `.img-hero-wrap`, `.img-hero-scrim`, `.img-hero-content`, `.img-hero-headline`, `.img-hero-sub`, `.img-hero-actions`, `.img-hero-split`, `.img-hero-split-image`, `.img-hero-split-panel`, `.img-text-grid`, `.img-text-grid-body`, `.img-figure`, `.img-caption`. Added responsive overrides at `max-width: 767px` and `max-width: 600px`. Updated: `index.html` `<style>` block.
- **DESIGN-SYSTEM.md §11 — Images.** New section covering all CSS utilities, aspect ratio system, composition patterns, `object-position` focal points, border-radius rules, `loading`/`decoding` attributes, overlay gradient recipes, responsive behaviour, `overflow:hidden` rules, and `.maia-btn-outline` on dark backgrounds. File Map renumbered to §12.

---

## [2026.03.28] — 2026-03-03

### Added
- **Section 09 — Images.** New `<section id="images">` in `index.html` with 6 live demos (Hero/full-bleed, Section/editorial 21:9, Card cover 3-up grid with `object-position` variants, Aspect ratio reference for 5 ratios, Background with text overlay, Avatar row with 5 sizes + initials fallback), 7 rules tables (aspect ratios, `object-position`, border-radius, `loading`/`decoding`, responsive behaviour, overlay gradient recipes, `overflow: hidden` containment), shadcn `AspectRatio`/`Card`/`Avatar` mapping cards, and a full CSS class reference table.
- **Image CSS utilities block.** Nine new utility classes added to `<style>` in `index.html`: `.img-hero`, `.img-fill`, `.img-ar` (+ nested `img`), `.img-avatar` (+ 5 size modifiers: xl/lg/md/sm/xs), `.img-avatar-initials`, `.img-overlay-wrap`, `.img-overlay`, `.img-overlay-content`. Responsive override `@media (max-width: 767px)` compresses hero to `40dvh` and collapses `.img-card-grid` to 1 column.
- **Nav link — Images.** Added `<a href="#images">Images</a>` to main nav between Components and Get Started.

### Changed
- **Section labels renumbered.** Sections 09–13 incremented to 10–14: `#start` (09→10), `#mobile-example` (10→11), `#pitchdeck` (11→12), `#landing` (12→13), `#reviews` (13→14). Semantic IDs unchanged.

---

## [2026.03.27] — 2026-03-03

### Fixed
- **Logo animation asterisk — smoothed pop.** Replaced two-tween approach (`fromTo back.out(3)` + `to power2.out`) that produced a visible hitch at the join point with a single GSAP `keyframes` tween: `[scale 1.28 sine.out 280ms] → [scale 1 power2.inOut 420ms]` with `transformOrigin: "50% 50%"`. Scale peak reduced from 1.3 → 1.28. Updated `index.html` (GSAP script block).

---

## [2026.03.26] — 2026-03-03

### Fixed
- **Lineage\*Labs wordmark — forced-dark panels asterisk now correctly `#D5FD8D`.**
  `.logo-text-dark .logo-asterisk` previously used `var(--brand-offset-green)` which resolves to `#A0D246` (the light-root value) because `.logo-text-dark` panels have no `.dark` ancestor. Hardcoded to `#D5FD8D` — the explicit dark value of `--brand-offset-green`. Updated: `index.html` (CSS), `assets/logos/README.md` (spec table + CSS block), `DESIGN-SYSTEM.md` (§5 table).

---

## [2026.03.25] — 2026-03-03

### Changed
- **Lineage\*Labs wordmark — light mode asterisk updated.**
  - `*` color: `var(--brand-highlight-navy)` `#0E1233` → `var(--brand-offset-green)` `#A0D246`
  - Both modes now use `--brand-offset-green` for the asterisk (light: `#A0D246`, dark: `#D5FD8D`)
  - Updated: `index.html` (CSS + spec table), `assets/logos/README.md` (spec table + CSS block), `DESIGN-SYSTEM.md` (§5 summary table)

---

## [2026.03.24] — 2026-03-03

### Changed
- **Lineage\*Labs wordmark — light mode updated (Figma sync).**
  - Weight: **600 → 400** (now identical to dark mode)
  - Color: `var(--brand-highlight-blue)` `#4751B0` → `var(--brand-highlight-navy)` `#0E1233`
  - Asterisk color unchanged — also `--brand-highlight-navy`; text and `*` share the same navy in light mode
  - `.dark .logo-text` override simplified: `font-weight: 400` line removed (no longer needed since base is now 400)
  - Updated: `index.html` (CSS, demo label, description paragraph, spec table), `assets/logos/README.md` (spec table + CSS block), `DESIGN-SYSTEM.md` (§5 summary table + intro line)

---

## [2026.03.23] — 2026-03-03

### Fixed
- **`index.html` — dark demo panel backgrounds changed from hardcoded oklch to `var(--brand-highlight-navy)`.**
  All 4 forced-dark demo panels (product badge static, product badge animated, Lineage\*Labs static, Lineage\*Labs animated) previously used `oklch(0.13 0.028 261.692)` (#1E1E1E). Now use `var(--brand-highlight-navy)` which always resolves to `#0E1233`. Avoids the cascade issue that made logo text invisible when `--brand-surface` was set inline on the parent.

---

## [2026.03.22] — 2026-03-03

### Changed
- **`index.html` — Lineage\*Labs wordmark CSS implemented (light + dark).** Applied updated spec to demo page: `.logo-text` (Lora 600, #4751B0 text, #0E1233 asterisk), `.logo-text-dark` (Lora 400, #F0F0F0 text, #A0D246 asterisk), `.dark .logo-text` override. Animated reveal demo container `min-height` updated `56px → 82px`. Spec table size row updated `36px/54px → 64px/82px`.

---

## [2026.03.21] — 2026-03-03

### Fixed
- **`index.html` — Lineage\*Labs wordmark asterisk corrected from brand blue to grass green (#3DC683).** `.logo-text .logo-asterisk` was incorrectly set to `var(--brand-highlight-blue)` after the rebrand; should be `#3DC683` per README. Fixed to `#3DC683` (subsequently superseded by mode-specific tokens in [2026.03.14]).

---

## [2026.03.20] — 2026-03-02

### Changed
- **`example-landing.html` — hero layout changed to full-bleed photo + solid white card overlay.** Replaced split-panel layout (photo left, content right) with a full-bleed `hero-market.jpg` background covering the entire hero viewport. A solid white card (45% width) is overlaid on the right at `top: 0 / right: 0 / height: 100%` to hold the headline, subtitle, and CTAs. No gradient — strict per DESIGN-SYSTEM.md Cardinal Rule 8. Nav label updated from "Split layout" to "Full-bleed photo".
- **`index.html` — landing page section description updated** to reflect full-bleed + solid card approach.

---

## [2026.03.19] — 2026-03-02

### Added
- **`hero-market.jpg` — photography asset for landing page example.** Stock photo of a farmers market vendor added to root of repo for use in `example-landing.html` hero section.

---

## [2026.03.18] — 2026-03-02

### Added
- **`example-landing.html` — split-layout hero with hero photography.** Landing page hero redesigned with a two-column split: full-height photo panel on the left, content column (headline, subtitle, CTAs, social proof) on the right. Hero image served from `hero-market.jpg`. Previous radial-bloom background removed.

---

## [2026.03.17] — 2026-03-02

### Fixed
- **All three example pages — DESIGN-SYSTEM.md strict compliance audit.** `example-pitchdeck.html`, `example-landing.html`, `example-reviews.html` audited and corrected: removed any `--primary`/`--background` overrides, replaced non-brand color values with canonical tokens, verified Lora italic removed, confirmed System UI used for all body/utility text.
- **All three example pages — brand token values aligned to `tokens/colors.css`.** Replaced any stale or mismatched hex values with the canonical token references from `tokens/colors.css`; `.dark` overrides confirmed consistent.

---

## [2026.03.16] — 2026-03-02

### Changed
- **`example-landing.html` — converted from dark to light mode.** Hero background changed from dark navy to white/light surface. Font load violations fixed: removed unused families from Google Fonts request.
- **`index.html` — pitchdeck and landing iframes rendered at native embed size.** Removed CSS `scale()` transform approach; iframes now sized directly at their embed dimensions (`width`/`height` attributes). Eliminates the need for a containing scale wrapper.

---

## [2026.03.15] — 2026-03-02

### Changed
- **`index.html` — removed decorative browser chrome overlay from pitchdeck and landing iframes.** The `<div class="browser-chrome">` wrapper with address bar decoration removed from §11 and §12 embed containers. Iframes now display content directly.
- **Lora italic removed globally.** `font-style: italic` removed from all h1/h0 Lora rules in `index.html`, `example-landing.html`, and `DESIGN-SYSTEM.md`. Lora is now always upright (normal) only. Updated CLAUDE.md Cardinal Rule 3 to state "Lora is never italic".

---

## [2026.03.14] — 2026-03-03

### Changed
- **Lineage\*Labs wordmark asterisk colours updated — mode-specific.**
  - Light `*`: `#3DC683` → `var(--brand-highlight-navy)` `#0E1233`
  - Dark `*`: `#3DC683` → `var(--brand-offset-green)` (`#A0D246` light-root / `#D5FD8D` dark-mode)
- **Lineage\*Labs dark mode text token updated.**
  - Dark text: `var(--brand-highlight-light)` → `var(--brand-surface)` (resolves to `#F0F0F0` in forced-dark context)
- **Asterisk CSS selector split into per-mode rules** in `index.html`, `assets/logos/README.md`.
- **`DESIGN-SYSTEM.md` §5 and `assets/logos/README.md` spec tables updated** to reflect all four token changes.

---

## [2026.03.13] — 2026-03-02

### Changed
- **`assets/logos/README.md` — Lineage\*Labs wordmark spec updated.**
  - Font: Poppins → **Lora** (aligns with display-font rule for elevated brand text)
  - Weight: 600 both modes → **600 light / 400 dark**
  - Size: 36px / 54px line-height → **64px / 82px**
  - Letter-spacing: `-0.05em` → **`-0.03em`**
  - Light color: `#15552E` (dark green) → **`var(--brand-highlight-blue)` `#4751B0`**
  - Dark color: `#B9F7CE` (light green) → **`var(--brand-highlight-light)` `#F0F0F0`**
  - Added `.dark .logo-text` CSS override so the single class adapts automatically in addition to the explicit `.logo-text-dark` forced variant.
  - Asterisk (`#3DC683`) and GSAP animation unchanged.
  - Sizes table: default size bumped from `36px` to `64px`; scale adjusted.
- **`DESIGN-SYSTEM.md` §5 — Lineage\*Labs summary table updated** to match.

---

## [2026.03.12] — 2026-03-02

### Changed
- **DESIGN-SYSTEM.md §2 — Rule 2 rewritten: "Elevated Text Uses Heading Fonts; Body Text Does Not".** Replaced "Poppins is a Heading Font, Not an Emphasis Tool" with a bidirectional rule: elevated/display content (card titles, section headings, prominent stat figures) must use Poppins or Lora; body/utility text (paragraphs, nav links, buttons, labels) uses System UI. Removes the restriction that Poppins/Lora only applies to strict HTML heading elements.
- **DESIGN-SYSTEM.md §2 — Rule 3 subtitle updated.** Now "Body and Utility Scale" — clarifies this rule applies to text at that scale specifically; stat value example replaced with a small kicker label.
- **DESIGN-SYSTEM.md §2 — Rule 4 rewritten: "System UI is the Body and Utility Font".** Replaced "UI Chrome is Always System UI". New rule: body text + utility-scale elements use System UI; anything asserting structural hierarchy through size/prominence uses Poppins or Lora. Adds threshold question to guide decisions.
- **DESIGN-SYSTEM.md §2 — Rule 1 table updated.** System UI entry now reads "Body text + utility" with an explicit list. Lora and Poppins entries now reference "visually equivalent" content alongside strict HTML heading elements.
- **`CLAUDE.md` Cardinal Rule 3 and Theme Configuration table updated.** Reflects the same principle: System UI = body/utility scale; anything elevated = Poppins or Lora.

---

## [2026.03.11] — 2026-03-02

### Changed
- **DESIGN-SYSTEM.md §2 — "Font Usage Rules" Rule 1 rewritten.** Removed the screen-type distinction (functional = max 2 families; editorial = up to 3). Replaced with a role-based table: any screen may use all three families when the heading hierarchy calls for it. Rule renamed from "Screen-Type Font Budget" to "Font Family Roles". The ❌ example for "3 families on an app screen" removed; new ❌ examples cover using Poppins/Lora on UI chrome elements instead.
- **DESIGN-SYSTEM.md §2 — Rule 3 heading + intro updated.** Renamed from "Single-Family Hierarchy" to "Hierarchy Within System UI". Opening sentence no longer frames System UI as a constraint — it's guidance for screens that have no h1–h4 headings rather than a restriction on all functional screens.
- **DESIGN-SYSTEM.md §2 — preamble sentence updated.** Removed "Visual hierarchy must be built… not by adding font families" (implied families were always bad); replaced with "Font families are used purposefully by role — not for arbitrary visual contrast."
- **`CLAUDE.md` Cardinal Rule 3 updated.** Added explicit note that all three families may coexist on the same screen when the heading hierarchy warrants it (e.g. landing page with h1 + h2 subheadings).

---

## [2026.03.10] — 2026-03-02

### Added
- **Pitch Deck example (§11) — `example-pitchdeck.html`.** 1280×720 dark-background Series A slide for fictional "Aria" payments startup. Left column: series badge, Lora 700 headline (3.1rem), System UI subtitle, 3-stat row (ARR / MoM / customers), wordmark. Right column: radial glow, decorative ring, large logomark badge. Displayed in index.html in a browser-chrome frame at `scale(0.625)` → 800×450.
- **Landing Page example (§12) — `example-landing.html`.** 1280×800 desktop hero for "Aria". Frosted nav bar (logo + 4 links + CTA button), eyebrow beta badge, Lora 700 italic h1 (3.875rem), subtitle, CTA pair (filled blue + ghost), social proof strip. Radial bloom + grid-line overlay in background. Displayed at `scale(0.625)` → 800×500 in a browser-chrome frame.
- **Customer Review Platform example (§13) — `example-reviews.html`.** 390×780 mobile screen for "Trustflow". App bar, rating summary (4.7 ★, 2,341 reviews, 5-row CSS width breakdown bars), filter chips (All / 5★ / 4★ / Verified / Recent), 2 review cards (name, stars, date, text, helpful CTA, verified badge), write-review input bar pinned to bottom. System UI only — zero web fonts loaded.
- **Nav links** for §11–13 (`#pitchdeck`, `#landing`, `#reviews`) added to site navigation in `index.html`.
- **SvelteKit framework tag** (lavender pill badge) on each of the 3 new "Open standalone" cards, distinguishing them from the plain-HTML mobile example.
- **Svelte component comment skeletons** at the top of all 3 new standalone HTML files.

---

## [2026.03.9] — 2026-03-02

### Added
- **DESIGN-SYSTEM.md §2 — "Font Usage Rules" subsection (5 rules).** New subsection inserted between the CSS Setup code block and §3, defining auditable rules for font minimisation: (1) Screen-Type Font Budget — max 2 families on functional app screens; (2) Poppins Heading-Only Constraint — Poppins only on h2–h4, never on UI chrome; (3) Single-Family Hierarchy — achieve all contrast via weight/size/colour, not font switching; (4) UI Chrome = System UI — whitelist of always-System-UI elements; (5) Web Font Load Justification — omit unused families per page. Each rule includes a ✅/❌ audit example.
- **`index.html` — "Fonts in use on this screen" legend card in the Mobile Example section.** New card (green left-border accent) inserted between "Animation patterns" and "Open standalone" cards. Shows two live font samples (Lora h1 greeting + System UI body weight), per-family annotations, and a footer line "2 FAMILIES · POPPINS NOT LOADED" confirming the reduced font budget.

### Changed
- **`example-mobile.html` — removed Poppins from `.app-bar-logo` and `.stat-value`.** Both rules incorrectly applied `font-family: "Poppins", sans-serif` to UI chrome elements (app bar title and stat card numbers). Properties removed; both elements now inherit System UI from `body`. Visual result is identical — `font-weight: 700` in System UI is sufficient at these sizes. Screen now demonstrates 2-family budget: System UI (all UI) + Lora (h1 greeting).
- **`example-mobile.html` — removed Poppins from Google Fonts `<link>`.** `&family=Poppins:wght@600;700;800` removed from the font URL per Rule 5. No h2–h4 headings appear on the mobile screen, so the Poppins request was unjustified. Font URL now loads Lora only.

---

## [2026.03.8] — 2026-03-02

### Changed
- **Product badge: border-radius back to design system default.** `9999px → var(--radius)` (0.875rem) on `.logo-badge` and `.logo-badge-dark`.
- **Product badge: simplified reveal animation.** Replaced 3-phase char-stagger + glow-pulse with a single `scale 0.94→1 / opacity 0→1, back.out(1.7), 300ms` tween. Removed `splitBadgeChars()` function; asterisk span is now in HTML directly.
- **`*` coloured in all badge instances (static and animated).** `*` is now wrapped in `<span class="logo-badge-asterisk">` in all HTML instances. CSS rule sets `color: var(--brand-offset-lavender)` by default; animated badges still cycle through all 4 offset accents post-reveal. Updated `index.html`, `assets/logos/README.md`.

---

## [2026.03.7] — 2026-03-02

### Changed
- **Product badge redesigned to outline style (Figma update).** Badge is now transparent-background with a solid border instead of a filled pill.
  - Light mode: `background: transparent`, `color: --brand-highlight-navy`, `border: 1.5px solid --brand-highlight-navy`
  - Dark mode: `background: transparent`, `color: --brand-highlight-light`, `border: 1px solid --brand-highlight-light`
  - Border-radius updated `15px → 9999px` (true pill); font-weight `500 → 600`; letter-spacing `-0.05em → -0.08em`
  - Updated in `index.html` (CSS, all demo instances, spec table), `assets/logos/README.md`, `DESIGN-SYSTEM.md`

### Added
- **Asterisk color-cycling animation on the product badge.** After the reveal completes, the `*` character cycles through `--brand-offset-lavender → --brand-offset-green → --brand-offset-yellow → --brand-offset-coral` every 1.4s with a 350ms `power2.inOut` crossfade. CSS variables are re-read each cycle to respect live dark/light mode switches. Reduced motion: static lavender color, no cycling.
  - New `startAsteriskCycle(badgeEl)` function in `index.html`
  - `splitBadgeChars()` updated to add `logo-badge-asterisk` class to the `*` span
  - `resetBadge()` updated to kill any active cycle before reset
  - `playBadgeReveal()` glow colors updated from old green rgba values to navy/light rgba matching new brand

---

## [2026.03.6] — 2026-03-02

### Changed
- **Body font changed from Geist Sans to native system font stack.** All body text, UI, buttons, and inputs now use `system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol"`. No install required. Updated across `index.html`, `example-mobile.html`, `DESIGN-SYSTEM.md` (removed `npm install geist` step), `CLAUDE.md`, and `components/shadcn-customizations.yaml`.

---

## [2026.03.5] — 2026-03-02

### Changed
- **Navy and dark surface color updated: #1A1E4C → #0E1233.** Affects `--brand-highlight-navy` and `--brand-surface` (dark mode) across all files: `tokens/colors.css`, `tokens/brand-colors.yaml`, `index.html` (CSS vars, swatches, spec table, Get Started snippet), `example-mobile.html` (CSS vars).

---

## [2026.03.4] — 2026-03-02

### Fixed
- **`example-mobile.html` — replaced old green brand tokens with new blue palette.** Updated `:root` and `.dark` brand variable blocks to match `tokens/colors.css` (removed `--brand-highlight-light-green`, `--brand-highlight-grass-green`, `--brand-highlight-dark-green`; added full `--brand-*` set). Badge CSS remapped (lavender tint / blue / navy). Phone-frame and bottom-nav backgrounds → `--brand-surface`. Notification dot, avatar circle → `--brand-highlight-blue`. Toast success icon → `--brand-offset-green`. Added Lora for h1 to match main font rules.
- **`index.html` logo section — replaced hardcoded old green hex values.** `.logo-badge-dark` and `.logo-text-dark` CSS now use `--brand-highlight-light` / `--brand-highlight-navy`. Removed stale grass-green asterisk override; `--brand-highlight-blue` used consistently for `*` in both variants. Product-badge and Lineage\*Labs spec tables updated to show new token names and swatches.

---

## [2026.03.3] — 2026-03-02

### Changed
- **Lora (serif) added as display and h1 font.** h0 (`.h0`) and h1 now use `"Lora", Georgia, serif` instead of Poppins. h2–h4 remain on Poppins. Updated `DESIGN-SYSTEM.md` (§2 Font Stack, Installation, CSS Setup, Cardinal Rule 6), `CLAUDE.md` (Theme Configuration table + Rule 3), and `index.html` (Google Fonts link, CSS rules, typography demo, Get Started snippet). Google Fonts URL updated to load `Lora:ital,wght@0,400;0,700;1,400` alongside `Poppins:wght@600;700;800`.
- **Get Started code snippet in `index.html` — brand token values corrected.** Step 5 previously showed stale hex values from before the rebrand; now shows the current correct values matching `tokens/colors.css`.

---

## [2026.03.2] — 2026-03-02

### Changed
- **Brand highlight hex values corrected (tokens/colors.css, tokens/brand-colors.yaml, index.html).**
  - `--brand-highlight-blue`: #4D5EC0 → #4751B0
  - `--brand-highlight-navy`: #1C2155 → #1A1E4C
  - `--brand-highlight-light`: #EEEEFF → #F0F0F0
  - `--brand-surface` (light): #F4F4FA → #F0F0F0
  - `--brand-surface` (dark): #101228 → #1A1E4C
  - `--brand-surface-blue`: #3A4BBA → #4751B0
  - `--brand-surface-grey` (dark): #1E2050 → #252963
- **Offset accents are now mode-dependent.** Light and dark/blue surfaces use different offset values for better contrast. Updated `:root` and `.dark` blocks in both `tokens/colors.css` and `index.html`:
  - `--brand-offset-lavender`: light #A6A1E2 / dark #B4AFE7
  - `--brand-offset-green`: light #A0D246 / dark #D5FD8D
  - `--brand-offset-yellow`: #FFD27D (same across modes)
  - `--brand-offset-coral`: light #F0936B / dark #E99F80
- **Swatch section in index.html** split into "Offset Accents — Light surface" and "Highlights + Offsets — Dark / Blue surface" panels showing both offset tone sets.
- **tokens/brand-colors.yaml** updated with dual `hex_light`/`hex_dark` fields for all offset tokens, corrected surface hex values, added `dark_grey` surface entry (#252963).

---

## [2026.03.1] — 2026-03-02

### Changed
- **Brand color palette replaced — green → blue/indigo (§4, tokens/brand-colors.yaml, tokens/colors.css).**
  Full rebrand from a green-based palette to a blue/indigo palette across all three files.
  - `--brand-highlight-grass-green` (#3DC683) → `--brand-highlight-blue` (#4D5EC0)
  - `--brand-highlight-light-green` (#B9F7CE) → `--brand-highlight-light` (#EEEEFF)
  - `--brand-highlight-dark-green` (#15552E) → `--brand-highlight-navy` (#1C2155)
  - `--brand-surface` (light) #FAFAFA → #F4F4FA
  - `--brand-surface` (dark) #151515 → #101228
  - `--brand-surface-grey` #EAEAEA → #E4E4EE (light) / #1E2050 (dark)
- **Added `--brand-surface-blue` (#3A4BBA).** New token for blue-mode marketing/hero section backgrounds. No equivalent previously existed.
- **Added four offset accent tokens.** New supplementary palette consistent across all modes:
  - `--brand-offset-lavender`: #9C91C8
  - `--brand-offset-green`: #8DC540
  - `--brand-offset-yellow`: #F3C438
  - `--brand-offset-coral`: #E05840
- **All brand variable references in `index.html` renamed** to match new token names (bulk replace, 106 occurrences). Swatch display section, code snippets, and CSS all updated.
- **`tokens/brand-colors.yaml` rewritten** with new palette structure: highlights (blue/navy/light), surfaces (light/grey/blue/dark), offsets (lavender/green/yellow/coral), updated usage philosophy adding Tier 3 offset rules and new contrast warnings.

---

## [2026.03.0] — 2026-03-02

### Added
- **CSS Transitions subsection (§5).** Documents `animations/transitions.css` utility classes (`.transition-*`, `.hover-lift`, `.hover-press`, `.hover-fade`, `.focus-ring`), when to use CSS vs. GSAP, and how the built-in reduced-motion block works.
- **Reduced Motion implementation guide (§5).** Code examples for `prefersReducedMotion()` and `applyPreset()` named exports from `animations/presets.js`; documents internal reduced-motion handling in all `animations/scroll-triggers.js` factory functions.
- **`revealLeft`, `revealRight`, `pinSection()` in scroll presets table (§5).** Previously undocumented exports now included with trigger/effect/scrub values and a usage example for `pinSection()`.
- **Hover column in Animation Assignments table (§6).** Adds Hover column to component animation table: `Card` (interactive) → `hover-lift`, `Button` → `hover-press`. Added `NavigationMenu` → `fadeIn` row. Fixed `Accordion` exit from `reverse` → `reverse expandIn`.
- **Chart Color Token Reference table (§6).** Maps `--chart-1` through `--chart-5` to data series roles (primary → quinary) with light/dark color descriptions and series-order assignment rule.
- **Sidebar Tokens subsection (§4).** Documents all 8 `--sidebar-*` tokens from `tokens/colors.css` with purpose descriptions and usage guidance.
- **Tailwind v4 @theme block note (§4).** Explains the commented-out `@theme inline` block in `tokens/colors.css` and when to copy it into a project.

### Fixed
- **Icon stroke weight contradiction (§9).** Clarified that `1.5` is the fallback for uncategorized contexts; per-context rules now take explicit precedence. Renamed "Stroke weight consistency" to "Stroke weight by context".
- **Mobile sidebar collapse pattern (§8).** Replaced vague "Stacked — sidebar below or hidden" with specific `Sheet` component guidance and `min(280px, calc(100vw - 3rem))` width rule.
- **400ms duration note (§5).** Explains why `slideIn*` presets use 400ms (intentional intermediate, not a named token) and links to `tokens/motion.yaml` as the authoritative token list.
- **h0 vs .hero-title ambiguity (§2).** Added blockquote note that `.hero-title` was deprecated in `[2026.02.19]` and `.h0` is the canonical display-scale class.
- **Parallax effect value (§5).** Corrected `yPercent: -15` value in scroll presets table to match actual `parallax()` factory function default in `animations/scroll-triggers.js`.

---

## [2026.02.24] — 2026-02-26

### Added
- **Vertical content clipping prevention rules.** New "Vertical Content & Fixed-Height Containers" subsection in `DESIGN-SYSTEM.md` § 8 with 5 rules: `min-height` not `height` for sections, slides must scroll on mobile (`overflow-y: auto` below `md:`), no `overflow: hidden` on content containers, `dvh` not `vh` for viewport units, reduce density or enable inner scroll. Includes CSS do/don't code examples with `vh` fallback pattern.
- **`tokens/breakpoints.yaml` vertical overflow rules.** Five new rules (18–22) covering `min-height`, slide scroll, `overflow: hidden` restriction, `dvh` vs `vh`, and content density. New `vertical_overflow` block in `overflow_prevention` section.
- **`components/shadcn-customizations.yaml` vertical overflow entries.** New `vertical` block in `overflow_rules` with section height, viewport unit, `overflow: hidden`, and carousel slide guidance.
- **`index.html` vertical content subsection.** New "Vertical Content & Fixed Heights" subsection in responsive section with 5-rule reference table, CSS code block (min-height/dvh/slide scroll patterns), and 3 guideline cards.

### Changed
- **`DESIGN-SYSTEM.md` § 8 guidelines.** Expanded from 10 to 11 guidelines (added "No vertical content clipping" at #11).
- **`CLAUDE.md` cardinal rule 9.** Appended vertical overflow guidance: `min-height` over `height`, `overflow-y: auto` for slides, `dvh` over `vh`.

---

## [2026.02.23] — 2026-02-26

### Added
- **Mobile content overflow prevention rules.** New "Mobile Content Overflow Prevention" subsection in `DESIGN-SYSTEM.md` § 8 with 9 numbered rules: minimum viewport (320px), table scroll wrappers, code block overflow, long text wrapping (`overflow-wrap: break-word`), safe grid minimums (`minmax(min(Xpx, 100%), 1fr)`), media containment (`max-width: 100%`), overlay viewport clamping (`calc(100vw - 3rem)`), inline grid collapse, horizontal scroll blocking (`overflow-x: clip` on html). Includes CSS code block for global resets and safe grid pattern example. § 8 guidelines expanded from 9 to 10.
- **`tokens/breakpoints.yaml` overflow prevention block.** New `overflow_prevention` section with minimum viewport (320px), global CSS rules, grid safe minimum calculations at 320px/360px/375px viewports, safe pattern, and overlay max-width spec. Nine new rules (9–17) added to `rules:` section covering minimum viewport, table scroll, code overflow, long text, safe grids, media containment, overlay clamping, inline grid collapse, and `overflow-x: clip`.
- **`components/shadcn-customizations.yaml` overflow rules.** New `overflow_rules` section with global CSS rules and `overlay_components` block adding `max-width: calc(100vw - 3rem)` to Toast, Tooltip, Popover, and DropdownMenu.
- **`index.html` overflow prevention CSS.** Global `overflow-x: clip` on html, `overflow-wrap: break-word` on body, `max-width: 100%; height: auto` on media elements, `.table-scroll` class. Toast `max-width: calc(100vw - 3rem)` added.
- **`index.html` table scroll wrappers.** All 9 `.token-table`/`.comp-table` instances wrapped in `<div class="table-scroll">` for horizontal scrolling on narrow viewports.
- **`index.html` responsive section documentation.** New "Mobile Overflow Prevention" subsection with 9-rule reference table, global CSS reset code block, and safe grid pattern code block.
- **`CLAUDE.md` cardinal rule 9.** "Prevent mobile overflow" — global resets, table wrappers, safe `minmax()`, overlay clamping, 320px minimum.

### Changed
- **`index.html` grid patterns.** All `minmax(Xpx, 1fr)` patterns updated to `minmax(min(Xpx, 100%), 1fr)`: `.card-grid` (220px), and inline grids at 200px, 220px, 240px, 280px. Prevents horizontal overflow on viewports narrower than the minimum value.
- **`index.html` mobile media query.** Expanded `@media (max-width: 640px)` to collapse all inline multi-column grids in `.comp-demo-section` to single-column.
- **`DESIGN-SYSTEM.md` § 8 guidelines.** Expanded from 9 to 10 guidelines (added "Prevent mobile overflow" at #10).

---

## [2026.02.22] — 2026-02-26

### Added
- **Fluid typography `clamp()` values for h1 and h2.** `h1: clamp(2rem, 4vw, 2.75rem)` (32px → 44px), `h2: clamp(1.5rem, 3vw, 1.75rem)` (24px → 28px). Previously only `h0` had a fluid value. Added to `DESIGN-SYSTEM.md` CSS setup, responsive typography table, and `index.html` (global CSS rules, typography preview, responsive section fluid typography table). `tokens/breakpoints.yaml` rule `3_fluid_typography` updated with all four values.
- **Mobile compaction rules.** New "Mobile Compaction Rules" subsection in `DESIGN-SYSTEM.md` § 8 documenting: section spacing drops one step below `md:` (e.g. `section-lg` 96px → 64px), layout gaps `gap-lg`/`gap-xl` drop one step, and explicit "compresses vs. stays fixed" reference table. Component padding, small/medium gaps, border radius, and touch targets explicitly marked as fixed.
- **`tokens/breakpoints.yaml` mobile compaction section.** New `mobile_compaction` block with `section_spacing` (all four tiers with desktop/mobile/tailwind values), `gap_scaling` (five gap tokens with compress flags), and `never_compresses` list. New rule `8_restructure_not_hide`.
- **`tokens/spacing.yaml` responsive annotations.** Section spacing tokens (`section-sm` through `section-xl`) now include `mobile` and `tailwind_responsive` values. Gap tokens `gap-lg`/`gap-xl` now include `mobile` and `tailwind_responsive` values. `responsive` guideline expanded with full compaction rules.
- **`index.html` responsive section updates.** Fluid typography reference table, mobile compaction spacing table, "compresses vs. stays fixed" comparison cards, and updated guideline cards (added "restructure, don't hide" and merged spacing compression rules).

### Changed
- **`DESIGN-SYSTEM.md` § 8 guidelines.** Expanded from 7 to 9 guidelines: added gap compression rule (7) and "restructure, don't hide" rule (9).
- **`index.html` typography preview.** h1 and h2 now use global `clamp()` rules instead of inline `font-size` overrides.

---

## [2026.02.21] — 2026-02-26

### Added
- **Responsive design rules and breakpoints.** New `tokens/breakpoints.yaml` with Tailwind-aligned breakpoint scale (mobile/sm/md/lg/xl), mobile-first philosophy, container behavior, grid patterns, and 7 responsive guidelines. `md:` (768px) designated as the primary layout shift breakpoint.
- **§8 Responsive section in `DESIGN-SYSTEM.md`.** Breakpoint reference table, container CSS, layout patterns (card grid, sidebar), typography rules (clamp over breakpoints), "what changes vs. stays fixed" table, and 7 numbered guidelines. Sections §8–§10 renumbered to §9–§11. `tokens/breakpoints.yaml` added to §11 File Map.
- **Responsive section in `index.html`.** Live breakpoint reference table, responsive grid demo (1→2→3 columns on resize with live breakpoint indicator), container/gutter visualization, "what changes" table, and guideline cards. Nav link added. Sections 05–09 renumbered to 06–10.
- **`tokens/breakpoints.yaml` added to `CLAUDE.md` Key Files table** at priority 6. Subsequent priorities shifted +1.

---

## [2026.02.20] — 2026-02-25

### Fixed
- **Radius conflict in `components/shadcn-customizations.yaml`.** Header comment and `general_rules` both incorrectly stated `0.75rem`. Corrected to `0.875rem` in both places to match `DESIGN-SYSTEM.md`, the Maia style spec, and `--radius` token value.
- **`HOVER.glow` wrong color in `animations/presets.js`.** Glow color was `rgba(43, 195, 255, …)` (blue — not a brand color). Corrected to `rgba(61, 198, 131, 0.35)` (grass green, `#3DC683`).

### Changed
- **`assets/logos/README.md` fully rewritten.** Previous content described generic placeholder SVG file slots. Now documents both actual logo variants with full CSS, HTML usage examples, animated reveal specs, size table, and usage rules: the product badge (pill, light/dark invert) and `Lineage*Labs` wordmark (Poppins 600, grass-green asterisk).
- **`DESIGN-SYSTEM.md` exit presets table.** Added missing `slideOutLeft` and `slideOutRight` rows — both existed in `animations/presets.js` and were assigned to Sheet animations but were absent from the documentation table.
- **`DESIGN-SYSTEM.md` logo animation section.** Replaced generic `createLogoReveal()` description with actual logo specs: the product badge (color tokens, 3-phase animation) and `Lineage*Labs` wordmark (color tokens, 3-phase animation). Generic factory still documented below.

---

## [2026.02.19] — 2026-02-25

### Changed
- **Hero title now uses h0 display style.** `.hero-title` changed from `font-weight: 800` / `clamp(2.5rem, 6vw, 4rem)` / `line-height: 1.05` / `letter-spacing: -0.02em` → `font-weight: 400` / `clamp(3.5rem, 8vw, 6rem)` / `line-height: 1.0` / `letter-spacing: -0.03em`. Matches the `.h0` utility class spec (Poppins 400, display scale). Mobile breakpoint updated from fixed `2rem` to `clamp(2rem, 8vw, 3.5rem)` for smoother scaling.

---

## [2026.02.18] — 2026-02-25

### Added
- **Lineage\*Labs text wordmark logo variant.** New logo type alongside the existing product badge. Poppins 600, `font-size: 36px`, `line-height: 54px`, `letter-spacing: -0.05em`. Light mode: `#15552E` text. Dark mode: `#B9F7CE` text. Asterisk uses grass green (`#3DC683`) as accent color in both modes.
- **`.logo-text` and `.logo-text-dark` CSS classes.** Styles for Lineage\*Labs wordmark with automatic light/dark mode switching. `.logo-asterisk` class for the accent-colored `*` character.
- **Lineage\*Labs light/dark static panels.** Three sizes each (36px, 24px, 16px) on light and forced-dark backgrounds.
- **Lineage\*Labs animated reveal (light + dark).** Three-phase GSAP animation: Phase 1 — characters stagger from left with `blur(6px)→0` + `x:-16→0` + `y:8→0` (0.04s stagger, 400ms, `power2.out`). Phase 2 — asterisk scale pop `1→1.3→1` with `back.out(3)`. Phase 3 — text-shadow glow pulse `0→20px→0`. Added `splitWordmarkChars()` helper that preserves `.logo-asterisk` span while splitting surrounding text into individual `<span class="logo-char">` elements.
- **Lineage\*Labs spec reference table.** Text color, asterisk color, font, default size, and animation breakdown.

### Changed
- **Logo section reorganized with sub-headings.** Section now has "Product Badge" and "Lineage\*Labs Wordmark" sub-sections, each with light/dark static panels and animated reveals, separated by a divider. Updated section description to reference both variants.
- **Spec table split into two.** Separate spec reference tables for the product badge and Lineage\*Labs Wordmark.

---

## [2026.02.17] — 2026-02-25

### Changed
- **Removed "Lineage HQ" wordmark from entire Logo section.** All panels (light mode, dark mode, animated reveal) now show badge-only at three sizes (22px, 15px, 12px). Simplified light/dark panels to single-row badge displays. Removed replay buttons and scroll-triggered animations from static size panels (only the animated reveal demos have those).
- **Logo animated reveal is a badge-only 3-phase GSAP sequence.** Phase 1 — pill materializes from `scale:0.9` with `back.out(1.7)` overshoot + `blur(8px)→0` dissolve (450ms). Phase 2 — characters stagger from center outward (radiating from the `*`) with `blur(4px)→0` + `y:6→0`, `power2.out`, 0.05s stagger, 300ms each. Phase 3 — dual-layer glow pulse (tight 16px + wide 40px) in brand green, `power2.out`→`power2.in`, 650ms. Total ~1s.
- **Split-character rendering for animated badges.** `splitBadgeChars()` wraps each character in `<span class="logo-char">` with `will-change: filter, opacity, transform` for GPU acceleration.

### Removed
- **All "Lineage HQ" wordmarks from Logo section.** Removed from light mode panel, dark mode panel, and animated reveal demos. Removed associated `wireReplay` calls, scroll-trigger entries, and wordmark-specific CSS classes from logo demos.

---

## [2026.02.15] — 2026-02-25

### Added
- **Logo section in `index.html` (Section 02).** New dedicated logo page section with: light mode variants (large, default, small, badge-only), dark mode variants (same four sizes on forced-dark panel), side-by-side animated reveal demo (light + dark), usage rules (clear space, minimum size, no modifications, mode matching), and full spec reference table (colors, borders, radius, fonts, animation).
- **`.logo-badge-dark` CSS class.** Hardcoded dark-mode logo badge variant (`#B9F7CE` bg, `#15552E` text/border) for use in always-dark preview panels independent of theme toggle.
- **GSAP scroll-triggered logo reveals.** Four `ScrollTrigger.create()` instances auto-play logo animations when light-large, dark-large, anim-light, and anim-dark demos enter viewport. Refactored existing logo reveal into reusable `playReveal()` / `wireReplay()` helpers.
- **Logo nav link.** Added "Logo" to site header navigation.

### Changed
- **Section numbering.** Renumbered sections: Logo is now Section 02; Brand Colors → 03, Spacing → 04, Motion → 05, Animations → 06, Components → 07, Get Started → 08, Mobile Example → 09.

---

## [2026.02.14] — 2026-02-25

### Added
- **h0 display headline.** New `.h0` utility class: Poppins weight 400, `clamp(3.5rem, 8vw, 6rem)`, line-height 1.0, letter-spacing -0.03em. For hero/landing display text. Added to `index.html` (CSS + typography preview), `DESIGN-SYSTEM.md` (font stack table, CSS setup, cardinal rule), `shadcn-customizations.yaml` (typography block), and `CLAUDE.md` (cardinal rule 3).
- **Poppins 400 weight in Google Fonts import.** Added `400` to `wght` axis in `index.html` and `DESIGN-SYSTEM.md` font link examples.

---

## [2026.02.13] — 2026-02-25

### Changed
- **Logo updated to a pill badge in `index.html`.** Replaced placeholder grid-square icon (`.logo-icon`) with new `.logo-badge` pill. Light mode: dark green bg (#15552E), light green text (#B9F7CE). Dark mode: light green bg (#B9F7CE), dark green text + border (#15552E). Poppins 500, 15px, -0.05em letter-spacing, `border-radius: 15px`. Applied to both header logo and Logo Reveal animation demo.

---

## [2026.02.12] — 2026-02-25

### Added
- **Icon hover, focus-visible, and active states in `index.html`.** New `.icon-btn` (toolbar), `.icon-tile` (quick-action), and `.nav-icon` (navigation) CSS classes with `:hover` (muted background), `:focus-visible` (`--ring` outline), and `:active` (scale 0.95) states. Replaces inline JS `onmouseenter`/`onmouseleave` handlers with proper CSS. All three icon demo sections now keyboard-accessible via Tab.

### Fixed
- **Feature badge (`.anim-tag`) dark mode contrast.** In dark mode, text color changed from `--brand-highlight-grass-green` (#3DC683) → `--brand-highlight-light-green` (#B9F7CE), background opacity raised 12% → 18%, border opacity raised 30% → 40%.
- **`.maia-badge-light-green` dark mode contrast.** Text was `--brand-highlight-dark-green` (#15552E) on a translucent light-green bg — nearly invisible on dark backgrounds. Now uses `--brand-highlight-light-green` text on a 50% dark-green tinted bg with 35% grass-green border.

---

## [2026.02.11] — 2026-02-25

### Added
- **Chart component spec.** New `Chart` entry in `DESIGN-SYSTEM.md` § 6 and `shadcn-customizations.yaml`. Defines Recharts-backed chart in Maia card shell, `--chart-1..5` tokens, bar radius, grid/axis/tooltip/legend styling, and 5 rules.
- **Card with Image variant.** New `CardImage` entry in `DESIGN-SYSTEM.md` § 6 and `shadcn-customizations.yaml`. Image-top card with `aspect-ratio: 16/9` default, `overflow: hidden`, `bg-muted` fallback, `1.25rem 1.5rem 1.5rem` body padding.
- **Field component spec.** New `Field` entry in `DESIGN-SYSTEM.md` § 6 and `shadcn-customizations.yaml`. Wrapper pattern for label + input + description + error. Includes select (pill-shaped) and textarea (`rounded-xl`) sub-variants, error ring at 25% destructive.
- **Icons demo section in `index.html`.** Live demos for all three icon contexts (inline/toolbar, quick-action tile, navigation) with dark mode callout box explaining `currentColor` behavior.
- **Icon dark mode guidelines in `DESIGN-SYSTEM.md` § 8.** New "Dark Mode" subsection with do/don't table, explanation of why `currentColor` works across modes, and common dark mode icon bugs.
- **Demo sections in `index.html`.** Added live Chart (bar chart + color reference), Card with Image (3 variants), and Field (email, password/error, select, textarea) demos to the Maia Components section.
- **Dark mode shadow overrides.** Added `.dark` box-shadow rules for `.maia-chart`, `.maia-card-image`, `.maia-field-select:focus`, `.maia-field-textarea:focus`.

### Changed
- **Maia radius table.** Added Card with Image, Chart, Select, and Textarea rows.
- **Component spacing table.** Added Chart, Card (image), Field, and Textarea rows.

---

## [2026.02.10] — 2026-02-25

### Added
- **Icon color & background guide.** New subsection in `DESIGN-SYSTEM.md` § 8 (Icons) documenting four icon contexts (inline/toolbar, quick-action tile, primary FAB, navigation) with prescribed color, background, size, and stroke-weight for each. Six rules: one treatment per context, `currentColor` by default, neutral backgrounds for containers, brand only by explicit design, consistent sizing, consistent stroke weight.

### Changed
- **`example-mobile.html` quick-action icons standardized.** All four icons (Add Task, Schedule, Focus, Reports) now use the same treatment:
  - Background: `color-mix(in srgb, var(--muted-foreground) 10%, transparent)` (was mixed: `--primary` 10%, `--brand-highlight-grass-green` 12%, `--brand-highlight-dark-green` 12%, `--muted-foreground` 10%).
  - Stroke: `currentColor` (was mixed: `currentColor`, `var(--brand-highlight-grass-green)`, `var(--brand-highlight-grass-green)`, `currentColor`).
  - Stroke-width: all `2` (was mixed: `2.2`, `2`, `2`, `2`).

---

## [2026.02.9] — 2026-02-25

### Changed
- **Brand badge variants — increased visual distinction.** The three brand badge tiers (light-green, grass-green, dark-green) were nearly identical; now form a clear soft → mid → bold progression.
  - `maia-badge-light-green`: bg `15%` → `25%` light-green, text `--brand-highlight-grass-green` → `--brand-highlight-dark-green`, border `30%` → `40%`.
  - `maia-badge-grass-green`: unchanged (mid tier baseline).
  - `maia-badge-dark-green`: bg `15% dark-green` → solid `--brand-highlight-dark-green`, text `--brand-highlight-grass-green` → `--brand-highlight-light-green`, border solid.
- Updated in `index.html`, `example-mobile.html`, and `components/shadcn-customizations.yaml`.

---

## [2026.02.8] — 2026-02-25

### Added
- **Color usage philosophy — 3-tier guideline.** Documented in `DESIGN-SYSTEM.md` (new "Color Usage Philosophy" section with tier table), `tokens/brand-colors.yaml` (new philosophy block), and `CLAUDE.md` (new cardinal rule #8):
  - **Tier 1 — Neutrals (default):** surfaces, greys, `--foreground`, `--muted-foreground`, `--border`. Use for the vast majority of UI.
  - **Tier 2 — Brand greens (purposeful):** may be decorative but must serve a purpose (identity, emphasis, hierarchy).
  - **Tier 3 — Non-brand colors (functional only):** `--destructive` etc. Only when color conveys meaning (errors, warnings). Never decorative.

### Changed
- **`example-mobile.html` updated to follow color guideline:**
  - Priority dots `.p-med`: `--brand-highlight-light-green` → `--muted-foreground` (functional indicator, not brand expression).
  - Priority dots `.p-low`: `--brand-highlight-grass-green` → `--border` (neutral for low priority).
  - "View all" link `.section-hdr-link`: `--brand-highlight-grass-green` → `--muted-foreground` (utility link, not brand accent).
  - Active stat value: removed inline `color:var(--brand-highlight-grass-green)` (stat number, not brand expression).
  - Reports quick-action icon: arbitrary `oklch(0.5 0.15 80)` stroke → `currentColor`; bg `--brand-highlight-light-green` → `--muted-foreground` at 10%.
  - Success toast checkmark: arbitrary `oklch(0.58 0.18 145)` → `var(--brand-highlight-grass-green)`.

---

## [2026.02.7] — 2026-02-25

### Changed
- **Swatch display names updated in `index.html`.** Visible swatch labels in both light and dark highlight sections renamed: "Yellow" → "Light Green", "Blue" → "Grass Green", "Magenta" → "Dark Green" (lines 968–978).
- **Glow card updated in `index.html`.** Text changed from "brand blue" to "brand grass green"; hover glow `rgba(43,195,255,...)` → `rgba(61,198,131,...)` to match `--brand-highlight-grass-green` (#3DC683).
- **Badge list text updated in `index.html`.** Mobile example component list changed from "yellow / blue / magenta / default" to "light green / grass green / dark green / default".

### Fixed
- **Dark-green text visibility in badges.** `.maia-badge-dark-green` text `color` changed from `var(--brand-highlight-dark-green)` (#15552E) to `var(--brand-highlight-grass-green)` (#3DC683) so text remains visible on dark backgrounds.
- **Light-green badge text visibility.** `.maia-badge-light-green` text `color` changed from `var(--brand-highlight-light-green)` (#B9F7CE) to `var(--brand-highlight-grass-green)` (#3DC683) so text remains visible on light backgrounds.
- **Hero accent-dark-green visibility.** `.hero-title .accent-dark-green` `color` changed from `var(--brand-highlight-dark-green)` to `var(--brand-highlight-grass-green)` to ensure readability in dark mode.

---

## [2026.02.6] — 2026-02-25

### Changed
- **Brand highlight palette replaced.** Old yellow/blue/magenta → new green palette, same values for light and dark mode:
  - `--brand-highlight-yellow` (#FFD400 light / #F9DE0A dark) → `--brand-highlight-light-green` (#B9F7CE)
  - `--brand-highlight-blue` (#139CFF light / #2BC3FF dark) → `--brand-highlight-grass-green` (#3DC683)
  - `--brand-highlight-magenta` (#FF68E3 light / #FF68FF dark) → `--brand-highlight-dark-green` (#15552E)
- **Updated files:** `tokens/brand-colors.yaml`, `tokens/colors.css`, `DESIGN-SYSTEM.md`, `components/shadcn-customizations.yaml`, `index.html`, `example-mobile.html`.
- **Tailwind v4 `@theme inline` mapping** updated to reference new variable names in `tokens/colors.css`.
- **Badge CSS classes renamed:** `.maia-badge-yellow` → `.maia-badge-light-green`, `.maia-badge-blue` → `.maia-badge-grass-green`, `.maia-badge-magenta` → `.maia-badge-dark-green`.
- **Dark-green readability fix.** Where `--brand-highlight-dark-green` (#15552E) would be invisible as text on dark backgrounds, `--brand-highlight-grass-green` (#3DC683) is used instead.

---

## [2024.02.5] — 2026-02-24

### Changed
- **Section spacing increased.** All section tokens bumped up one scale step for more generous vertical rhythm:
  - `section-sm`: 32px → 48px (tw `8` → `12`)
  - `section-md`: 48px → 64px (tw `12` → `16`)
  - `section-lg`: 80px → 96px (tw `20` → `24`)
  - `section-xl`: 96px → 128px (tw `24` → `32`)
- **h1 size increased.** Default h1 from `2.25rem` (36px) to `2.75rem` (44px).

### Added
- `32` (8rem / 128px) added to base spacing scale to support new `section-xl`.

---

## [2024.02.4] — 2026-02-24

### Added
- **Spacing tokens** (`tokens/spacing.yaml`) — full 4px-grid scale, semantic tokens, component spacing map, and guidelines.
- Spacing section (Section 7) added to `DESIGN-SYSTEM.md`.
- Spacing reference cards added to `index.html` demo page.

---

## [2024.02.3] — 2026-02-24

### Changed
- **Light-mode background** now uses brand surface `#FAFAFA` (`--brand-surface`) instead of pure white.
- Dark-mode hover box-shadows fixed to be visible against dark backgrounds.

---

## [2024.02.2] — 2026-02-24

### Added
- **Mobile example page** (`example-mobile.html`) — Focus task app demonstrating Maia components at mobile viewport.
- Mobile example embedded as Section 07 in `index.html`.
- Interactive hover states on all Maia component demos (animated color shifts, GSAP physics).

---

## [2024.02.1] — 2026-02-24

### Changed
- **Maia style + Gray theme applied.** OKLCH color values updated to match exact shadcn source.
- Maia component-level details added (border radius, ring borders, pill inputs).
- Typography configured: Geist Sans (body), Poppins (h1–h4), Geist Mono (code).
- Hugeicons set as default icon library.
- Large radius (`--radius: 0.875rem`) applied.

### Added
- `index.html` — full design system showcase page with live component demos and GSAP animations.

---

## [2024.02.0] — 2026-02-24

### Added
- **Initial design system reference bank.**
- `CLAUDE.md` — LLM quick-start guide.
- `DESIGN-SYSTEM.md` — master specification (colors, typography, motion, components, assets).
- `tokens/colors.css` — CSS variables (shadcn Gray theme + brand colors).
- `tokens/brand-colors.yaml` — brand color palette with usage rules.
- `tokens/motion.yaml` — duration, easing, and stagger tokens.
- `animations/presets.js` — GSAP animation presets (entrance, exit, hover, scroll, logo).
- `animations/scroll-triggers.js` — GSAP ScrollTrigger factory functions.
- `animations/transitions.css` — CSS-only transition utilities.
- `components/shadcn-customizations.yaml` — Maia style overrides from shadcn defaults.
- `assets/logos/README.md` — logo variants, sizes, naming conventions.
- `docs/DECISIONS.md` — design decision log.
