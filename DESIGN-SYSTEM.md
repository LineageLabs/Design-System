# Design System — Master Reference

> **shadcn/ui IS the design system.** This repo documents what we add on top:
> brand colors, GSAP animation presets, component customizations, and logo assets.

---

## 1. Foundation

| Layer | Tool | Reference |
|-------|------|-----------|
| **UI Components** | [shadcn/ui](https://ui.shadcn.com/) — Maia style, Gray base color | Install per their CLI docs. Use as-is. |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) (v4, OKLCH) | Comes with shadcn. Use their utilities. |
| **Animation** | [GSAP v3](https://gsap.com/docs/v3/) | `npm install gsap`. Use our presets. |
| **Color Format** | OKLCH | Current shadcn/Tailwind v4 standard. |
| **Body Font** | System UI (native font stack) | Default for all body text, UI elements. No install required. |
| **Display / H1 Font** | [Lora](https://fonts.google.com/specimen/Lora) | Serif. Used for h0 and h1 only. |
| **Headline Font** | [Poppins](https://fonts.google.com/specimen/Poppins) | Sans-serif. Used for h2–h4 only. |
| **Icons** | [Lucide](https://lucide.dev/) | Default icon library. |
| **Brand marks** | [Simple Icons](https://simpleicons.org/) | Third-party logos only — Lucide ships none. |
| **Border Radius** | Large (`--radius: 0.875rem`) | Maia style — soft and rounded. |

### Framework Variants

The table above assumes a React-based project. For other frameworks, swap the framework-specific packages:

| Framework | UI Components | Icons |
|-----------|--------------|-------|
| **React** (default) | [shadcn/ui](https://ui.shadcn.com/) — `npx shadcn@latest init` | `npm install lucide-react` |
| **Svelte** | [shadcn-svelte](https://www.shadcn-svelte.com/) — `npx shadcn-svelte@latest init` | `npm install @lucide/svelte` |

Brand marks come from the framework-agnostic `simple-icons` package in either case (see §9).

Everything else — CSS tokens, GSAP, fonts, Tailwind — is framework-agnostic and requires no changes.

### Theme Configuration

Generated from: `shadcn/create`

| Setting | Value |
|---------|-------|
| Base | Radix |
| Style | **Maia** — Soft and rounded, generous spacing |
| Base Color | **Gray** — Blue-tinted neutral (hue ~262 OKLCH) |
| Theme | Gray |
| Font | System UI (body) + **Lora (h0–h1)** + **Poppins (h2–h4)** |
| Icon Library | Lucide |
| Radius | Large (`0.875rem`) |
| Menu Accent | Subtle |
| Menu Color | Default |

### Cardinal Rules

The same ten rules, in the same order, are in `CLAUDE.md`, which carries the longer wording. Keep the two lists in step, and cite a rule by its name as well as its number.

1. **Use shadcn/ui as-is.** Gray base color, Maia style. Don't rebuild components from scratch; where this repo ships a primitive in `components/ui/`, use that one.
2. **Brand colors are additive.** Never replace semantic tokens (`--primary`, `--background`, etc.) with brand colors. Apply `--brand-*` properties only when explicitly specified.
3. **System UI for body, Lora for h0–h1, Poppins for h2–h4.** h0 is Lora 400 (display); h1 is Lora 700. h2–h4 use Poppins 600–800. Body/UI uses the native system font stack — no install required.
4. **Use Lucide.** Default icon set for all UI elements and illustrations. Brand/vendor logos — which Lucide deliberately excludes — come from Simple Icons.
5. **GSAP for motion.** Use presets from `animations/presets.js`. Don't invent new durations/easings.
6. **Respect reduced motion.** Every animation checks `prefers-reduced-motion`.
7. **Never edit shadcn source in an app.** Customise via CSS overrides, Tailwind composition, or wrapper components. The primitives in this repo's `components/ui/` are our customised copies and the single place they are changed; a consuming app never edits its vendored copy or a component it installed with the shadcn CLI.
8. **Minimal color by default.** Surfaces, greys and neutrals for most of the UI; other colors only where they carry meaning. See §3.
9. **Prevent mobile overflow.** Minimum supported viewport is 320px. See §8.
10. **Shape says what it is.** Software (tools, apps, products) sits in a rounded square; participants (people and organizations) are always circles. See §11 "Entity Shapes".

---

## 2. Typography

### Font Stack

| Role | Font Family | Weight Range | Usage |
|------|-------------|-------------|-------|
| **Display** (h0) | `"Lora", Georgia, serif` | 400 | Hero / landing display text — huge, light-weight |
| **H1** | `"Lora", Georgia, serif` | 700 | Page-level titles and hero headings |
| **Display emphasis** (`<em>` inside h0 / h1) | `"Lora", Georgia, serif` — *italic* | 400–700 | A word or two of a display headline, in the real Lora italic face — see "Lora italic" below |
| **Display alt** (h0-alt) | `"Poppins", sans-serif` | 300 | Alternate hero display — Poppins light, same sizing as h0 |
| **H1 alt** (h1-alt) | `"Poppins", sans-serif` | 300 | Alternate page title — Poppins light, same sizing as h1 |
| **Headlines** (h2–h4) | `"Poppins", sans-serif` | 600–800 | Section headers, card titles, sub-headings |
| **Body / UI** | `system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol"` | 400–700 | All body text, buttons, inputs, labels, navigation |
| **Code** | `"JetBrainsMono Nerd Font", "JetBrains Mono", ui-monospace, SFMono-Regular, Consolas, monospace` | 400–500 | Code blocks, inline code, terminal (`code`, `pre`, `kbd`, `samp`), and the optional blueprint module's `.mono-label` eyebrows, `.mono-code`, `.hex-plus` |

**The code font is JetBrains Mono.** The stack names the Nerd Font build first: the same typeface patched with icon glyphs. A browser uses it where the visitor has it installed. It is not shipped, because it costs about 1 MB a style for glyphs code samples do not use; everyone else gets the self-hosted JetBrains Mono in `fonts/fonts-mono.css`, whose letters are identical. Do not put Nerd Font icon glyphs in page content: they render only for visitors who have the font.

### Installation

Fonts are **self-hosted** from `fonts/` — never loaded from Google Fonts (Rule 6). Import the
declarations from the app's global stylesheet; the bundler hashes the `.woff2` files into its
immutable asset directory. `fonts/README.md` has provenance, subsets, licences and the refresh recipe.

```css
/* Lora (h0, h1 — upright + italic) + Poppins (h2–h4, h0-alt, h1-alt) */
@import "./design-system/fonts/fonts.css";
/* JetBrains Mono — when the app renders code or imports components/blueprint.css */
@import "./design-system/fonts/fonts-mono.css";
```

Static HTML links the stylesheet instead: `<link rel="stylesheet" href="fonts/fonts.css">`.
Preload the one or two files the first viewport needs (usually Lora upright + italic, latin):
`<link rel="preload" as="font" type="font/woff2" crossorigin href="…/lora-latin-normal.woff2">`.

### CSS Setup

```css
body {
  font-family: system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}

h1 {
  font-family: "Lora", Georgia, serif;
  font-weight: 700;
}

h2, h3, h4 {
  font-family: "Poppins", sans-serif;
}

.h0 {
  font-family: "Lora", Georgia, serif;
  font-weight: 400;
  font-size: clamp(3.5rem, 8vw, 6rem);
  line-height: 1.0;
  letter-spacing: -0.03em;
}

/* Poppins Light alternates — same sizing as h0/h1, different personality */
.h0-alt {
  font-family: "Poppins", sans-serif;
  font-weight: 300;
  font-size: clamp(3.5rem, 8vw, 6rem);
  line-height: 1.0;
  letter-spacing: -0.03em;
}
.h1-alt {
  font-family: "Poppins", sans-serif;
  font-weight: 300;
  font-size: clamp(2rem, 4vw, 2.75rem);
  line-height: 1.2;
}
```

### Lora italic

Display headlines may carry **italic emphasis on a word or two** — `Agent tools you can <em>actually
trust.</em>` — set in the **real Lora italic face** that `fonts/fonts.css` ships (`font-style: italic`,
variable 400–700). The rules:

- The heading itself stays upright (`.h0` / `h1` declare `font-style: normal`); only the `<em>` is italic.
- Emphasis is a word or two, never the whole headline, and never on `h2`–`h4` (Poppins ships upright only).
- `<em>` is the element — it is semantic emphasis, so no `<i>` or an italic utility class.
- Do not synthesise: if a page loads Lora, it loads both the upright and the italic file. A synthetic
  slant (the browser skewing the upright) is what this rule replaces.

```html
<h1 class="h0">A catalogue that filters slop <em>at the source.</em></h1>
```

> **`.h0` is the canonical display-scale class.** A `.hero-title` class was used in earlier project files; as of `[2026.02.19]` it was aligned to identical values as `.h0` and is no longer part of the design system. In all new code, use `.h0` directly.

```css
h1 {
  font-size: clamp(2rem, 4vw, 2.75rem);   /* 32px → 44px */
}

h2 {
  font-size: clamp(1.5rem, 3vw, 1.75rem); /* 24px → 28px */
}

code, pre, kbd, samp {
  font-family: "JetBrainsMono Nerd Font", "JetBrains Mono", ui-monospace, SFMono-Regular, Consolas, monospace;
}
```

### Headline punctuation

A full stop belongs on a **sentence-headline** and never on a **label**.

| Text | Full stop | Examples |
|---|---|---|
| A headline that reads as a sentence or a claim | Yes, inside the `<em>` when the emphasis ends the line | "Agent tools you can *actually trust.*", "The people behind the *agent stack.*" |
| A short label: section title, eyebrow, card title, nav item, button | Never | "Featured tools", "Browse by kind", "Known for" |

Apply it on every page of a product: a mix of "Featured tools." and "Featured builders" reads as a typo. Labels are **sentence case** ("Data wrangling", not "Data Wrangling" or a raw slug like `data-wrangling`); only eyebrows are uppercase, and they get that from CSS, not from the source text.

### Font Usage Rules

These rules define which elements are permitted to use each font family. Font families are used purposefully by role — not for arbitrary visual contrast. Visual hierarchy within a family is built through weight, size, colour, and spacing.

#### Rule 1 — Font Family Roles

Any screen may use up to all three families when the content hierarchy genuinely requires it. A family enters only when an element in its designated role is present on that screen — it does not appear decoratively. Monospace is always permitted for code elements and is excluded from the count.

| Family | Role | Scale |
|--------|------|-------|
| System UI | Body text + utility | Paragraphs, subtitles, nav links, button text, inputs, labels, badge text, captions, tooltips |
| Lora | Display / major headline | `h1`, `.h0`, and any text playing an equivalent display-level role |
| Poppins | Section headings | `h2`, `h3`, `h4`, and any text playing an equivalent section-title role |

```
✅ System UI only — screen with no content above body scale
✅ System UI + Lora — screen with an h1 or .h0, no section headings
✅ System UI + Lora + Poppins — landing page with h1 hero + h2 section titles
❌ Lora on a nav label — nav links are body/utility scale
❌ System UI on a card title at 1.25rem / 700 — heading-level content, use Poppins
```

**One exception: a person's name on a profile card is set in Lora.** The name is the display line of that card, the way an `h1` is the display line of a page, and the serif separates a person from the Poppins titles of the software cards beside it. The element stays an `h3` (heading level is semantic, the font is the role). This applies to the name on a profile card and to the letter headings of an A–Z directory list, and to nothing else: tool, product and section card titles stay Poppins. See §6 "Profile Card".

#### Rule 2 — Elevated Text Uses Heading Fonts; Body Text Does Not

Lora and Poppins belong to text that commands hierarchy — headings, section titles, card titles, prominent display figures. System UI belongs to text at body scale: paragraphs, subtitles, nav links, buttons, labels, badges. The critical anti-pattern in both directions: bolding up a System UI element where a heading font should speak, or scattering Poppins/Lora into body copy for decorative emphasis. If text is asserting structural importance through size and weight, it should speak in the heading font for its level.

```
✅ <h3 class="card-title">Recent Payments</h3>       — Poppins via h3, structural heading
✅ Large stat "2.4M ARR" as display figure            — Poppins (section-heading scale)
✅ Paragraph description below the stat              — System UI
❌ .card-title { font-size:1.1rem; font-weight:700; } — heading-level content left in System UI
❌ em, strong { font-family: "Poppins"; }             — inline emphasis is not a heading
```

#### Rule 3 — Hierarchy Within System UI (Body and Utility Scale)

At body and utility scale — labels, captions, small kickers, metadata — System UI covers all hierarchy needs without switching family. Achieve contrast through **weight, size, colour, and spacing**. System UI weight range: `400` (body copy), `500` (secondary labels), `600` (button text, input values), `700` (strong emphasis, small kickers). `--muted-foreground` colour and `text-transform: uppercase; letter-spacing` carry additional contrast for the smallest labels.

```
✅ .kicker { font-size: 0.65rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.08em; }
   — small metadata label, System UI is correct at this scale
❌ .kicker { font-family: "Poppins"; font-size: 0.65rem; }
   — a 0.65rem label does not warrant a display font
```

#### Rule 4 — System UI is the Body and Utility Font

System UI covers all text at body scale and below, and all purely functional/utility elements regardless of size: paragraph text, descriptive subtitles, nav links, button text, input text and placeholders, form labels, badge and chip text, toast text, captions, tooltips, and metadata labels.

Text that rises above body level — through prominent size, display weight, or structural role (titling a section, heading a card, leading a slide, anchoring a stat block) — should use **Poppins** (section-heading level) or **Lora** (display/hero level) rather than a heavier or larger System UI weight. The threshold question is: *is this text asserting hierarchy over the content that follows it?* If yes, it belongs in a heading font.

```
✅ Nav links, button text, input labels, badge text    — System UI (utility scale)
✅ Card title "Recent Payments" as <h3>               — Poppins (section heading)
✅ Dashboard stat "2.4M" displayed large               — Poppins (display-level figure)
✅ Hero headline "Payments that feel human."           — Lora (h1, display level)
❌ .section-title { font-size:1.1rem; font-weight:700; font-family: system-ui; }
   — heading-level content should speak in Poppins, not bold System UI
```

#### Rule 5 — Web Font Loads Must Be Justified

Every font family an app declares (the `fonts/fonts.css` import, or a `next/font` import) must be actively used by at least one visible semantic element. A declared `@font-face` costs nothing until a matching family is rendered, so the rule bites on what a page *renders*: if no `h2`–`h4` appears on a standalone screen, nothing on it should set Poppins; if no `h1` or `.h0` appears, nothing should set Lora. Import `fonts/fonts-mono.css` (JetBrains Mono) only in an app that renders code or imports `components/blueprint.css`. On the design system reference page (which demonstrates the full type scale), all families may be loaded.

```
✅ example-mobile.html: renders Lora only — h1 greeting present, no h2–h4 on screen
❌ example-mobile.html: styles a label in Poppins even though no h2–h4 appears — a wasted font download
```

#### Rule 6 — Fonts Are Self-Hosted

Web fonts ship from `fonts/` on the app's own origin. **Never add a `fonts.googleapis.com` / `fonts.gstatic.com` `<link>` or `preconnect`.** A Google Fonts load sends every visitor's IP address and user agent to Google before any consent — held to breach the GDPR in LG München I, 20 January 2022 (3 O 17493/20) — and buys nothing in return: browsers partition caches per site, so the shared CDN never hits, while the request adds two third-party connections and a render-blocking stylesheet. A privacy policy can then also state truthfully that typefaces load from the site itself.

```
✅ @import "./design-system/fonts/fonts.css";  →  hashed .woff2 files under /_app/immutable/
❌ <link href="https://fonts.googleapis.com/css2?family=Lora…" rel="stylesheet">
```

---

## 3. Brand Colors

> **Rule:** These do NOT replace shadcn tokens. They are additional `--brand-*` CSS
> custom properties used only when a design explicitly calls for brand treatment.

### Two-Tier Token System

Brand colors use a **two-tier** structure so every unique hex has its own unambiguous name:

| Tier | Naming | Defined in | Behaviour |
|------|--------|-----------|-----------|
| **Primitive** | `--brand-offset-green-light`, `--brand-offset-green-dark` | `:root` only, never redefined | Always resolves to that exact hex regardless of colour mode. Use when an element is always on a dark/light surface with no `.dark` ancestor (e.g. a forced-dark card, logo variants). |
| **Semantic / adaptive** | `--brand-offset-green` | `:root` + `.dark` override | References the appropriate primitive via `var()`. Automatically switches with `.dark`. Use for the majority of UI. |

Colors that are **identical** in both modes (`--brand-highlight-navy`, `--brand-highlight-light`, `--brand-offset-yellow`) are not split — they are single literal-hex variables with no primitive/dark variant.

### Surfaces

| Name | Hex (light) | Hex (dark) | Adaptive variable | Primitive variables |
|------|-------------|-----------|-------------------|----------------------|
| Background | `#E8E5DE` | `#0E1233` | `--brand-surface` | `--brand-surface-light` / `--brand-surface-dark` |

> **`--background` uses brand surfaces.** In light mode `--background: #E8E5DE` (= `--brand-surface-light`). In dark mode `--background: #0E1233` (= `--brand-surface-dark`).

### Highlights (same hex in both modes — no split)

| Color | Hex | CSS Variable |
|-------|-----|-------------|
| Navy | `#0E1233` | `--brand-highlight-navy` |
| Light | `#FAFAFA` | `--brand-highlight-light` |

### Offset Accents

| Color | Hex (light) | Hex (dark) | Adaptive variable | Primitive variables |
|-------|-------------|-----------|-------------------|----------------------|
| Lavender | `#7267E2` | `#B4AFE7` | `--brand-offset-lavender` | `--brand-offset-lavender-light` / `--brand-offset-lavender-dark` |
| Green | `#A0D246` | `#D5FD8D` | `--brand-offset-green` | `--brand-offset-green-light` / `--brand-offset-green-dark` |
| Yellow (all modes) | `#F8BC4D` | — | `--brand-offset-yellow` | — |
| Coral | `#FF7236` | `#FF814C` | `--brand-offset-coral` | `--brand-offset-coral-light` / `--brand-offset-coral-dark` |
| Blue | `#006CDB` | `#2886E6` | `--brand-offset-blue` | `--brand-offset-blue-light` / `--brand-offset-blue-dark` |

### Text contrast

**Floor: 4.5:1 for text in both modes (3:1 for text ≥ 24px, or ≥ 18.66px bold), and 3:1 for focus rings.** Measure against the surface the text actually sits on: the sand `--background`, a white `--card`, `--muted`, or an accent tint.

- **`--muted-foreground` is one step darker than shadcn Gray in light mode** (`oklch(0.48 0.027 264.364)`, not `0.551`). shadcn's gray reads 3.8:1 on the sand base; this one reads 5.2:1 on the base and 6.5:1 on a card. Dark mode keeps shadcn's value (7.0:1).
- **`--ring` in light mode is `oklch(0.551 0.027 264.364)`** (shadcn ships `0.707`, which reads 2.1:1 on the sand base). `--sidebar-ring` follows it.
- **Text in an offset accent uses the accent ink, never the raw offset.** The offsets are fills; raw green and yellow read 1.7:1 as text on a white card, coral 2.7:1. Use `--brand-ink-*` (Tailwind: `text-brand-ink-*`), each a `color-mix` of the offset toward `--foreground`, so it darkens in light and lightens in dark:

| Ink | Mix | Light: base / card | Dark: base / card |
|-----|-----|--------------------|-------------------|
| `--brand-ink-lavender` | lavender 60% | 7.0 / 8.8 | 11.8 / 11.5 |
| `--brand-ink-green` | green 45% | 5.4 / 6.8 | 16.6 / 16.2 |
| `--brand-ink-yellow` | yellow 45% | 5.3 / 6.7 | 14.0 / 13.6 |
| `--brand-ink-coral` | coral 50% | 6.4 / 8.0 | 11.3 / 11.0 |
| `--brand-ink-blue` | blue 60% | 7.6 / 9.6 | 8.4 / 8.2 |

Each ink also clears 6:1 on its own 13% tint (a badge: `background: color-mix(in srgb, var(--brand-offset-X) 13%, transparent); color: var(--brand-ink-X)`).
- **Navy text is light-mode only.** An eyebrow or label inked in `--brand-highlight-navy` disappears on the dark base (1.03:1); in `.dark`, switch it to `--muted-foreground`.
- **Don't dim text with opacity** (`opacity-70`, `text-foreground/70`) to make it secondary: it lands under the floor. Use `--muted-foreground`.
- **Focus is an outline, not a box-shadow.** Forced-colors (high-contrast) mode drops box-shadows, so a shadow-only focus ring vanishes. Use `outline: 2px solid var(--ring)`.
- **Exempt:** disabled controls, and text that is part of a logo.

### Color Usage Philosophy

> **Keep it minimal.** The UI should be mostly neutral. Color is intentional, not decorative noise.

| Tier | Colors | Rule |
|------|--------|------|
| **1. Neutrals (default)** | `--foreground`, `--muted-foreground`, `--border`, `--background`, surfaces, greys | Use for the vast majority of UI. Text, borders, backgrounds, cards, dividers. |
| **2. Brand highlights (purposeful)** | `--brand-highlight-navy`, `--brand-highlight-light` | May be decorative (avatars, badges, accents) but must still serve a purpose — identity, emphasis, or visual hierarchy. Don't scatter brand color without intent. |
| **3. Offset accents (sparing)** | `--brand-offset-lavender`, `--brand-offset-green`, `--brand-offset-yellow`, `--brand-offset-coral`, `--brand-offset-blue` | Use one per composition maximum. Each must earn its place — never two offsets competing in the same section. |
| **4. Non-brand colors (functional only)** | `--destructive` (red), any other non-neutral color | Only when the color itself conveys meaning: errors, warnings, destructive actions, overdue states. Never purely decorative. |

### When to Use Brand Colors

- Hero sections, marketing pages — brand highlights on headings or CTAs
- Status badges, tags — highlight colors for special emphasis
- Illustrated content — brand palette for custom illustrations
- Avatars, branded accents — decorative but purposeful identity touches
- Gradient accents using the brand highlight pair (navy + blue)
- Any element the design **explicitly marks** as "brand colored"

### When NOT to Use

- Standard UI components (buttons, inputs, cards) — use shadcn tokens
- Body text — use `--foreground` / `--muted-foreground`
- Text in a raw offset accent (`--brand-offset-*`) — use the matching `--brand-ink-*` (see "Text contrast")
- Borders — use `--border`
- Error states — use `--destructive`
- Functional indicators where color conveys status (e.g. priority levels) — use neutrals or semantic tokens, not brand colors
- Two offset colors in the same visual section
- `--brand-highlight-light` on light backgrounds (insufficient contrast)
- `--brand-highlight-navy` on dark backgrounds (insufficient contrast)
- Anything not explicitly marked as brand-colored in the design

**Full spec:** [`tokens/brand-colors.yaml`](tokens/brand-colors.yaml)
**CSS variables:** [`tokens/colors.css`](tokens/colors.css)

---

## 4. shadcn/ui Gray Theme Reference

Source: `shadcn-ui/ui` → `apps/v4/registry/themes.ts` (exact OKLCH values).

The Gray base color uses blue-tinted neutrals (OKLCH hue ~261–265). Key values:

| Token | Light (OKLCH) | Dark (OKLCH) |
|-------|--------------|-------------|
| `--background` | `#E8E5DE` | `#0E1233` |
| `--foreground` | `oklch(0.13 0.028 261.692)` | `oklch(0.985 0.002 247.839)` |
| `--primary` | `oklch(0.21 0.034 264.665)` | `oklch(0.928 0.006 264.531)` |
| `--card` | `oklch(1 0 0)` | `oklch(0.21 0.034 264.665)` |
| `--secondary` | `oklch(0.967 0.003 264.542)` | `oklch(0.278 0.033 256.848)` |
| `--muted` | `oklch(0.967 0.003 264.542)` | `oklch(0.278 0.033 256.848)` |
| `--destructive` | `oklch(0.577 0.245 27.325)` | `oklch(0.704 0.191 22.216)` |
| `--border` | `oklch(0.928 0.006 264.531)` | `oklch(1 0 0 / 10%)` |
| `--input` | `oklch(0.928 0.006 264.531)` | `oklch(1 0 0 / 15%)` |
| `--muted-foreground` | `oklch(0.48 0.027 264.364)` ¹ | `oklch(0.707 0.022 261.325)` |
| `--ring` | `oklch(0.551 0.027 264.364)` ¹ | `oklch(0.551 0.027 264.364)` |
| `--radius` | `0.875rem` | `0.875rem` |

¹ Darker than shadcn Gray's light values to meet the contrast floor; see §3 "Text contrast".

**Notable:** Dark mode uses **transparency** for borders (`oklch(1 0 0 / 10%)`) and
inputs (`oklch(1 0 0 / 15%)`). Dark `--card` differs from `--background` (lighter).

**Full list (all 30+ variables):** [`tokens/colors.css`](tokens/colors.css)

### Sidebar Tokens

Eight `--sidebar-*` tokens power the shadcn `Sidebar` component. Do not use them as general color tokens outside of sidebar contexts.

| Token | Purpose |
|-------|---------|
| `--sidebar` | Sidebar panel background |
| `--sidebar-foreground` | Sidebar text |
| `--sidebar-primary` | Active nav item background |
| `--sidebar-primary-foreground` | Active nav item text |
| `--sidebar-accent` | Hover state background |
| `--sidebar-accent-foreground` | Hover state text |
| `--sidebar-border` | Sidebar border / divider |
| `--sidebar-ring` | Focus ring inside sidebar |

For page-level layouts that happen to include a sidebar, use the standard `--background`, `--border`, etc. tokens — not `--sidebar-*` unless you are styling the shadcn `Sidebar` component. Exact OKLCH values are in [`tokens/colors.css`](tokens/colors.css).

### Tailwind v4 @theme Block

`tokens/colors.css` includes a commented-out `@theme inline` block (Section 3 of the file). Copy this into your project's root CSS file when using **Tailwind v4** — it maps all CSS variables to Tailwind color utilities (`bg-primary`, `text-muted-foreground`, `border-border`, etc.).

**Note:** The block is commented out because it is framework-specific. Tailwind v3 projects use the `tailwind.config.js` `theme.extend.colors` approach instead.

---

## 5. Animation & Motion

Foundation: **GSAP v3**. All presets in [`animations/presets.js`](animations/presets.js).

### Durations

| Token | Value | Use |
|-------|-------|-----|
| `instant` | `100ms` | Active/pressed states |
| `fast` | `150ms` | Hover, toggles, tooltips |
| `normal` | `300ms` | Modals, dropdowns, fades |
| `slow` | `500ms` | Page sections, large reveals |
| `slower` | `700ms` | Staggered sequences |
| `slowest` | `1000ms` | Hero/cinematic, logo reveals |

> **Note on 400ms:** The `slideIn*` entrance presets use 400ms (and `slideOut*` exit presets use 300ms). These are intentional intermediate values hardcoded in `animations/presets.js` — they do not map to a named duration token. When referencing these presets' timing, write `400ms` explicitly. All other named tokens above match [`tokens/motion.yaml`](tokens/motion.yaml) exactly.

### Easings

| Name | GSAP | CSS | Use |
|------|------|-----|-----|
| `default` / `out` | `power2.out` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` | Entrances, general UI |
| `in` | `power2.in` | `cubic-bezier(0.55, 0.06, 0.68, 0.19)` | Exits |
| `in_out` | `power2.inOut` | `cubic-bezier(0.45, 0.05, 0.55, 0.95)` | Layout shifts |
| `overshoot` | `back.out(1.7)` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Modals, playful bounces |
| `spring` | `elastic.out(1, 0.3)` | GSAP only | Springy interactions |
| `bounce` | `bounce.out` | GSAP only | Bounce landings |

### Entrance Presets

| Preset | From → To | Duration | Easing |
|--------|----------|----------|--------|
| `fadeIn` | `opacity: 0 → 1` | 300ms | `power2.out` |
| `slideInUp` | `y: 24, opacity: 0 → 0, 1` | 400ms | `power2.out` |
| `slideInDown` | `y: -24, opacity: 0 → 0, 1` | 400ms | `power2.out` |
| `slideInLeft` | `x: -24, opacity: 0 → 0, 1` | 400ms | `power2.out` |
| `slideInRight` | `x: 24, opacity: 0 → 0, 1` | 400ms | `power2.out` |
| `scaleIn` | `scale: 0.95, opacity: 0 → 1, 1` | 300ms | `back.out(1.7)` |
| `expandIn` | `scaleY: 0, opacity: 0 → 1, 1` | 300ms | `power2.out` |

### Exit Presets

| Preset | From → To | Duration | Easing |
|--------|----------|----------|--------|
| `fadeOut` | `opacity: 1 → 0` | 200ms | `power2.in` |
| `slideOutUp` | `y: 0 → -24, opacity: 0` | 300ms | `power2.in` |
| `slideOutDown` | `y: 0 → 24, opacity: 0` | 300ms | `power2.in` |
| `slideOutLeft` | `x: 0 → -24, opacity: 0` | 300ms | `power2.in` |
| `slideOutRight` | `x: 0 → 24, opacity: 0` | 300ms | `power2.in` |
| `scaleOut` | `scale: 1 → 0.95, opacity: 0` | 200ms | `power2.in` |

### Hover Presets

| Preset | Effect | Duration |
|--------|--------|----------|
| `lift` | `y: -4` | 200ms |
| `press` | `scale: 0.97` | 100ms |
| `glow` | Brand-colored box-shadow | 200ms |

### CSS Transitions vs. GSAP

**Use CSS transitions** (`animations/transitions.css`) for:
- Simple, reversible hover/focus/active states driven by CSS pseudo-classes
- Effects limited to `transform`, `opacity`, or `box-shadow`
- Anything that does not require sequencing, timelines, or scroll triggers

**Use GSAP** (`animations/presets.js`) for:
- Component mount/unmount (Dialog, Sheet, Toast, Popover)
- Multi-step sequences or timelines (logo reveal, hero entrance)
- Scroll-triggered animations
- Anything requiring JS callbacks, dynamic values, or `ScrollTrigger`

#### CSS Transition Utility Classes

Import `animations/transitions.css` into your global stylesheet:

| Class | Effect | Duration |
|-------|--------|----------|
| `.transition-instant` | Sets `transition-duration` | 100ms |
| `.transition-fast` | Sets `transition-duration` | 150ms |
| `.transition-normal` | Sets `transition-duration` | 300ms |
| `.transition-slow` | Sets `transition-duration` | 500ms |
| `.hover-lift` | `translateY(-4px)` + `shadow-md` on `:hover` | 200ms |
| `.hover-press` | `scale(0.97)` on `:active` | 100ms |
| `.hover-fade` | `opacity: 0.8` on `:hover` | 150ms |
| `.focus-ring` | `box-shadow` ring via `var(--ring)` on `:focus-visible` | 150ms |

All duration utilities apply `cubic-bezier(0.25, 0.46, 0.45, 0.94)` — the same easing as `power2.out`. The `@media (prefers-reduced-motion: reduce)` block in the file sets all durations to `0ms` and removes all transforms.

```html
<!-- Simple card hover → CSS class, no GSAP needed -->
<div class="hover-lift transition-normal">Card content</div>

<!-- Dialog open/close → GSAP preset -->
```

### Scroll-Triggered Presets

| Preset | Trigger | Effect | Scrub |
|--------|---------|--------|-------|
| `revealUp` | `top 85%` | `y: 40 → 0, fade in` | No |
| `revealLeft` | `top 85%` | `x: -40 → 0, fade in` | No |
| `revealRight` | `top 85%` | `x: 40 → 0, fade in` | No |
| `parallax` | `top bottom → bottom top` | `yPercent: -15` | Yes |
| `staggerReveal` | `top 85%` | Stagger `0.08s`, `y: 30, fade in` | No |

**`pinSection(gsap, trigger, pinTarget, options)`** — Pins `pinTarget` in place while the user scrolls through `trigger`. Returns `null` under reduced motion (no pin applied). Use for sticky image / sticky sidebar layouts.

```js
import { pinSection } from "@/design-system/animations/scroll-triggers";
// Pin the sidebar image while the right column scrolls past
pinSection(gsap, ".case-study-section", ".case-study-image");
```

### Reduced Motion

Every animation must respect `prefers-reduced-motion: reduce`. This is an accessibility requirement.

#### GSAP — use `applyPreset()` or check manually

```js
// Option 1 (recommended) — handles reduced motion automatically
import { applyPreset } from "@/design-system/animations/presets";
applyPreset(gsap, ".dialog-content", "scaleIn");

// Option 2 — manual check when writing raw gsap.fromTo()
const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const duration = reducedMotion ? 0 : 0.3;
gsap.fromTo(el, { opacity: 0 }, { opacity: 1, duration });
```

#### ScrollTrigger — handled internally

All factory functions in `animations/scroll-triggers.js` check reduced motion internally:
- `revealUp()`, `staggerReveal()` — call `gsap.set()` to make elements instantly visible; no scroll effect applied.
- `parallax()` — returns `null`. Element stays in its natural position.
- `pinSection()` — returns `null`. No pin is applied.

You do not need to guard calls to these factory functions — they self-manage.

#### CSS — already handled

All classes in `animations/transitions.css` include a `@media (prefers-reduced-motion: reduce)` block that sets `transition-duration: 0ms` and removes all transforms. No extra work needed.

#### Rules

1. Never use raw `gsap.to()` / `gsap.from()` without a duration guard. Use `applyPreset()` or check `window.matchMedia("(prefers-reduced-motion: reduce)").matches` directly.
2. Never hand-roll scrubbing animations without a reduced-motion guard. Use `parallax()`.
3. Opacity-only fades are permissible at ≤150ms even under reduced motion. All translate and scale transforms must use `duration: 0`.

---

### Logo Animation

One symbol, two wordmark families — all have light/dark treatments and animated GSAP reveals.
Full spec and CSS classes: [`assets/logos/README.md`](assets/logos/README.md)

#### The Way mark (symbol)
The brand symbol for **Way\*Space** — a single flat mark built from three brand strokes
(an X crossing plus a descender) topped by one offset-blue point. It reads as a junction of ways with a verified
point above, and it stands in for the `*` in the wordmark. Strokes inherit `currentColor`; the point uses brand
offset blue. Vector source: `assets/logos/svg/way-mark.svg` (light), `way-mark-dark.svg`, `way-mark-mono.svg`.

| Property | Light | Dark |
|----------|-------|------|
| Strokes (`currentColor`) | `--brand-highlight-navy` (`#0E1233`) | `--brand-highlight-light` (`#FAFAFA`) |
| Point | `--brand-offset-blue-light` (`#006CDB`) | `--brand-offset-blue-dark` (`#2886E6`) |
| Geometry | `viewBox 0 0 100 100`, `stroke-width 12`, `stroke-linecap butt` | same |
| Inline size | `0.92em` square, scales with the wordmark | same |

#### Way\*Space Wordmark
Plain text wordmark — no border, no background. Navy text on light; near-white on dark. The Way mark replaces the
`*`: its strokes follow the text color, its point stays brand offset blue.

| Property | Light | Dark |
|----------|-------|------|
| Text | `--brand-highlight-navy` | `--brand-highlight-light` |
| Mark point | `--brand-offset-blue-light` (`#006CDB`) | `--brand-offset-blue-dark` (`#2886E6`) |
| Font | Poppins 700, `-0.07em` | same |

Animation:
- Reveal: `scale 0.94→1`, `opacity 0→1`, `back.out(1.7)`, 300ms
- No post-reveal animation — the mark and its point stay static

#### Lineage\*Labs Wordmark
Text wordmark. Lora 400, navy on light / near-white on dark. The `*` uses navy on light, offset green on dark.

| Property | Light | Dark |
|----------|-------|------|
| Text | `var(--brand-highlight-navy)` `#0E1233` | `var(--brand-surface)` `#F0F0F0` |
| Asterisk | `var(--brand-offset-green)` `#A0D246` | `var(--brand-offset-green-dark)` `#D5FD8D` |
| Font | Lora **400**, `-0.03em` | Lora **400**, `-0.03em` |
| Default size | `64px` / `82px` line-height | same |

Animation — three phases (~1s total):
1. Characters stagger from left: `blur 6px→0`, `x -16→0`, `y 8→0`, 0.04s stagger
2. Asterisk scale pop: `1→1.3→1`, `back.out(3)` then `power2.out`
3. Text-shadow glow pulse: `0→20px→0`, 600ms

Generic icon+wordmark factory function: `createLogoReveal(gsap, options)` in `animations/presets.js`.
- Reduced motion: instant set, no animation on all variants

**Full motion spec:** [`tokens/motion.yaml`](tokens/motion.yaml)
**ScrollTrigger patterns:** [`animations/scroll-triggers.js`](animations/scroll-triggers.js)
**CSS-only transitions:** [`animations/transitions.css`](animations/transitions.css)

---

## 6. Component Customizations

> If a component is not listed here, use it exactly as shadcn provides.

### Maia Style Notes

Maia is "soft and rounded, with generous spacing." Source: `style-maia.css` (53.5 KB).

Key characteristics:
- **Border radius**: Large (`--radius: 0.875rem`) — components use `rounded-4xl` (pill) and `rounded-2xl`
- **Spacing**: Generous padding (`gap-6`, `py-6` on cards) — more breathing room
- **Borders**: Cards/dialogs use `ring-1 ring-foreground/10` instead of `border`
- **Inputs**: Pill-shaped (`rounded-4xl`) with tinted background (`bg-input/30`)
- **Aesthetic**: Consumer-friendly, warm, approachable

| Component | Maia Radius | Classic (Vega) |
|-----------|-------------|----------------|
| Button | `rounded-4xl` (pill) | `rounded-md` |
| Input | `rounded-4xl` (pill) | `rounded-md` |
| Card | `rounded-2xl` | `rounded-xl` |
| Card with Image | `rounded-2xl` + `overflow: hidden` | `rounded-xl` |
| Chart | `rounded-2xl` (card shell) | `rounded-xl` |
| Dialog | `rounded-4xl` | `rounded-lg` |
| Badge | `rounded-4xl` (pill) | `rounded-md` |
| Accordion | `rounded-2xl` | `rounded-lg` |
| Avatar | `rounded-full` | `rounded-full` |
| Select | `rounded-4xl` (pill) | `rounded-md` |
| Textarea | `rounded-xl` | `rounded-md` |
| StepProgress (segment) | `rounded-full` | `rounded-full` |

### Animation Assignments

| Component | Entrance | Exit | Hover |
|-----------|----------|------|-------|
| `Dialog` / `AlertDialog` | `scaleIn` | `scaleOut` | — |
| `Sheet` (left) | `slideInLeft` | `slideOutLeft` | — |
| `Sheet` (right) | `slideInRight` | `slideOutRight` | — |
| `DropdownMenu` | `slideInDown` | `fadeOut` | — |
| `Popover` | `scaleIn` | `fadeOut` | — |
| `Tooltip` | `fadeIn` (fast) | `fadeOut` (fast) | — |
| `Toast` | `slideInRight` | `slideOutUp` | — |
| `Accordion` | `expandIn` | reverse `expandIn` | — |
| `Tabs` (panel) | `fadeIn` (fast) | — | — |
| `NavigationMenu` | `fadeIn` | — | — |
| `Card` (interactive) | — | — | `hover-lift` (CSS class) |
| `Button` | — | — | `hover-press` (CSS class) |

### Style Overrides

| Component | What Changes | Value |
|-----------|-------------|-------|
| `Button` | Default variant | `default` — frosted `--brand-highlight-light` at 50% (light) / 10% (dark). Use unless context requires a specific variant. |
| `Button` | Hover transition | `150ms ease-out` |
| `Button` | Active state | `scale(0.97)` press effect |
| `Card` | Default shadow | `shadow-sm` |
| `Card` (interactive) | Hover | `shadow-md` + `hover-lift` |
| `Input` | Focus ring | `ring-2 ring-offset-2 ring-ring` |
| `Badge` (brand) | Brand variant | `--brand-highlight-*` (only when specified) |

### Toast (Action Feedback)

**Rule: results of an action float; standing conditions stay inline.** The outcome of something the user just did — saved, approved, archived, failed to save — is a transient toast anchored to the viewport. It is never markup in page flow. Content that re-renders or auto-advances after an action (a list that selects the next row, a panel that reloads) would otherwise carry the message onto the wrong item. way.space learned this when "Approved — X" rendered inside the *next* row's detail pane.

| Aspect | Convention |
|--------|-----------|
| **Anchor** | Viewport-fixed, bottom-right on desktop. On a phone it spans the full width with the 16px gutter. Keep it clear of sticky chrome, such as a save bar at the foot or filter bars at the top. |
| **Content** | A verb plus the affected item in bold ("Approved **Foo**"), with optional one-line detail such as the server's message or a count. Name the item: a bare "Saved" is ambiguous once the page has moved on. |
| **Undo** | Offer **Undo** wherever an inverse action exists (approve → un-approve, archive → restore). Undo *is* the confirmation, so it runs without the inverse's usual confirm dialog, then reports its own outcome as a toast. Bind the action target when the toast is created, because the toast outlives the page that raised it. |
| **Timing** | Success 5s; warning, or any toast with Undo, 8s; **errors stay until dismissed**. Timers pause while the stack is hovered or focused. |
| **Stacking** | Newest nearest the anchor, with a small cap (4). Over the cap, drop the oldest *expiring* toast, never a sticky error. A later success for the same item clears that item's earlier error. |
| **Accessibility** | Two live regions, **always rendered** (a region inserted together with its first message is often not announced). Errors go in `role="alert"`, everything else in `role="status" aria-live="polite"`. Every toast has a Dismiss button, and Escape dismisses the focused one. Focus then moves to the next toast or back to where it came from, never to `<body>`. |
| **Motion** | A short entrance (see Animation Assignments). Off under `prefers-reduced-motion`. |
| **Style** | Card surface (`bg-card`, `ring-1 ring-foreground/10`, `shadow-lg`) with a status icon tinted by an offset accent: green for success, yellow for warning, coral for error. Token-only, so dark mode needs nothing extra. The width is clamped per §8 (`max-width: calc(100vw - 3rem)`). Dense tool UIs (admin consoles) use card radius; brochure surfaces may use the Maia pill. |
| **Clicks** | The stack container is `pointer-events: none` and each toast `pointer-events: auto`, so the gaps between toasts never swallow clicks meant for the page beneath. |

**What stays inline:** a validation error rendered in its own slot **beside the inputs** the user still has to fix, field-level notices, dirty/unsaved state bars, and read-only or truncation notices. A failure that would otherwise show as a page-level banner away from its form floats as a sticky error toast.

Reference implementation: way.space `AdminToaster.svelte` + `toasts.svelte.ts` (Svelte 5 runes store, one host mounted in the admin layout). React projects should reach for shadcn/ui's `Sonner` and apply the rules above.

### Fact Pill Row (Page Header)

A detail page's header can show the few facts and actions a visitor came for: a score, a community vote, the canonical outbound links. Show them as **one row of pills at exactly equal height**, so no single fact outranks the others by accident of markup. Originated in way.space's tool-page `HeroPill` (2026-10-03).

| Aspect | Rule |
|---|---|
| **Shell** | One shared component: `inline-flex h-11 max-w-full items-center gap-2.5 rounded-full bg-card ring-1 ring-foreground/10`. The **fixed height** is what makes the pills pixel-equal, however different their contents. |
| **Icon slot** | Every pill leads with the same 32px (`size-8`) round icon slot. Use a Lucide icon, or a Simple Icons brand mark via the brand-icon wrapper. The slot is decorative (`aria-hidden`); the label text carries the meaning. |
| **Content** | One fact per pill. Example: a score (grade chip + number + "?" explainer link), a vote tally (percentage **with** its rater count), or an outbound link (mark + repo name or domain + external-link glyph). |
| **Inline actions** | An action that edits the pill's own fact lives **inside** that pill, after a hairline divider (`border-l border-foreground/10`). Example: 👍/👎 toggles with `aria-pressed` next to the tally. Show it only to people allowed to act. Everyone else gets the read-only pill plus a one-line hint under the row ("Log in to vote"). Never render the same fact twice on the page. |
| **Links** | A link pill is the whole pill (`<a>`), with `target="_blank" rel="noopener noreferrer"` for outbound links. Order canonical links by what the product *is*: website first for hosted products, repository first for code. |
| **Wrapping** | The row is `flex-wrap`. Labels inside a pill are `min-w-0 truncate` with a max width, so nothing overflows at 320px. |
| **Secondary facts** | Counts that aren't pills (discussion count, own-vote confirmation, an action error) go on one quiet text line directly under the row. |

### Profile Card

One person in a directory grid. Originated in way.space's `BuilderCard` (2026-11-14). The card should make a reader want to be listed, so it shows who the person is and what they are known for, and nothing that ranks them.

| Aspect | Rule |
|---|---|
| **Shell** | `rounded-3xl bg-card ring-1 ring-foreground/10 overflow-hidden`, a flex column so cards in one grid row end level. Hover is `shadow-md`; keyboard focus shows as `focus-within:ring-2 ring-ring` on the whole card. |
| **Band** | A 56px (`h-14`) color band across the top. **The band color encodes the person's standing and nothing else**: green for a verified human, blue for a proven builder, the neutral raised surface for everyone else. Never pick a color per person, from the avatar, or for decoration. Mix the offset accent into the raised-section surface (`color-mix(in srgb, var(--brand-offset-green) 38%, <raised surface>)`) so the tint follows that surface in dark mode. |
| **Status pill** | Top right of the band: `rounded-full bg-card/85 text-[11px] font-semibold`, with a Lucide `check` for the verified state. The pill repeats the band's meaning in words, so the color is never the only signal. No pill when there is no standing to state. |
| **Avatar** | A circle (§11 Entity Shapes) with its standing ring, overlapping the band by half (`-mt-8` on a 64px avatar). Give the avatar wrapper `position: relative` so it paints above the band. |
| **Text** | Name (`h3`, Lora, `text-xl`; see §2 Rule 1), handle in mono `text-xs`, one short line of what they do (`text-sm font-medium`), then a bio clamped to two lines. |
| **Known for** | Up to three projects under an eyebrow, each a row of an `xs` software logo tile plus the name, pushed to the foot with `mt-auto`. |
| **One link** | The name's `<a>` is stretched over the card (`after:absolute after:inset-0`). Everything else is plain text: no nested links or buttons, so the card is one tab stop and one accessible name. |
| **Leave out** | Popularity counts (stars, followers), scores and rank. They may order the list upstream but are not printed on the card. |
| **Grid** | `grid-cols-[repeat(auto-fill,minmax(16rem,1fr))] gap-5`. |

### Invitation Tile

The last cell of a directory grid can invite the reader to join it: a dashed outline in place of a card (`rounded-3xl border-2 border-dashed border-foreground/15`, the same radius as its neighbors, `min-h-48`, centered content), holding a Lucide `plus`, one bold line ("Your profile here") and one muted line that states the real requirement. The whole tile is one link to the sign-up path. One per grid, always last, and never styled as a filled card, so it cannot be mistaken for an entry.

### View Switch

Two or three views of the same list (cards and list, for example) switch through a segmented pill.

| Aspect | Rule |
|---|---|
| **Shell** | `inline-flex rounded-full bg-card p-1 ring-1 ring-foreground/10`, with `role="group"` and an `aria-label` ("View"). |
| **Segments** | `h-8 rounded-full px-3.5 text-sm font-medium`, a 16px Lucide icon plus a text label. The active segment is `bg-primary text-primary-foreground`; the others are `text-muted-foreground hover:text-foreground`. |
| **Links, not buttons** | When the view lives in the URL (`?view=list`), each segment is a plain `<a>` and the active one carries `aria-current="page"`. The switch then works without JavaScript and each view can be linked and crawled. Use `role="tablist"` only for panels that swap in place without a URL change. |
| **Default** | The default view has the clean URL; the parameter appears only for the alternative. |

### Directory List (A–Z)

The dense counterpart of a card grid, for finding a known name. Originated in way.space's `BuilderPhoneBook` (2026-11-14).

| Aspect | Rule |
|---|---|
| **Order** | Grouped by the initial of the sort name, with people filed surname first ("Hashimoto, Mitchell"). One section per letter that has entries; names that do not start with a letter go under `#`. |
| **Jump strip** | A `flex-wrap` row of 32px letter pills above the list. Letters with entries are anchors (`ring-1 ring-foreground/10`); letters without are inert `<span aria-disabled="true">` in `text-muted-foreground/50`. Plain fragment links, no JavaScript. |
| **Letter heading** | An `h2` set in Lora, `text-2xl`, over a 2px rule (`border-b-2 border-foreground/80`). Give each section a `scroll-margin-top` equal to the sticky header height so a jump does not land under the header. |
| **Row** | One link per row, baseline-aligned: the name (`font-semibold`), a dotted leader (`flex-1 border-b border-dotted border-foreground/30`, `aria-hidden`), one muted fact, then the handle in mono `text-xs`. |
| **Shrink order** | The name never truncates. When the row is too narrow the muted fact gives way first (`shrink-[999] truncate`), then the handle; a name too long for the column wraps (`break-words`). |
| **Columns** | `md:columns-2 gap-x-10`, each letter section `break-inside-avoid`. One column below `md`. |
| **Length** | The list shows everyone. It is not paginated, because the jump strip only works when every letter is on the page. |

### Explainer Popover

A filter option or label whose meaning a newcomer cannot guess gets an ⓘ button that opens a one-line explanation. Originated in way.space's `FacetHint` (2026-10-13).

| Aspect | Rule |
|---|---|
| **Trigger** | A real `<button type="button">`: 20px (`size-5`) round, a 13px Lucide `info`, `text-muted-foreground/70` rising to `text-foreground` on hover, with `aria-label="About {label}"`. Never hover-only, so it works on touch and keyboard. |
| **Surface** | The native `popover="auto"` attribute, wired with `popovertarget`. It renders in the top layer, so it cannot be clipped by a scrolling sidebar and does not shift layout; Escape and click-outside close it; only one is open at a time. |
| **Style** | `rounded-2xl bg-card p-3 text-xs leading-relaxed shadow-lg ring-1 ring-foreground/10`, width `max-w-[min(18rem,calc(100vw-1.5rem))]` (§8 overlay clamp). |
| **Content** | The option's label in `font-medium`, then one plain-language sentence. No links or actions inside. Source the text from the same definition the product uses to classify, so the explanation cannot drift from the rule. |
| **Position** | Beside the button; below it when the viewport has no room to the side; clamped to a 12px viewport margin. Close it on scroll and on resize, since a fixed popover would drift off its anchor. |

Use the shadcn `Tooltip` for a name on an icon-only control and this popover for an explanation a reader has to read.

### Pagination

Bounded lists page through a row of pills. Originated in way.space's `Pagination`.

| Aspect | Rule |
|---|---|
| **Controls** | `h-8 min-w-8 rounded-full px-3 text-xs font-medium ring-1 ring-foreground/10`. Pages are `bg-card`; the current page is `bg-foreground text-background` with `aria-current="page"`. |
| **Window** | First and last page, the current page and one neighbor on each side, with `…` for an elided run (a single skipped page is shown as its number). The control keeps the same width however long the list grows. |
| **Links only** | Every control is an `<a>`. Prev and Next carry `rel="prev"` / `rel="next"`, and at either end they render as inert, dimmed `<span>`s. Paging works without JavaScript and every page is crawlable. |
| **Wrapper** | `<nav aria-label="…">` with a label that names the list, centered under it. A single page renders nothing. |
| **State** | The page number lives in the URL. Page one has the clean URL. |
| **Scroll** | Turning a page scrolls to the top of the list. A master/detail tool, where the pager turns one pane beside a detail pane, keeps the scroll position. |

### Chart

shadcn/ui includes a `Chart` component backed by [Recharts](https://recharts.org/). Use the five semantic chart color tokens (`--chart-1` through `--chart-5`) defined in the Gray theme.

| Setting | Value |
|---------|-------|
| Library | Recharts (via `npx shadcn@latest add chart`) |
| Container | `rounded-2xl` card shell (`ring-1 ring-foreground/10`) |
| Padding | `1.5rem` (p-6) |
| Color tokens | `--chart-1`, `--chart-2`, `--chart-3`, `--chart-4`, `--chart-5` |
| Grid lines | `var(--border)` — thin, 1px |
| Axis text | `var(--muted-foreground)` at `0.75rem` |
| Tooltip | Same card style: `rounded-xl`, `shadow-md`, `bg-card` |
| Legend | Below chart, `0.75rem` text, colored dot (8px, `border-radius: 2px`) + label |
| Border radius (bars) | `0.375rem` top corners (flat bottom) |

**Rules:**
1. Always use `--chart-*` tokens — never hardcode colors or use brand colors in charts.
2. Wrap in the same Maia card shell (rounded-2xl + ring) for visual consistency.
3. Include a chart header (title + optional description) and a legend below the chart body.
4. Keep grid lines subtle — `var(--border)` at 1px. No heavy visual chrome.
5. Tooltip follows the Maia card aesthetic — rounded, subtle shadow, card background.

#### Chart Color Token Reference

| Token | Light | Dark | Data Series Role |
|-------|-------|------|-----------------|
| `--chart-1` | Warm orange | Blue | Primary / first series |
| `--chart-2` | Teal | Green | Secondary series |
| `--chart-3` | Navy | Amber | Tertiary series |
| `--chart-4` | Yellow | Purple | Quaternary series |
| `--chart-5` | Amber | Red | Quinary series |

**Assignment rule:** Assign tokens by series order — `--chart-1` for the first data series, `--chart-2` for the second, and so on. Never skip a token or assign by color preference. Exact OKLCH values are in [`tokens/colors.css`](tokens/colors.css).

### Card with Image

An image-top variant of the standard Card. The image area sits flush with the card's top edge, with content padded below.

| Setting | Value |
|---------|-------|
| Container | `rounded-2xl` + `overflow: hidden` + `ring-1 ring-foreground/10` |
| Image area | `aspect-ratio: 16/9` (default), `bg-muted` placeholder |
| Image fit | `object-cover` on `<img>`, fills the area without distortion |
| Body padding | `1.25rem 1.5rem 1.5rem` — slightly tighter top to close the gap to the image |
| Interactive | Same `hover-lift` + `shadow-md` escalation as standard Card |

**Rules:**
1. Default aspect ratio is `16:9`. Override per-card with `4:3` or `1:1` where appropriate.
2. The image area must always have a `bg-muted` fallback visible while loading or if the image fails.
3. `overflow: hidden` on the container ensures the image respects the card's border-radius — do not add border-radius to the image element itself.
4. Body spacing follows standard Maia card padding, not the image area.

### Field (Form Field)

A wrapper pattern that composes label + input + description + error message into a consistent form field. This is not a shadcn component — it is a thin layout wrapper.

| Setting | Value |
|---------|-------|
| Layout | `flex-col`, `gap: 0.375rem` (6px) between elements |
| Label | `0.875rem`, weight `600`, `var(--foreground)` |
| Description | `0.8rem`, `var(--muted-foreground)` — below input |
| Error | `0.8rem`, weight `500`, `var(--destructive)` — replaces description |
| Error ring | `ring-2` using `--destructive` at 25% opacity on the input |
| Select | Pill-shaped (`rounded-4xl`), `bg-input/30`, chevron via inline SVG `background-image` |
| Textarea | `rounded-xl` (not pill), `bg-input/30`, `min-height: 80px`, `resize: vertical` |

**Rules:**
1. Every input in a form must be wrapped in a Field. Bare inputs without labels are not allowed.
2. Description text goes below the input, not between label and input.
3. Error state replaces the description — never show both simultaneously.
4. Select uses the same pill styling as Input. Textarea uses `rounded-xl` (softer rectangle) because pill-shaped textareas look distorted.
5. Use `htmlFor` / `id` to link label to input for accessibility.

**Full spec:** [`components/shadcn-customizations.yaml`](components/shadcn-customizations.yaml)

### Step Progress

A segmented progress bar for **multi-step user flows** (wizards, onboarding, checkout). This is a
Design System addition (not a shadcn component). It renders one segment per step, filled up to the
current step, with an optional `Step N of M` caption and optional phase-group labels beneath.

| Setting | Value |
|---------|-------|
| Component | `components/ui/step-progress` — `import { StepProgress } from "$lib/components/ui/step-progress"` |
| Segment | `flex-1`, `h-1.5`, `rounded-full`; `gap-1` between segments |
| Completed / current fill | `bg-foreground` (current adds `ring-1 ring-foreground/30` to stand out from done) |
| Upcoming track | `bg-foreground/15` |
| Caption | `0.75rem` (`text-xs`), `var(--muted-foreground)` — `Step N of M` (+ optional `· label`) |
| Group labels | `text-xs`; each label's `flex-basis` is proportional to its step count; the active group is `text-foreground font-medium` |
| Transition | `transition-colors` only — color animation is reduced-motion safe (no transform) |
| A11y | `role="progressbar"` + `aria-valuemin={0}` / `aria-valuemax={total}` / `aria-valuenow={current}` + `aria-valuetext` |

**Props:** `current` (1-based, clamped to `[1, total]`), `total`, `label?` (current-step name appended
to caption), `groups?: { label: string; steps: number }[]`, `showCaption?` (default `true`), `class?`.

**Rules:**
1. Read-only **indicator**, not a navigation control — pair it with separate Back/Next controls.
2. Neutral only (`--foreground` / `--muted-foreground`) per the minimal-color philosophy — no brand colors.
3. The pure `stepProgressState({ current, total, groups })` helper is exported for derivation and unit testing.
4. `groups` should tile the steps in order (`sum(steps) === total`); labels lay out proportionally to their step counts.

---

## 7. Spacing

Foundation: **4px grid** (0.25rem). Maia style = "generous spacing" — when in doubt, size up.

### Base Scale

| Token | rem | px | Tailwind |
|-------|-----|----|----------|
| `0` | `0` | 0 | `0` |
| `0.5` | `0.125rem` | 2 | `0.5` |
| `1` | `0.25rem` | 4 | `1` |
| `1.5` | `0.375rem` | 6 | `1.5` |
| `2` | `0.5rem` | 8 | `2` |
| `3` | `0.75rem` | 12 | `3` |
| `4` | `1rem` | 16 | `4` |
| `5` | `1.25rem` | 20 | `5` |
| `6` | `1.5rem` | 24 | `6` |
| `8` | `2rem` | 32 | `8` |
| `10` | `2.5rem` | 40 | `10` |
| `12` | `3rem` | 48 | `12` |
| `16` | `4rem` | 64 | `16` |
| `20` | `5rem` | 80 | `20` |
| `24` | `6rem` | 96 | `24` |
| `32` | `8rem` | 128 | `32` |

### Semantic Tokens

| Token | Value | Tailwind | Use |
|-------|-------|----------|-----|
| `inline-xs` | 4px | `1` | Icon-to-label gap |
| `inline-sm` | 8px | `2` | Button icon gap, badge padding |
| `inline-md` | 12px | `3` | Nav link gap, input group spacing |
| `component-xs` | 6px | `1.5` | Small button, compact badge |
| `component-sm` | 10px | `2.5` | Button/input vertical padding |
| `component-md` | 16px | `4` | Card padding (compact), dropdown items |
| `component-lg` | 24px | `6` | Card padding (Maia default), dialog |
| `component-xl` | 32px | `8` | Large dialog/sheet, hero card |
| `gap-xs` | 8px | `2` | Tight list items, badge groups |
| `gap-sm` | 12px | `3` | Form fields, compact card grids |
| `gap-md` | 16px | `4` | Default card grid, list gap |
| `gap-lg` | 24px | `6` | Section content, generous card grids |
| `gap-xl` | 32px | `8` | Major content block gap |
| `section-sm` | 48px | `12` | Compact section margin |
| `section-md` | 64px | `16` | Default section break |
| `section-lg` | 96px | `24` | Major page section separation |
| `section-xl` | 128px | `32` | Hero / footer breathing room |
| `page-gutter` | 24px | `6` | Page horizontal padding (mobile) |
| `page-gutter-lg` | 32px | `8` | Page horizontal padding (desktop) |
| `page-max-width` | 1100px | `max-w-6xl` | Maximum content width |

### Component Spacing

| Component | Padding | Gap / Notes |
|-----------|---------|-------------|
| **Button** | `0.625rem 1.25rem` | Icon gap: `0.5rem` |
| **Button sm** | `0.375rem 1rem` | — |
| **Button lg** | `0.875rem 2rem` | — |
| **Input** | `0.625rem 1.25rem` | Label gap: `0.5rem` |
| **Card** | `1.5rem` (p-6) | Internal gap: `1rem` |
| **Dialog** | `2rem` (p-8) | Action gap: `0.75rem` |
| **Sheet** | `1.5rem` (p-6) | — |
| **Dropdown** | `0.375rem` chrome | Item: `0.5rem 0.75rem` |
| **Toast** | `1rem 1.25rem` | — |
| **Accordion** | Trigger: `1rem 0.75rem` | Content: `1rem` |
| **Badge** | `0.2rem 0.625rem` | — |
| **Tabs** | Trigger: `0.5rem 0.875rem` | List gap: `0.25rem` |
| **Chart** | `1.5rem` (p-6) | Header-to-body: `1rem`, legend border-top: `0.75rem` |
| **Card (image)** | Body: `1.25rem 1.5rem 1.5rem` | Image: flush (no padding) |
| **Field** | — | Element gap: `0.375rem` |
| **Textarea** | `0.75rem 1.25rem` | Min-height: `80px` |

### Guidelines

1. **4px grid.** All spacing must be a multiple of 4px (0.25rem).
2. **Generous by default.** Cards get `p-6` not `p-4`. Sections get `mb-24` not `mb-16`.
3. **Use semantic tokens.** Prefer `component-lg` / `gap-md` / `section-lg` over raw values.
4. **Gap over margin.** Use flexbox/grid `gap` for layout spacing, not margin.
5. **Don't shrink on mobile.** Component padding stays fixed. Only `page-gutter` and section spacing may compress by one step under 640px.
6. **44px touch targets.** Interactive elements must be at least 44×44px. Use padding or `min-height`/`min-width` to reach this.
7. **No arbitrary values.** Never use off-grid values like `0.3rem` or `7px`.

**Full spec:** [`tokens/spacing.yaml`](tokens/spacing.yaml)

---

## 8. Responsive Design

Mobile-first. All default CSS targets mobile screens. Override upward with Tailwind `md:` and `lg:` prefixes.

### Breakpoint Scale

Aligned with Tailwind CSS v4 defaults:

| Token | Min-width | Tailwind | Use |
|-------|-----------|----------|-----|
| `mobile` | 0px | (default) | Base styles — all CSS starts here |
| `sm` | 640px | `sm:` | Large phones landscape — rarely needed |
| `md` | 768px | `md:` | **Primary breakpoint** — tablets / small laptops |
| `lg` | 1024px | `lg:` | Desktop — full multi-column layouts |
| `xl` | 1280px | `xl:` | Wide desktop — optional refinement |

**Primary split: `md:` (768px).** This is where layout shifts from single-column to multi-column.

### Container

| Property | Value | Notes |
|----------|-------|-------|
| Max width | `1100px` | `page-max-width` from spacing tokens |
| Gutter (mobile) | `1.5rem` (24px) | `page-gutter` — below 768px |
| Gutter (desktop) | `2rem` (32px) | `page-gutter-lg` — 768px and above |
| Centering | `margin-inline: auto` | Standard block centering |

```css
.container {
  width: 100%;
  max-width: 1100px;
  margin-inline: auto;
  padding-inline: 1.5rem;      /* page-gutter */
}
@media (min-width: 768px) {
  .container {
    padding-inline: 2rem;      /* page-gutter-lg */
  }
}
```

### Layout Patterns

**Card grid** (default content layout):

| Breakpoint | Columns | Tailwind |
|------------|---------|----------|
| Mobile (default) | 1 | `grid grid-cols-1` |
| `md:` (768px) | 2 | `md:grid-cols-2` |
| `lg:` (1024px) | 3 | `lg:grid-cols-3` |

**Sidebar layout**:

| Breakpoint | Behavior |
|------------|----------|
| Mobile (default) | Sidebar hidden — use `Sheet` (mobile nav drawer) to reveal |
| `md:` (768px) | Side-by-side — sidebar 280px fixed, content fills remaining width |

**Mobile sidebar pattern:** Use a shadcn `Sheet` component (entrance: `slideInLeft`, exit: `slideOutLeft`) triggered by a hamburger button. Sheet width: `min(280px, calc(100vw - 3rem))`. Do not stack the sidebar below content — it pushes critical content below the fold.

**Faceted list layout** (a catalog with filters): the exception to the rule above. The filters are content, not navigation, so below `lg` they collapse into a "Filters (n)" disclosure pill **above** the results (n = active filter count) and not into a `Sheet`.

| Aspect | Rule |
|---|---|
| **Grid** | `grid items-start gap-6 lg:grid-cols-[16rem_minmax(0,1fr)] lg:gap-8`. The results column is `min-w-0`. |
| **Sticky** | `position: sticky` goes on the `<aside>` grid item itself, offset below the site header. On a nested element the containing block is the short aside and sticky has nowhere to travel. No ancestor between the aside and the page may be `overflow: hidden`, or it becomes the scroll container and sticky stops working. |
| **Tall filter lists** | Cap the aside at the viewport height minus the sticky offset and scroll it internally with the scrollbar track hidden, so every option is reachable on a short screen. |
| **State** | Every filter and the page number live in the URL, each option is a link or a form control that submits without JavaScript, and a filter change returns to page one. |
| **Labels** | Sentence-case option labels, never raw slugs (§2 "Headline punctuation"). Options a newcomer cannot guess get an Explainer Popover (§6). |

### Typography

Use CSS `clamp()` for fluid headline scaling. Do **not** set different `font-size` values at different breakpoints.

| Element | Value | Min → Max |
|---------|-------|-----------|
| `h0` | `clamp(3.5rem, 8vw, 6rem)` | 56px → 96px |
| `h1` | `clamp(2rem, 4vw, 2.75rem)` | 32px → 44px |
| `h2` | `clamp(1.5rem, 3vw, 1.75rem)` | 24px → 28px |
| Body | `1rem` (fixed) | 16px |

```css
/* ✅ Correct — fluid scaling */
.h0 { font-size: clamp(3.5rem, 8vw, 6rem); }
h1  { font-size: clamp(2rem, 4vw, 2.75rem); }
h2  { font-size: clamp(1.5rem, 3vw, 1.75rem); }

/* ❌ Wrong — breakpoint-based sizing */
h1 { font-size: 2rem; }
@media (min-width: 768px) { h1 { font-size: 3rem; } }
```

Body text (`1rem` / 16px) stays fixed across all breakpoints.

### What Changes vs. What Stays Fixed

| Element | Mobile → Desktop | Changes? |
|---------|------------------|----------|
| Component padding (buttons, cards, inputs) | Same | **No** — stays fixed |
| Page gutter | 1.5rem → 2rem | **Yes** — at `md:` |
| Section spacing | May compress one step | **Yes** — below `md:` |
| Grid columns | 1 → 2 → 3 | **Yes** — at `md:` and `lg:` |
| Typography (headlines) | Fluid via `clamp()` | **Fluid** — no breakpoints |
| Typography (body) | 1rem fixed | **No** |
| Touch targets | 44px minimum | **No** — same everywhere |

### Mobile Compaction Rules

Below `md:` (768px), layout-level spacing compresses to keep content tight on small screens. **Component-level spacing never changes.**

#### Section Spacing (below 768px)

Each section spacing token drops one step:

| Token | Desktop | Mobile (< 768px) | Tailwind |
|-------|---------|-------------------|----------|
| `section-xl` | 128px (`py-32`) | 96px (`py-24`) | `py-24 md:py-32` |
| `section-lg` | 96px (`py-24`) | 64px (`py-16`) | `py-16 md:py-24` |
| `section-md` | 64px (`py-16`) | 48px (`py-12`) | `py-12 md:py-16` |
| `section-sm` | 48px (`py-12`) | 32px (`py-8`) | `py-8 md:py-12` |

```css
/* ✅ Section spacing compresses on mobile */
.section { padding-block: 3rem; }                /* 48px — mobile */
@media (min-width: 768px) { .section { padding-block: 4rem; } }  /* 64px — desktop */

/* ❌ Wrong — component padding does NOT compress */
.card { padding: 1rem; }
@media (min-width: 768px) { .card { padding: 1.5rem; } }  /* Never do this */
```

#### Gap Scaling (below 768px)

Large layout gaps (`gap-lg` and above) may compress one step. Small/medium gaps stay fixed.

| Token | Desktop | Mobile (< 768px) | Notes |
|-------|---------|-------------------|-------|
| `gap-xl` | 32px (`gap-8`) | 24px (`gap-6`) | Major content block gap |
| `gap-lg` | 24px (`gap-6`) | 16px (`gap-4`) | Section content, card grids |
| `gap-md` | 16px (`gap-4`) | 16px (`gap-4`) | **Fixed** — default grid gap |
| `gap-sm` | 12px (`gap-3`) | 12px (`gap-3`) | **Fixed** |
| `gap-xs` | 8px (`gap-2`) | 8px (`gap-2`) | **Fixed** |

#### What Compresses vs. What Stays Fixed

| Element | Compresses on mobile? | Rule |
|---------|----------------------|------|
| Section spacing (`section-*`) | **Yes** — one step down | `section-lg` 96px → 64px, etc. |
| Layout gaps (`gap-lg`, `gap-xl`) | **Yes** — one step down | `gap-lg` 24px → 16px, etc. |
| Page gutter | **Yes** — at `md:` | 24px → 32px |
| Grid columns | **Yes** — at `md:` and `lg:` | 1 → 2 → 3 |
| Component padding (cards, buttons, inputs) | **No** — fixed | Cards stay `p-6`, buttons keep their padding |
| Component gaps (`gap-xs`, `gap-sm`, `gap-md`) | **No** — fixed | Form field gap stays `gap-3`, card internal gap stays `gap-4` |
| Border radius | **No** — fixed | `--radius: 0.875rem` everywhere |
| Touch targets | **No** — fixed | 44px minimum everywhere |

### Guidelines

1. **Mobile-first CSS.** Default styles target mobile. Override upward with `md:` and `lg:`. Never write desktop-first CSS.
2. **Layout shifts at `md:`.** Single-column → multi-column. Sidebars appear. Navigation expands.
3. **Fluid typography.** Use `clamp()` for headlines. No breakpoint-based `font-size` changes.
4. **Fixed component padding.** Buttons, cards, inputs keep the same padding at every screen size.
5. **Page gutter widens at `md:`.** `1.5rem` → `2rem`.
6. **Section spacing compresses below `md:`.** Section margins drop one scale step. Component padding stays fixed.
7. **Layout gaps compress below `md:`.** `gap-lg` and `gap-xl` drop one step. Smaller gaps (`gap-xs` through `gap-md`) stay fixed.
8. **Standard grid: 1 → 2 → 3 columns.** `grid-cols-1` → `md:grid-cols-2` → `lg:grid-cols-3`.
9. **Restructure, don't hide.** If content matters on desktop, show it on mobile too. Change layout (stack, reorder), not visibility.
10. **Prevent mobile overflow.** Wrap tables in `.table-scroll` containers. Use safe `minmax(min(Xpx, 100%), 1fr)`. Clamp overlay widths to `calc(100vw - 3rem)`. Apply global resets (`overflow-x: clip` on html, `overflow-wrap: break-word` on body). See "Mobile Content Overflow Prevention" below.
11. **No vertical content clipping.** Never use `height` + `overflow: hidden` on content containers. Use `min-height` so content grows. Slides/carousels must `overflow-y: auto` on mobile. Use `dvh` not `vh`. See "Vertical Content & Fixed-Height Containers" below.

### Mobile Content Overflow Prevention

Minimum supported viewport: **320px** (iPhone SE / compact Android / split-screen). All rules below ensure content remains accessible at this width.

| # | Rule | Implementation |
|---|------|----------------|
| 1 | **Minimum viewport: 320px** | All layouts must be usable at 320px. Test at this width. |
| 2 | **Wrap tables in scroll containers** | Every `<table>` gets a parent `<div>` with `overflow-x: auto`. |
| 3 | **Code blocks scroll horizontally** | `pre, .code-block { overflow-x: auto; }` |
| 4 | **Break long words** | `body { overflow-wrap: break-word; }` |
| 5 | **Safe grid minimums** | Use `minmax(min(Xpx, 100%), 1fr)` — not `minmax(Xpx, 1fr)`. Max safe at 320px: **272px** (320 − 2 × 24px gutter). |
| 6 | **Contain media** | `img, video, svg, canvas, iframe { max-width: 100%; height: auto; }` |
| 7 | **Clamp overlay widths** | Tooltips, toasts, popovers, dropdowns: `max-width: calc(100vw - 3rem)`. |
| 8 | **Collapse inline grids** | Multi-column inline grids → single-column below `sm` (640px). |
| 9 | **Block horizontal page scroll** | `html { overflow-x: clip; }` — safety net (use `clip`, not `hidden`, to preserve `position: sticky`). |

Add this CSS to every project's global stylesheet:

```css
/* Mobile overflow prevention — global resets */
html { overflow-x: clip; }
body { overflow-wrap: break-word; }
img, video, svg, canvas, iframe { max-width: 100%; height: auto; }
pre { overflow-x: auto; }
.table-scroll { overflow-x: auto; -webkit-overflow-scrolling: touch; }
```

Safe grid `minmax()` pattern:

```css
/* ✅ Safe — collapses to 100% on narrow screens */
grid-template-columns: repeat(auto-fill, minmax(min(220px, 100%), 1fr));

/* ❌ Unsafe — overflows at 320px viewport when min > 272px */
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
```

**Full spec:** [`tokens/breakpoints.yaml`](tokens/breakpoints.yaml) → `overflow_prevention`

### Vertical Content & Fixed-Height Containers

Fixed-height containers (`height: 100vh` + `overflow: hidden`) are the most common cause of **vertical content clipping on mobile**. Content that fits on a desktop viewport often doesn't fit on a phone — reduced screen height, larger touch targets, and dynamic browser chrome all eat vertical space.

| # | Rule | Implementation |
|---|------|----------------|
| 1 | **`min-height` not `height`** | Never use `height: 100vh` on content containers. Use `min-height` so content can grow. `height` + `overflow: hidden` = invisible content. |
| 2 | **Slides must scroll on mobile** | Paginated/slide/carousel layouts where each slide is viewport-height must add `overflow-y: auto` on the slide container below `md:`. |
| 3 | **No `overflow: hidden` on content** | Use `overflow: hidden` only on decorative wrappers (border-radius clipping, image crops). For layout containers, use `overflow: visible` (default) or `overflow-y: auto`. |
| 4 | **`dvh` not `vh`** | `100vh` on mobile includes area behind browser chrome. Use `100dvh` (dynamic viewport height). Fallback: `min-height: 100vh; min-height: 100dvh;` |
| 5 | **Reduce density or enable scroll** | If a slide fits 3 cards on desktop but only 2 on mobile, let the content scroll within the slide or show fewer items per slide. Never clip content. |

```css
/* ✅ Section grows with content */
.hero { min-height: 100dvh; }

/* ❌ Section clips content that doesn't fit */
.hero { height: 100vh; overflow: hidden; }

/* ✅ Slide scrolls internally on mobile */
.slide { height: 100dvh; overflow-y: auto; }
@media (min-width: 768px) {
  .slide { overflow-y: visible; }
}

/* ❌ Slide clips content on mobile */
.slide { height: 100vh; overflow: hidden; }

/* ✅ dvh with vh fallback */
.full-screen {
  min-height: 100vh;   /* fallback for older browsers */
  min-height: 100dvh;  /* dynamic — accounts for browser chrome */
}
```

---

## 9. Icons

### Lucide

| Setting | Value |
|---------|-------|
| Library | [Lucide](https://lucide.dev/) |
| Install | `npm install lucide-react` |
| Import | `import { IconName } from "lucide-react"` |
| Default Size | `20px` (matches shadcn button icon sizing) |
| Default Stroke | `2` (Lucide's own default — the weight the set is drawn at) |

Use Lucide for every icon in the UI. It is also what shadcn/ui ships with, so an icon
pulled in by a shadcn component and one you add by hand are the same set, at the same
weight, with no second dependency.

Lucide carries **no brand or vendor logos** by design. Those come from Simple Icons —
see "Brand marks" below. Do not substitute a generic Lucide glyph for a brand mark.

Lucide stamps `aria-hidden="true"` itself when no a11y prop is passed, so decorative
icons need no extra attribute.

#### Svelte Projects

Use the official Svelte package instead of `lucide-react`:

| Setting | Value |
|---------|-------|
| Install | `npm install @lucide/svelte` |
| Import | `import Sun from "@lucide/svelte/icons/sun"` |

**Import per icon, not from the barrel.** `@lucide/svelte` carries ~1,900 icons; the
deep path (`@lucide/svelte/icons/<kebab-name>`) is what keeps them out of the bundle,
and it keeps dev-server cold starts fast.

**Svelte icons are components, not path data.** An icon carried as data — a nav model,
a `kind → icon` map — needs a capitalised binding before it renders: `{@const Icon =
item.icon}` as the immediate child of a block, or a `$derived` in `<script>`. A module
that holds such a map is therefore Svelte-importing, which matters if a server-only
file imports from it.

All sizes, stroke weights, and color rules in this section apply equally to both packages.

### Brand marks — Simple Icons

| Setting | Value |
|---------|-------|
| Library | [Simple Icons](https://simpleicons.org/) |
| Install | `npm install simple-icons` |
| Import | `import { siGithub } from "simple-icons"` |
| Shape | 24×24 viewBox, **filled** path — no stroke, so no stroke weight |

For third-party logos only: GitHub, X, Bluesky, Google, vendor marks. Anything generic
is a Lucide icon — reach for Simple Icons only when the glyph *is* somebody's brand.

Simple Icons ships **path data, not components**, so each app wraps it once (way.space:
`src/lib/components/BrandIcon.svelte`) rather than inlining `<path d>` per call site:

```svelte
<svg
  role={title ? 'img' : undefined}
  aria-hidden={title ? undefined : 'true'}
  viewBox="0 0 24 24"
  width={size}
  height={size}
  fill="currentColor"
>
  {#if title}<title>{title}</title>{/if}
  <path d={icon.path} />
</svg>
```

Accessibility: a brand mark inside an already-labelled link or button is **decorative** —
`aria-hidden`, no `role`. Only a standalone mark takes `role="img"` plus a `<title>`.
Never both `role="img"` and `aria-hidden` on one element; that pair contradicts, and an
audit flags `role="img"` with no accessible name.

The package has no per-icon JS entry point — the named export off the barrel is the only
route, and it tree-shakes correctly (verify in your build output if the budget is tight).
`fill="currentColor"` keeps brand marks monochrome and theme-adaptive; use a brand's own
colour (`icon.hex`) only where the design explicitly calls for it.

### Icon Color & Background Guide

> **Icons follow the same "minimal color" principle as everything else.**
> Default to neutral. Only add color when it serves a clear purpose.

#### Contexts

| Context | Icon Color | Background | Size | Examples |
|---------|-----------|------------|------|----------|
| **Inline / toolbar** | `currentColor` (inherits `--foreground`) | None (transparent) | 18–20px | App bar actions, nav icons, close buttons |
| **Quick action tile** | `currentColor` (inherits `--foreground`) | `color-mix(in srgb, var(--muted-foreground) 10%, transparent)` | 18px | Feature grid tiles (Add, Schedule, Focus, Reports) |
| **Primary action (FAB)** | `currentColor` (inherits `--primary-foreground`) | `var(--primary)` solid | 20–22px | Floating action button |
| **Navigation (bottom bar)** | `currentColor` (inherits parent color) | None | 20px | Bottom tab bar icons |

#### Rules

1. **One treatment per context.** All icons in the same context (e.g. a quick-action grid) must use the same color and background. Do not mix brand, primary, and neutral tints across sibling icons.
2. **`currentColor` by default.** Icons should inherit their color from the parent element, not set an explicit stroke/fill color. This ensures they adapt to light/dark mode and state changes (hover, active, disabled) automatically.
3. **Neutral backgrounds for icon containers.** When an icon sits inside a tinted container (e.g. a quick-action tile), use `--muted-foreground` at 10% opacity. Do not use brand colors or `--primary` for icon container backgrounds — keep them uniform.
4. **Brand-colored icons only by explicit design decision.** If a design marks a specific icon as brand-colored, apply brand color to the icon stroke *and* use a matching brand tint for the container (e.g. `--brand-highlight-blue` at 12% bg + `--brand-highlight-blue` stroke). But this is the exception, not the default.
5. **Consistent sizing.** Within a row or grid of icons, all icons must use the same width/height and viewBox. Don't mix 18px and 20px icons in the same context.
6. **One stroke weight: Lucide's default of `2`.** The set is drawn at 2 and shadcn ships it at 2, so vary `size` per context and leave `strokeWidth` alone. The earlier per-context ladder (`1.5` inline, `1.75` emphasized, `2` tile, `2.5` FAB) was calibrated to Hugeicons' lighter `1.5` default and no longer applies — carrying it over produces a set at two weights, which reads as an accident rather than emphasis. A heavier weight is an explicit design decision for a single deliberate element (a FAB may go to `2.5`), never a per-context default, and never mixed within one context.

#### Dark Mode

Icons adapt automatically when using `currentColor` — no additional work required. But follow these rules to avoid breakage:

| Do | Don't |
|----|-------|
| `stroke="currentColor"` | `stroke="#333"` or `stroke="black"` |
| `fill="currentColor"` (for filled icons) | `fill="#000"` or `fill="rgb(51,51,51)"` |
| Container bg via `color-mix()` with semantic tokens | Container bg with hardcoded hex/rgb values |
| Active nav: `color: var(--foreground)` | Active nav: `color: #1a1a1a` |
| Inactive nav: `color: var(--muted-foreground)` | Inactive nav: `color: #888` or `color: gray` |

**Why `currentColor` works in dark mode:**
- `--foreground` flips from near-black (`oklch(0.13…)`) to near-white (`oklch(0.985…)`)
- `--muted-foreground` flips from mid-gray to lighter gray
- `color-mix()` containers using these tokens automatically adjust their tint
- Result: zero dark-mode-specific icon CSS needed

**Common dark mode icon bugs:**
1. Hardcoded `stroke="#333"` — invisible on dark backgrounds. Fix: use `currentColor`.
2. Hardcoded container `background: rgba(0,0,0,0.1)` — invisible in dark mode. Fix: use `color-mix(in srgb, var(--muted-foreground) 10%, transparent)`.
3. Brand highlight icons — `--brand-highlight-navy` (#0E1233) and `--brand-offset-blue` are the same/similar in both modes, so they remain visible on both surfaces by design. No fix needed.

---

## 10. Assets & Logos

### The Way mark

The symbol for **Way\*Space**. Ships as scalable SVG, and is embedded inline in the
wordmark in place of the `*` (see §Logo Animation).

| File | Use |
|------|-----|
| `assets/logos/svg/way-mark.svg` | Brand, light surface — navy strokes + blue point |
| `assets/logos/svg/way-mark-dark.svg` | Brand, dark surface — near-white strokes + blue point |
| `assets/logos/svg/way-mark-mono.svg` | Single-color (`currentColor` for strokes and point) |
| `assets/logos/svg/way-mark-favicon.svg` | **Favicon** — mark reversed out of a solid navy disc |

#### Favicon (solid circle)

For favicons and app icons the Way mark is reversed out of a **solid navy disc** (`--brand-highlight-navy`) —
near-white strokes, offset-blue point — so it holds contrast on any browser tab, light or dark. The mark fills
~65% of the disc so it survives down to 16px. Scalable SVG plus PNG fallbacks:

| File | Size |
|------|------|
| `assets/logos/svg/way-mark-favicon.svg` | scalable (primary) |
| `assets/logos/icons/favicon-32.png` | 32×32 |
| `assets/logos/icons/favicon-16.png` | 16×16 |
| `assets/logos/icons/apple-touch-icon.png` | 180×180 |
| `assets/logos/icons/icon-192.png`, `icon-512.png` | PWA |

```html
<link rel="icon" type="image/svg+xml" href="assets/logos/svg/way-mark-favicon.svg">
<link rel="icon" type="image/png" sizes="32x32" href="assets/logos/icons/favicon-32.png">
<link rel="icon" type="image/png" sizes="16x16" href="assets/logos/icons/favicon-16.png">
<link rel="apple-touch-icon" sizes="180x180" href="assets/logos/icons/apple-touch-icon.png">
```

### Embeddable Badges

Badges are the brand appearing on someone else's page: a tool's README or its own website, linking back to
the catalog. There are two, one per host. Both are server-rendered SVGs served as `<img>`. Reference renders
are in `assets/badges/`.

**Who gets them.** Badges come with claiming a tool. Their snippets live on a page only the tool's verified
maintainers can open (on way.space, `/tool/{slug}/badge`, reached from a "Your badges" box in the tool page's
sidebar). Never put a badge snippet on a public page. The badge images themselves stay public, so a badge
someone already embedded keeps working.

| Badge | Host | Shape | Themes |
|-------|------|-------|--------|
| **README badge** | GitHub READMEs, docs | 20px shields-style twin, `rx=4` | light · dark, swapped by `<picture>` + `prefers-color-scheme` |
| **Website card** | The tool's own site (footer, landing page) | 54px card, `rx=10`, hairline border | light (white) · paper (`#E8E5DE`) · dark (navy), chosen by whoever embeds it |

**README badge.** The left segment is the Way mark plus `way.space` on navy. In the dark theme it flips to
paper, because navy disappears on GitHub's `#0d1117`. The right segment carries the state.

**Website card.** Modeled on Product Hunt's "Featured on" badge. Left to right:
- the Way mark reversed out of a 36px disc (the favicon treatment: navy disc on light and paper, paper disc on dark)
- a `LISTED ON` eyebrow (Poppins 600, 8.5px, `+1.1px` tracking, muted) over the Way\*Space wordmark (Poppins 700, 19px, `-0.07em`, the Way mark in place of the `*`)
- a hairline divider
- a `GRADE` eyebrow over the grade in a small chip (24×18, 30×18 for `A+`, `rx=6`).

Color lives only in the chip, so the card sits quietly against any site's palette.

**Rules (both badges):**
1. **Say "listed", never "featured".** The catalog lists tools; it does not select them. A badge never says
   *featured, safe, trusted, endorsed, vetted* or *certified*. The states are a grade from the closed
   vocabulary, `listed` (no grade), or `not listed` (unknown tool).
2. **Grade colors follow the OG mapping:** A+/A `--brand-offset-green` with navy text, B `--brand-offset-blue`
   with white text (`#2886E6` on a dark surface), C `--brand-offset-yellow` with navy text, D
   `--brand-offset-coral` with navy text. Neutral states are gray.
3. **Never a fake state.** If the lookup is throttled or fails, the badge must not claim anything. The README
   badge falls back to its gray `listed`. The website card drops the eyebrow and shows the bare wordmark,
   because `LISTED ON` is a stronger claim.
4. **No web fonts.** An SVG loaded through `<img>` can't fetch fonts. The README badge uses the system stack
   (`Verdana, Geneva, DejaVu Sans`). The website card's text is **pre-outlined Poppins paths**, generated once
   from the closed set of strings it can show. Never reference `@font-face` in a badge.
5. **Link back with UTM tags.** `utm_source=badge`, plus `utm_medium=readme` + `utm_campaign=grade-badge` or
   `utm_medium=website` + `utm_campaign=website-badge`, so the two hosts show up as separate sources and campaigns.

```html
<!-- Website card -->
<a href="https://way.space/tool/{slug}?utm_source=badge&utm_medium=website&utm_campaign=website-badge">
  <img src="https://way.space/badge/tool/{slug}.svg?style=card&theme=light" alt="{Name} on way.space" height="54">
</a>
```

### Required Logo Variants

| Variant | Pattern | Description |
|---------|---------|-------------|
| Way mark (symbol) | `svg/way-mark*.svg` | Icon-only — the `*` symbol for Way\*Space |
| Primary | `logo-primary.*` | Full-color, default use |
| Mono Light | `logo-mono-light.*` | White for dark backgrounds |
| Mono Dark | `logo-mono-dark.*` | Dark for light backgrounds |
| Icon Only | `logo-icon.*` | Symbol without wordmark |
| Animated | `createLogoReveal()` | GSAP timeline (not a file) |

### Required Sizes

| Format | Sizes | Location |
|--------|-------|----------|
| SVG | Scalable | `assets/logos/svg/` |
| PNG | 16, 32, 64, 128, 256, 512px | `assets/logos/png/{size}/` |
| Favicon | `.ico` (16+32), apple-touch (180) | `assets/logos/icons/` |
| OG Image | 1200×630 | `assets/logos/icons/og-image.png` |
| PWA | 192, 512 | `assets/logos/icons/` |

**Full guidelines:** [`assets/logos/README.md`](assets/logos/README.md)

---

## 11. Images

Rules for every image type used across the design system — hero, section/editorial, card cover, avatar, and overlay compositions.

---

### CSS Utility Classes

| Class | Applied to | Key properties |
|---|---|---|
| `.img-hero` | `<img>` directly | `height:60dvh` · `object-fit:cover` · `object-position:28% center` |
| `.img-fill` | `<img>` inside sized container | `width:100%` · `height:100%` · `object-fit:cover` |
| `.img-ar` | Container `<div>` | `aspect-ratio:var(--ar,16/9)` · `overflow:hidden` |
| `.img-avatar` | Container `<div>` | `border-radius:50%` · `overflow:hidden` · `display:flex` |
| `.img-avatar-{xl\|lg\|md\|sm\|xs}` | Same as `.img-avatar` | 64 / 48 / 36 / 28 / 20px |
| `.img-avatar-initials` | `<span>` inside `.img-avatar` | Poppins 600 · `var(--muted-foreground)` |
| `.img-hero-wrap` | Container `<div>` | `height:60dvh` · `position:relative` · `overflow:hidden` |
| `.img-hero-scrim` | `<div>` inside `.img-hero-wrap` | Black RGBA gradient `to top` |
| `.img-hero-content` | `<div>` inside `.img-hero-wrap` | `position:absolute` · flex column · `justify-content:flex-end` |
| `.img-hero-headline` | `<h2>` inside `.img-hero-content` | Lora · `clamp(1.5rem, 3.5vw, 2.75rem)` · weight 700 |
| `.img-hero-sub` | `<p>` inside `.img-hero-content` | `0.95rem` · `opacity:0.85` |
| `.img-hero-actions` | `<div>` inside `.img-hero-content` | flex · `flex-wrap:wrap` · `gap:0.75rem` |
| `.img-hero-split` | Container `<div>` | grid `1fr min(46%, 460px)` · `height:60dvh` |
| `.img-hero-split-image` | First grid child | `position:relative` · `overflow:hidden` |
| `.img-hero-split-panel` | Second grid child | `background:var(--card)` · flex column · centered |
| `.img-text-grid` | Container `<div>` | grid `1fr 1fr` · `gap:2rem` · `align-items:center` |
| `.img-text-grid-body` | `<div>` (text child) | flex column · `gap:0.75rem` |
| `.img-overlay-wrap` | Container `<div>` | `position:relative` · `overflow:hidden` |
| `.img-overlay` | `<div>` inside `.img-overlay-wrap` | Navy gradient scrim · `pointer-events:none` |
| `.img-overlay-content` | `<div>` inside `.img-overlay-wrap` | `position:absolute;bottom:0` · white text |
| `.img-figure` | `<figure>` element | `margin:0` |
| `.img-caption` | `<figcaption>` | `0.8rem` · `var(--muted-foreground)` · top border |

---

### Aspect Ratios by Image Type

| Type | Ratio | CSS | Notes |
|---|---|---|---|
| Hero / Full-bleed | Variable height | `.img-hero` · `height: 60dvh` | Height in dvh units, not a fixed ratio |
| Section / editorial | 21 : 9 | `.img-ar` · `--ar: 21/9` | Wide editorial break between sections |
| Card cover (default) | 16 : 9 | `.maia-card-image-area` | Override inline for 4:3 or 1:1 |
| Blog thumbnail | 4 : 3 | `.img-ar` · `--ar: 4/3` | Compact; good for sidebars |
| Square / product | 1 : 1 | `.img-ar` · `--ar: 1/1` | Product shots, avatar grids |
| Portrait / profile | 3 : 4 | `.img-ar` · `--ar: 3/4` | Team cards, author bios |
| Avatar | 1:1 circular | `.img-avatar.img-avatar-{size}` | 50% border-radius on container |

---

### Composition Patterns

| Pattern | CSS | When to use | Mobile |
|---|---|---|---|
| Image only | `.img-hero` / `.img-ar` | Image communicates standalone | Height compresses; ratio holds |
| Text overlay — bottom | `.img-hero-wrap` + `.img-hero-scrim` + `.img-hero-content` | Marketing heroes, editorial covers | Wrap shrinks to 40dvh; content stays bottom-anchored |
| Split panel | `.img-hero-split` | Sign-up heroes, landing CTAs, forms | Stacks: image top (35dvh) + panel below at ≤600px |
| Image + text grid | `.img-text-grid` | Feature rows, "about" sections | Single column; image first by DOM order |
| Figure + caption | `<figure>` + `.img-figure` + `.img-caption` | Articles, press, documentation | Full width; caption wraps naturally |

---

### `object-position` Focal Point System

| Value | Effect | When to use |
|---|---|---|
| `center center` | Default · geometric centre | Symmetric subjects |
| `28% center` | Left-of-centre | `hero-market.jpg` — subject occupies left third |
| `60% center` | Right-of-centre | Subject right, space left for overlay text |
| `center top` | Upper portion visible | Faces, sky-dominant landscapes |
| `center bottom` | Lower portion visible | Ground-level subjects, food dishes |

---

### Border-radius Rules

**Cardinal rule: never put `border-radius` on `<img>`. Apply it to the container with `overflow: hidden`.**

| Type | Container radius | `<img>` radius |
|---|---|---|
| Hero / full-bleed | `0` | `0` |
| Section / editorial | `var(--radius)` | `0` |
| Card cover | `1rem` via `.maia-card-image` | `0` |
| Avatar (person or organization) | `50%` via `.img-avatar` | `0` |
| Software logo (tool, app, product) | Rounded square, scaling with size (`rounded-lg` at 32px → `rounded-3xl` at 96px) | inherits |

---

### `loading` and `decoding` Attributes

| Image type | `loading` | `decoding` | Reason |
|---|---|---|---|
| Hero (above fold) | `eager` | `sync` | LCP element — must load immediately |
| Section / card | `lazy` | `async` | Below fold — avoids main-thread jank |
| Avatar in header | `eager` | `async` | In viewport but small |
| Avatar in content | `lazy` | `async` | Below fold |

---

### Overlay Gradient Recipes

```css
/* Navy to-top — default brand overlay */
.img-overlay {
  background: linear-gradient(
    to top,
    var(--brand-highlight-navy) 0%,
    color-mix(in srgb, var(--brand-highlight-navy) 60%, transparent) 40%,
    transparent 75%
  );
}

/* Generic dark scrim — photo-agnostic (hero text overlay) */
.img-hero-scrim {
  background: linear-gradient(
    to top,
    rgba(0,0,0,0.72) 0%,
    rgba(0,0,0,0.32) 45%,
    transparent 80%
  );
}
```

Use **navy** when the overlay is brand-contextual (card editorial callouts).
Use **black RGBA** when the image may be any photography (hero text overlays).

---

### Responsive Behaviour

| Pattern | Desktop (≥768px) | Mobile (<768px) |
|---|---|---|
| `.img-hero` height | `60dvh` | `40dvh` |
| `.img-hero-wrap` height | `60dvh` | `40dvh` |
| `.img-hero-split` | Grid: image left + panel right | Stacks at ≤600px |
| `aspect-ratio` containers | Ratio maintained | Ratio maintained (inherently responsive) |
| `.img-text-grid` | 1:1 columns | Single column |
| Card grid | 3 columns | 1 column (`.img-card-grid`) |
| Avatar sizes | Fixed px | Fixed px — never scale with `vw` |

---

### `overflow: hidden` Rules

Always on **containers** (`.img-ar`, `.img-avatar`, `.img-overlay-wrap`, `.maia-card-image`). Never on the `<img>` itself. Never on layout or content containers that might clip shadows, focus rings, or tooltips.

---

### Entity Shapes

**The frame's shape says what kind of thing it holds.** A reader should tell software from
the people behind it at a glance, before reading a single name.

| Entity | Shape | How |
|---|---|---|
| **Software**: a tool, app, framework, product or anything else in a catalog | Rounded square | A logo tile: always light, hairline ring, about 12% padding, `object-fit: contain`, radius scaling with size (`rounded-lg` at 32px, `rounded-xl` at 40px, `rounded-2xl` at 56–64px, `rounded-3xl` at 80–96px) |
| **Participant**: a person, a builder, or an organization | Circle | `.img-avatar` (`border-radius: 50%`, `object-fit: cover`), plus the standing ring below where standing applies |

Rules:

1. **Organizations are participants.** A company or GitHub org is a circle, even though its mark is a logo: it builds software, it isn't software.
2. **Never mix the two.** Don't round a software logo into a circle to "soften" a row, and don't square off an avatar to match a grid of tools. If a row holds both, the shapes stay different, which is the point.
3. **The fallback keeps the shape.** No image, or a load error: a software tile shows an in-tile dot; a participant shows initials in the same circle. The frame never disappears and never changes shape.
4. **Monochrome brand marks are exempt.** A Simple Icons glyph drawn inline next to a name (§9 "Brand marks") has no frame at all, so it carries no shape signal.
5. **Our own marks are exempt.** The Way mark and the wordmarks are brand, not entities.

Originated in way.space (2026-10-13), where `ToolLogo` frames every catalog entry and
`BuilderAvatar` every builder, and a test pins every other avatar and organization logo to
`rounded-full`.

---

### Avatar Standing Ring

A two-stop `box-shadow` ring around `.img-avatar` that signals a person's standing without adding a border that shifts layout. Originated in way.space's `BuilderAvatar` component (builders redesign, 2026-09-26); documented here as a reusable pattern for any avatar that carries a credibility or curation state.

| State | Ring color | Meaning |
|---|---|---|
| Proven | `--brand-offset-green` | Passes the credibility write gate (verified human, or a builder graded B or better) |
| Curated | `--brand-offset-lavender` | A notable person curated from public sources, not a signed-up member |
| Member | `color-mix(in srgb, var(--foreground) 10%, transparent)` (1px hairline) | Signed up, not yet proven |

```css
.img-avatar-ring-proven  { box-shadow: 0 0 0 2px var(--card), 0 0 0 4px var(--brand-offset-green); }
.img-avatar-ring-curated { box-shadow: 0 0 0 2px var(--card), 0 0 0 4px var(--brand-offset-lavender); }
.img-avatar-ring-member  { box-shadow: 0 0 0 1px color-mix(in srgb, var(--foreground) 10%, transparent); }
```

The 2px gap in `--card` before the ring keeps it from touching the avatar image at any size. Colors are the existing brand-offset tokens (adaptive light/dark) — no new tokens.

**Accessibility rule: the ring is never the only carrier of standing.** Pair it with a `title` attribute ("Proven builder" / "Curated profile" / "Member") and matching `sr-only` text, and pair every ringed avatar with a visible badge elsewhere on the surface (a verified checkmark, a grade chip, or a "Curated" chip) — color alone must never be the only signal.

### Third-Party Logo Tile

Logos you do not control — scraped product marks, favicons, transparent SVGs — always sit in **one tile**, never as a bare `<img>`. Third-party marks come in every shape and are drawn for light backgrounds, so framing them uniformly is what keeps a grid of them from looking like a ransom note. Originated in way.space's `ToolLogo` component (2026-10-03), which frames every catalogue tool logo.

| Aspect | Rule |
|---|---|
| **Surface** | Always light in **both** themes: `background: var(--brand-highlight-light)`. A dark-mode tile would swallow dark marks. Use the token, never a literal `#fff`. |
| **Edge** | `ring-1 ring-foreground/10`, which reads in light and dark mode. |
| **Fit** | `object-contain`, **never** `object-cover`. Cropping cuts off wordmarks and non-square marks. |
| **Padding** | About 12% of the tile on each side, so edge-to-edge marks and favicons sit at the same visual weight. |
| **Radius** | Scales with size: `rounded-lg` at 32px, `rounded-xl` at 40px, `rounded-2xl` at 56–64px, `rounded-3xl` at 80–96px. The image inherits the radius. |
| **Sizes** | A fixed scale: 32 / 40 / 56–64 / 80–96px. Pick one per surface (list chip / card / page header / hero); don't invent in-between sizes. |
| **Fallback** | No logo, or a load error: a neutral or accent dot **inside the same tile**. The frame never disappears, so rows stay aligned. |
| **Not-live** | Dim the mark (`opacity-50`), not the tile. |
| **Alt text** | `"{Name} logo"` when the mark stands alone. Use `alt=""` when the name is already adjacent text, as in cards and rows. |

Our own brand marks (the Way mark, wordmarks) are not third-party logos and do not use this tile.

---

### `maia-btn-outline` on Dark Backgrounds

The `.maia-btn-outline` class sets shape only; color is context-dependent. When placed on a dark image or scrim, override inline:

```html
<button class="maia-btn maia-btn-outline"
        style="color:#fff; box-shadow:inset 0 0 0 1.5px rgba(255,255,255,0.55);">
  Secondary CTA
</button>
```

---

## 12. File Map

| File | Purpose |
|------|---------|
| `CLAUDE.md` | LLM quick-start — read this first |
| `DESIGN-SYSTEM.md` | This file — complete specification |
| `tokens/colors.css` | Copy-paste CSS variables (shadcn Gray + brand) |
| `tokens/brand-colors.yaml` | Brand color palette with usage rules |
| `tokens/motion.yaml` | Duration, easing, stagger tokens |
| `tokens/spacing.yaml` | Spacing scale, semantic tokens, component spacing, guidelines |
| `tokens/breakpoints.yaml` | Breakpoint scale, responsive rules, container behavior, grid patterns |
| `animations/presets.js` | GSAP animation presets (entrance, exit, hover, scroll, logo) |
| `animations/scroll-triggers.js` | GSAP ScrollTrigger factory functions |
| `animations/transitions.css` | CSS-only transitions for simple interactions |
| `components/shadcn-customizations.yaml` | What we change from shadcn defaults |
| `CHANGELOG.md` | Version history — what changed and when |
| `assets/logos/README.md` | Logo variants, sizes, naming conventions |
| `assets/badges/*.svg` | Reference renders of the README badge and website card (§10 "Embeddable Badges") |
| `docs/DECISIONS.md` | Design decision log |
