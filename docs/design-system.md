# Design system

| | |
|---|---|
| **Status** | Describes the **approved, live design** as of 2026-12-12. Keep it. |
| **Last updated** | 2026-12-12 |

Warm, hopeful and grounded: cream paper, terracotta accents, deep brown headings, a classic serif
for headings. **This is the look to preserve.** New sections and pages reuse what's here; don't
introduce new colours, fonts or button styles without the developer's OK
([`AGENTS.md`](../AGENTS.md) rule 2).

The live pages are the visual reference. Where this document and a page disagree, the page wins
and this document gets corrected.

## Principles

1. **Calm sections.** Each band has one heading, a short paragraph or a few cards, and at most one
   or two buttons.
2. **Warm, not loud.** Terracotta is the only strong colour; use it for buttons, accents and the
   highlighted menu item — not for large backgrounds.
3. **Serif headings, sans body.** Fraunces for headings, Source Sans 3 for everything else.
4. **Soft motion.** Cards fade up gently as they scroll into view. No other animation.

## Colour tokens

Defined in the `:root { … }` block at the top of **every** page's `<style>`. The four blocks are
identical today — keep them that way.

| Token | Value | Use |
|---|---|---|
| `--cream` | `#FAF5F3` | page background |
| `--warm-white` | `#FFFAF8` | cards, light buttons, text on dark/terracotta |
| `--sand` | `#EBDDD8` | alternating section bands, borders |
| `--terracotta` | `#C94038` | Home/About primary buttons, accents, announcement bar, summit page heroes |
| `--terracotta-dark` | `#A8322B` | hover/pressed state of terracotta |
| `--gold` | `#C97B62` | secondary accent (numbers, small highlights) |
| `--forest` | `#4A2D2D` | deep brown — footer, highlighted menu button, summit-page buttons |
| `--forest-light` | `#5E3D3D` | hover on deep brown |
| `--charcoal` | `#2C2626` | body text, headings |
| `--warm-gray` | `#6B5A5A` | secondary text |

(The names `--forest` and `--forest-light` are historical — the colours are deep browns. Don't
rename them; every page uses them.)

## Type

| Role | Font | Notes |
|---|---|---|
| Headings `h1–h4` | **Fraunces**, serif | weights 300/500/700 + italic 400; line-height 1.2 |
| Body, buttons, menu | **Source Sans 3**, sans-serif | weights 400/500/600; line-height 1.7 |
| Hero title | Fraunces, `clamp(2.5rem, 5vw, 4rem)` | slight negative letter-spacing |

Both fonts load from Google Fonts with the same `<link>` on every page.

## Spacing & layout

| Thing | Value |
|---|---|
| Section padding | `6rem 3rem` desktop; reduced on phones |
| Content width | `max-width: 1200px` for grids; `700–800px` for reading text |
| Card corners | `0.75rem`–`1.5rem` |
| Button corners | `2rem` (pill) |
| Photos/avatars | round (`50%`) for team photos |
| Background texture | a very faint grain overlay (`body::before`, 3 % opacity) on every page |

### Breakpoints

Used with `@media (max-width: …)`:

| Width | What changes |
|---|---|
| 1024 px | wide grids reduce columns |
| 900 px | two-column sections stack |
| 768 px | **phone layout**: menu collapses behind ☰, single column, smaller padding |
| 600 / 480 px | small-phone tweaks (galleries, form fields) |

## Components

| Component | Where | Notes |
|---|---|---|
| **Announcement bar** | top of Home | one line on terracotta, white text, underlined link |
| **Header** | all pages except Speaker (logo only) | logo left (links Home), menu right; the last item — the current summit — is a deep-brown pill button (`.nav-cta`). Menu labels never wrap (`white-space: nowrap`); seven items fit on one line at every width above the phone layout: up to 1500 px the header padding and gaps tighten, and below 1200 px the logo (110 px) and menu text (0.95 rem) shrink a little (NAV-07). Re-measure if a menu item is added |
| **Mobile menu** | Home, About, Summit | ☰ button (`.mobile-menu-btn`) toggles `#main-nav.active`; animates to ✕ |
| **Primary button** (`.btn-primary`) | everywhere | pill, warm-white text, 600 weight, `1rem 2rem` padding. **Terracotta** on Home/About; **deep brown** on summit pages (the hero there is already terracotta) |
| **Secondary button** (`.btn-secondary`) | Home, About | warm-white pill, charcoal text |
| **Outline button** (`.btn-outline`) | Summit 2027 | transparent pill, 2 px deep-brown border and text; fills deep brown on hover. Use beside a primary button for the second action |
| **Details list** (`.detail-list`) | Summit 2027 | label (small uppercase terracotta) + value (Fraunces line + grey note) rows, sand dividers; stacks on phones |
| **Event tile** (`.event-tile`) | Past Events | whole card is one link: terracotta top (uppercase date, Fraunces name, place), 16:10 photo, bottom line "Photos, talks & audio →"; lifts on hover/focus; grid of 280–340 px columns, centred |
| **Home hero** (`.hero`) | Home | four-photo collage (`.hero-collage`, 4 columns; 2 × 2 on phones) under a deep-brown gradient overlay; light text: white "Urban – Business as Mission" pill, outlined date pill (`.hero-date`), Fraunces title with the year in gold (`h1.hero-event`), place line (`.hero-place`); buttons: terracotta primary, white secondary, outlined "Watch Video" (HOME-10) |
| **Page hero** (`.page-hero`, `.about-page-hero`) | inner pages | centred heading + short line on a soft band |
| **Problem / pillar cards** | Home | white cards with heading + sentence; pillars numbered 01/02/03 in gold |
| **Scripture quote** | About | italic Fraunces with "— Reference" line |
| **Team card** | About | round photo, name, bio |
| **Photo gallery + slideshow** | Summit | thumbnail grid → full-screen viewer with caption, counter, ‹ › and ✕ |
| **Video card + lightbox** | Home, Summit | YouTube thumbnail with play button → pop-up player |
| **Audio row** | Summit | native `<audio controls>` + "MP3" download pill (`.audio-download`) |
| **Form** | Home, Speaker | rounded inputs, terracotta submit, "Sending…" state, light-green success / light-red error panels (`#2e7d32` / `#c62828` text — the only colours outside the tokens) |
| **Footer** | Home, About, Summit | deep-brown band: footer logo, tagline, description, two link columns, bottom bar |

## Images

- Logos: `logo.png` (header), `logo-footer.png` (footer, light version), `favicon.png`.
- New photos: JPG, max ~2000 px wide, aim under ~500 KB. Team photos square.
- Always write meaningful `alt` text.
