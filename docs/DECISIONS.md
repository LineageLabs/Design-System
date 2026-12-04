# Design Decisions Log

Record significant design decisions here so future contributors (human or LLM) understand the reasoning.

---

## 001 — Foundation: shadcn/ui + GSAP

**Date:** 2026-02-24
**Decision:** Use shadcn/ui (Neutral theme) as the UI component system and GSAP v3 for all animations and transitions.

**Rationale:**
- shadcn/ui provides accessible, well-structured components built on Radix UI primitives with Tailwind CSS styling. Components are copy-pasted into projects (not imported from a package), giving full control without vendor lock-in.
- GSAP v3 is the industry standard for web animation — handles complex timelines, ScrollTrigger, and physics-based easing that CSS alone cannot match.
- The Neutral base color theme was chosen for maximum versatility across different project types.

**Amended:** the base color is now **Gray** (blue-tinted neutrals) with the **Maia** style, as stated in `CLAUDE.md` and `DESIGN-SYSTEM.md` §1. "Neutral theme" above is the original choice, kept for the record.

**Consequences:**
- All projects must install shadcn/ui via their CLI and GSAP via npm.
- Brand colors are layered on TOP of shadcn defaults — never replacing semantic tokens.
- CSS-only transitions (transitions.css) are provided for simple hover/focus cases where GSAP would be overkill.

---

## 002 — Brand Colors as Additive Overrides

