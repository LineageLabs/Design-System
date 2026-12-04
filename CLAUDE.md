# CLAUDE.md — LLM Quick-Start

> Read this file first when working on any project that uses this design system.

## What This Is

A reference bank — NOT a custom design system. **shadcn/ui is the design system.**
This repo documents our brand colors, animation standards (GSAP), component customizations,
and logo assets so every project stays consistent.

## Theme Configuration

| Setting | Value |
|---------|-------|
| **Style** | Maia — Soft and rounded, generous spacing |
| **Base Color** | Gray — Blue-tinted neutrals |
| **Radius** | Large (`--radius: 0.875rem`) |
| **Body Font** | System UI (native font stack) |
| **Display / H1 Font** | Lora (h0, h1, and display-level text — serif; italic for `<em>` emphasis only) |
| **Headline Font** | Poppins (h2–h4 and section-level elevated text) |
| **Icons** | Lucide (brand marks: Simple Icons) |
| **Font delivery** | Self-hosted from `fonts/` — no Google Fonts (`fonts/README.md`) |

## Cardinal Rules

The same ten rules, in the same order, open `DESIGN-SYSTEM.md` §1. Keep the two lists in step, and cite a rule by its name as well as its number.

1. **Use shadcn/ui as-is.** Install via their CLI. Use the **Gray** base color theme with **Maia** style. Do not rebuild components from scratch. Where this repo ships a primitive in `components/ui/`, use that one.
2. **Brand colors are additive.** They do NOT replace `--primary`, `--background`, or any shadcn semantic token. Apply them only when the design explicitly calls for brand colors.
3. **System UI for body and utility; Lora or Poppins for anything elevated above body.** System UI covers paragraphs, subtitles, nav links, buttons, inputs, labels, badges, captions. Any text that commands structural hierarchy — card titles, section headings, prominent display figures, hero headlines — should use Poppins (section-heading level, h2–h4) or Lora (display level, h0–h1). Do not default to bold System UI where a heading font should speak. All three families may coexist on one screen. **Lora headings are upright; italic is for emphasis only** — a word or two inside a display headline, as `<em>`, set in the real Lora italic face that `fonts/fonts.css` ships (never a synthetic slant, never a whole headline, never on Poppins h2–h4). See DESIGN-SYSTEM.md §2 "Lora italic".
4. **Lucide for icons.** Use `lucide-react` (React) or `@lucide/svelte` (Svelte) as the default icon library — it is also what shadcn/ui ships with, so there is no second icon dependency. In Svelte, import per icon (`@lucide/svelte/icons/sun`), not from the barrel. Lucide carries no brand/vendor logos by design: those come from `simple-icons`, wrapped once per app, and only for glyphs that genuinely are somebody's brand. Stroke weight is Lucide's default of `2` everywhere — vary size, not weight.
5. **GSAP for animation.** Use the presets in `animations/presets.js`. Do not invent new easing or duration values — use the tokens in `tokens/motion.yaml`.
6. **Respect reduced motion.** Every GSAP animation must check `prefers-reduced-motion` and fall back to instant or no animation.
7. **Never edit shadcn source in an app.** Customise through CSS variable overrides, Tailwind utility composition, or wrapper components. The primitives in this repo's `components/ui/` are our customised copies and the single place they are changed; a consuming app never edits its vendored copy or a component it installed with the shadcn CLI.
8. **Minimal color by default.** Use surfaces, greys, and neutrals (`--foreground`, `--muted-foreground`, `--border`) for the majority of the UI. Non-brand colors (e.g. red) should only appear when they add functional value (errors, warnings, destructive actions). Brand greens may be decorative but must still be purposeful — don't scatter color without intent.
9. **Prevent mobile overflow.** Minimum supported viewport: 320px. Apply global resets (`html { overflow-x: clip }`, `body { overflow-wrap: break-word }`, `img/video/svg { max-width: 100% }`). Wrap all tables in `.table-scroll` containers. Use `minmax(min(Xpx, 100%), 1fr)` for auto-fill grids. Clamp overlay widths (tooltips, toasts, popovers) to `calc(100vw - 3rem)`. Never use `height` + `overflow: hidden` on content containers — use `min-height`. Slides/carousels must `overflow-y: auto` on mobile. Use `dvh` not `vh`.
10. **Shape says what it is.** Software (tools, apps, frameworks, products) sits in a rounded-square logo tile; participants (people, builders, organizations) are always circles. Never round a software logo or square off an avatar. See DESIGN-SYSTEM.md §11 "Entity Shapes".