**Date:** 2026-02-24
**Decision:** Brand colors (#FAFAFA, #EAEAEA, #151515, and the highlight yellows/blues/magentas) are defined as separate `--brand-*` CSS custom properties and are NEVER used to override shadcn's `--primary`, `--background`, etc.

**Rationale:**
- Keeps the shadcn component system working predictably out of the box.
- Brand colors serve a different purpose (marketing, emphasis, illustrations) than semantic UI colors.
- Prevents accidental breakage when shadcn components expect their default tokens.

**Amended:** the hex values and the "yellows/blues/magentas" named above are the original palette. The current one is in `tokens/brand-colors.yaml` (surfaces `#E8E5DE` / `#0E1233`, highlights navy and light, offsets lavender, green, yellow, coral, blue). The decision itself is unchanged.

**Consequences:**
- Every use of a brand color must be an explicit, intentional choice.
- Standard UI remains consistent across all projects even if brand colors evolve.

---

## 003 — Avatar Standing Ring

**Date:** 2026-09-26
**Decision:** Encode a person's standing (proven / curated / member) on an avatar as a `box-shadow` ring — never a border, and never color alone.

**Rationale:**
- way.space's builder directory needed one glanceable mark that travels across a directory, a profile page, and forum cards, so readers learn what "proven" or "curated" means once and recognise it everywhere.
- A `box-shadow` ring with a 2px `--card`-colored gap doesn't shift avatar layout the way a border would, and reuses the existing adaptive brand-offset tokens (green for proven, lavender for curated) instead of adding new color tokens.
- Color is never sufficient on its own (`DESIGN-SYSTEM.md` §11, the standing ring's accessibility rule): the ring must be backed by a `title`/`sr-only` label and a visible badge elsewhere on the surface.

**Consequences:**
- Any avatar carrying a standing signal uses the three ring variants (`proven` / `curated` / `member`) documented in `DESIGN-SYSTEM.md` §11, not a bespoke border treatment.
- The hairline "member" ring is the default/unstated state — it must not be omitted just because it's the least visually loud.

---

## 004 — Action Results Float as Toasts; Standing Conditions Stay Inline

**Date:** 2026-09-30
**Decision:** The result of a user action (success, warning, failure) is shown as a viewport-anchored, transient toast, never as a banner in page flow. Inline messaging is reserved for standing conditions: validation errors beside the inputs they concern, field-level notices, dirty-state bars and read-only notices. Error toasts stay until dismissed, and an Undo is offered wherever an inverse action exists.

**Rationale:**
- An in-flow banner belongs to whatever content is on screen when it renders. After an action that reloads or auto-advances, that content is often a different item. way.space's proposal queue showed "Approved — X" inside the *next* row's pane (way.space #761).
- A floating message survives the post-action data reload and row change without being tied to either.
- Undo is a lighter safeguard than a confirm dialog for reversible actions, and it keeps a queue workflow fast.

**Consequences:**
- Projects mount one toast host per shell and push to it from action handlers. They do not render result markup per page.
- Full conventions (timing, stacking, a11y, style) live in `DESIGN-SYSTEM.md` §6 "Toast (Action Feedback)".

---

## 005 — Self-Hosted Fonts, and Lora Italic for Display Emphasis

**Date:** 2026-10-06
**Decision:** Web fonts (Lora, Poppins, JetBrains Mono) are redistributed from this repo's `fonts/` directory and served from each app's own origin. No app loads anything from `fonts.googleapis.com` / `fonts.gstatic.com`. At the same time the "Lora is never italic" rule is replaced: display headlines stay upright, but a word or two of `<em>` emphasis inside them is set in the real Lora italic face, which `fonts/fonts.css` now ships.

**Rationale:**
- A Google Fonts `<link>` sends every visitor's IP address and user agent to Google before any consent; LG München I held that to breach the GDPR (20 January 2022, 3 O 17493/20). Both products position themselves as needing no cookie banner, and their privacy policies have to describe third parties truthfully.
- Browsers partition HTTP caches per top-level site, so the shared-CDN argument for Google Fonts no longer holds; self-hosting removes two third-party connections and a render-blocking stylesheet.
- All three families are OFL 1.1, which permits redistribution with the licence text alongside.
- Italic emphasis in Lora hero headlines was already the house style in way.space ("Agent tools you can *actually trust.*"). Only upright Lora was loaded, so browsers synthesised the slant — the one thing worse than either real italic or no italic. Self-hosting is the moment to ship the real face.
- JetBrains Mono stays (way.space decision on #847): the blueprint module's eyebrows and install one-liners are a deliberate product signature, and the variable file is one request.

**Consequences:**
- Apps `@import` `fonts/fonts.css` (and `fonts/fonts-blueprint.css` with the blueprint module) from their global stylesheet and let the bundler hash the files; they preload the one or two files the first viewport needs.
- `DESIGN-SYSTEM.md` §2 Rule 5 (justified font loads) now reads on what a page renders rather than on a `<link>` query; new §2 Rule 6 forbids the Google Fonts load outright. (These are the typography rules of §2, not the Cardinal Rules.)
- Lora italic is `<em>` inside `.h0` / `h1` only — never a whole headline, never Poppins. `components.css` carries the explicit `.h0 em, h1 em` rule.
- Refreshing a font version is a repo change (`fonts/README.md` recipe), not a CDN drift.

---

## 006 — Header Facts as One Equal-Height Pill Row; Third-Party Logos Always Tiled

**Date:** 2026-10-06
**Decision:** A detail page's headline facts (score, community vote, canonical links) render as one row of pills that share a fixed-height shell and a 32px icon slot. An action that edits a fact (voting) lives inside that fact's pill. Every third-party logo renders inside one always-light, `object-contain`, padded tile, with an in-tile fallback.

**Rationale:**
- way.space's tool page had a score pill and a vote tally at different heights and treatments, a separate vote block further down the page, and outbound links buried in a sidebar. Visitors read the taller element as the more important fact, and the duplicated tally read as two numbers. One shell makes equal weight structural rather than a matter of discipline.
- Scraped logos arrive as square marks, favicons and transparent SVGs. Cropping (`object-cover`) cut off wordmarks. A dark tile in dark mode swallowed dark marks. A single tile fixes both for every surface at once.

**Consequences:**
- New header facts join the row as pills; they don't become freestanding badges.
- Any surface showing a third-party logo uses the tile, at one of four fixed sizes.
- Full conventions: `DESIGN-SYSTEM.md` §6 "Fact Pill Row (Page Header)" and §11 "Third-Party Logo Tile".

---

## 007 — Software Is a Rounded Square, a Participant Is a Circle

**Date:** 2026-10-13
**Decision:** The frame around an entity's image encodes what it is. Software (tools, apps, frameworks, products) always renders in a rounded-square logo tile. Participants (people, builders and organizations) always render as circles.

**Rationale:**
- way.space lists software and the people who build it side by side: cards, relation rows, forum threads, "Built by" lines. A consistent shape lets a reader separate the two before reading a name.
- The split was already almost true in practice (the tool logo tile and `BuilderAvatar`), but organization logos were circles on one surface and rounded squares on another. A written rule settles the edge case.
- Organizations count as participants because they act: they build, publish and maintain software. A logo drawn as a mark doesn't make the organization software.

**Consequences:**
- The third-party logo tile is the software frame. An organization's logo or GitHub org avatar uses `.img-avatar`, even though it is a third-party logo.
- Fallbacks keep the shape: a dot inside the tile for software, initials inside the circle for participants.
- Unframed monochrome brand glyphs (Simple Icons) and our own marks carry no shape signal and are exempt.
- Full conventions: `DESIGN-SYSTEM.md` §11 "Entity Shapes".

## 008 — Badges Say "Listed", Never "Featured"; One Badge per Host

**Date:** 2026-10-15
**Decision:** The catalog ships two embeddable badges: a 20px shields-style README badge and a 54px Product Hunt-style website card. Both say *listed* plus a grade, and never *featured* or any endorsement word. The website card's text is pre-outlined, never a web font.

**Rationale:**
- Product Hunt's "Featured on" works because Product Hunt curates its featured list. The catalog lists tools; it doesn't feature them. "Featured", or *trusted, vetted, certified*, would claim an endorsement the catalog doesn't make.
- A README and a website are different hosts. GitHub swaps themes through `<picture>`, and a shields pill reads as native next to other README badges. A landing page has neither convention, and its owner wants a recognizable card in a theme they choose.
- An SVG in `<img>` loads no fonts. A badge that names Poppins renders in a fallback face on every site that embeds it. Every string on the card comes from a closed vocabulary, so it can be outlined once.

**Consequences:**
- Grade colors reuse the OG mapping (A green · B blue · C yellow · D coral). On the card, color is confined to the grade chip.
- A failed or throttled lookup claims nothing. The card falls back to the bare wordmark, never `LISTED ON`.
- A new string on the card means regenerating its outlines, not hand-editing paths.
- Badges come with claiming a tool. The snippets live on a page only the tool's verified maintainers can open, never on a public page; the badge images stay public so existing embeds keep working.
- Full conventions: `DESIGN-SYSTEM.md` §10 "Embeddable Badges". Originated in way.space (LineageLabs/way-space#943, LineageLabs/way-space#944, LineageLabs/way-space#945).



## 009 — Directory Cards Color by Standing Only; List State Lives in the URL

**Date:** 2026-11-20
**Decision:** On a profile card, color (the band) encodes the person's standing and nothing else, and the card prints no popularity counts. A person's name on the card is set in Lora. Views, filters and pages of a list are plain links whose state is in the URL.

**Rationale:**
- way.space's builders directory tried per-person band colors, avatar-derived tints and no band at all. Arbitrary color read as decoration and competed with the one thing color is reserved for in this system: meaning. Standing is the meaning a credibility-gated directory has to show.
- Star and follower counts turn a who's-who into a leaderboard and put newcomers off being listed. They can order the list without being printed.
- The Lora name gives a person the same display treatment a page gives its `h1`, and tells people from the Poppins-titled software cards at a glance. It is a narrow exception to §2 Rule 1, written down so it does not spread to other card titles.
- A view switch, filter or pager built from links works without JavaScript, can be shared and crawled, and survives a reload. Client-only state gave none of these.

**Consequences:**
- A new standing needs a band color, a pill label and a ring together, never one of them alone.
- No decorative color, star counts or rank on directory cards.
- The default view and page one keep the clean URL.
- Full conventions: `DESIGN-SYSTEM.md` §6 "Profile Card", "View Switch", "Directory List (A–Z)", "Pagination"; §8 "Faceted list layout".

*Number 008 is taken by the embeddable-badges decision in PR #14.*



## 010 — System Font for Body Text; JetBrains Mono (Nerd Font First) for Code

**Date:** 2026-12-04
**Decision:** Body and UI text use the visitor's system font, with no web font named ahead of it. Code is set in JetBrains Mono: the stack names `"JetBrainsMono Nerd Font"` first and the self-hosted `"JetBrains Mono"` second. Geist Sans and Geist Mono are no longer part of the system.

**Rationale:**
- The system font for body text was decided on 2 March 2026 (changelog `[2026.03.6]`), but `components/components.css` still named `'Geist Sans'` first, so a machine with Geist installed rendered body text differently from the specification.
- Geist Mono was the documented code font and was never shipped; every visitor fell through to whatever monospace their system had. JetBrains Mono was already self-hosted for the blueprint module (Decision 005), so making it the code font adds no file and leaves one mono family instead of two.
- The Nerd Font build is Erasmus's preferred code face. It is JetBrains Mono with icon glyphs patched in; the letters are the same. Shipping it would cost about 1 MB a style for glyphs code samples do not use, so it is named first and used where installed, and the plain face is what the system serves.

**Consequences:**
- `components/components.css` sets the body stack without Geist Sans and gains a `code, pre, kbd, samp` rule. `components/blueprint.css` uses the same mono stack.
- The JetBrains Mono declarations live in `fonts/fonts-mono.css`; `fonts/fonts-blueprint.css` remains as an alias that imports it. An app imports it when it renders code or uses the blueprint module (§2 Rule 5 still applies).
- Nerd Font icon glyphs must not appear in page content, because only visitors with the font installed would see them.
- If the icon glyphs are ever needed on the web, the Nerd Font has to be self-hosted as a subset; that is a new decision.

---

## Template

```
## NNN — Title

**Date:** YYYY-MM-DD
**Decision:** What was decided.

**Rationale:** Why this decision was made.

**Consequences:** What follows from this decision.
```