## Key Files (read in this order)

| Priority | File | What It Contains |
|----------|------|-----------------|
| 1 | `DESIGN-SYSTEM.md` | Full specification — colors, typography, motion, component rules, assets |
| 2 | `tokens/colors.css` | Copy-paste CSS variables (shadcn Gray theme + brand color block) |
| 3 | `tokens/brand-colors.yaml` | Brand color palette with strict usage rules |
| 4 | `tokens/motion.yaml` | Duration, easing, and stagger tokens |
| 5 | `tokens/spacing.yaml` | Spacing scale, semantic tokens, component spacing, guidelines |
| 6 | `tokens/breakpoints.yaml` | Breakpoint scale, responsive rules, container behavior, grid patterns |
| 7 | `animations/presets.js` | GSAP animation presets — entrance, exit, hover, scroll, logo |
| 8 | `animations/scroll-triggers.js` | GSAP ScrollTrigger pattern factories |
| 9 | `components/shadcn-customizations.yaml` | What we change from shadcn defaults |
| 10 | `assets/logos/README.md` | Logo variants, sizes, naming conventions |
| 11 | `CHANGELOG.md` | Version history — what changed and when |

## Changelog Rule

**Every change to this design system must be logged in `CHANGELOG.md`.**

When you modify any file in this repo (tokens, animations, components, docs, assets, demo pages), you must also update `CHANGELOG.md` following this process:

1. **Determine the version.** Versions use `YYYY.MM.patch` format. Increment the patch number from the latest entry (e.g. if the last version is `2024.02.5`, the next is `2024.02.6`). If the month has changed, reset the patch to `0`.
2. **Add a new entry at the top** (below the header, above the previous entry) with this format:
   ```markdown
   ## [YYYY.MM.patch] — YYYY-MM-DD

   ### Added / Changed / Removed
   - **Brief title.** Specific details of what changed, including old → new values where applicable.
   ```
3. **Categorize entries** using [Keep a Changelog](https://keepachangelog.com/) sections: `Added`, `Changed`, `Removed`, `Fixed`.
4. **Be specific.** Include token names, file paths, old vs new values. Someone scanning the log should understand exactly what changed without reading diffs.
5. **One entry per commit.** Each commit that touches design system files gets its own changelog version entry.
6. **A version is used once.** Two branches can pick the same "next patch". Before merging, re-check your number against `main` and take the next free one; entries stay in descending date order.

## Starting a New Project

```bash
# 1. Set up your framework (Next.js, Vite, etc.)
# 2. Install shadcn/ui with Gray base color, Maia style
npx shadcn@latest init  # Choose: Gray base color, Maia style
#    ⚠ Svelte: use shadcn-svelte instead — https://www.shadcn-svelte.com/
#      npx shadcn-svelte@latest init
# 3. Install dependencies
npm install gsap lucide-react simple-icons
#    ⚠ Svelte: use @lucide/svelte instead of lucide-react
#      (import per icon: @lucide/svelte/icons/<kebab-name>)
#    simple-icons is brand/vendor logos only — Lucide ships none
# 4. Add Lora + Poppins — SELF-HOSTED, never Google Fonts (DS §2 Rule 6)
#    @import "./design-system/fonts/fonts.css" in your global stylesheet
#    (+ fonts/fonts-mono.css, JetBrains Mono, if the app renders code
#       or imports components/blueprint.css)
# 5. Copy tokens/colors.css into your global stylesheet
# 6. Set Lora on h0/h1 and Poppins on h2-h4 in your CSS
# 7. Import animation presets where needed
import { ENTRANCE, EXIT, HOVER } from "@/design-system/animations/presets";
```
