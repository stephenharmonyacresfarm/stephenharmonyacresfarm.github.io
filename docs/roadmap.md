# Roadmap

Check items off as PRs merge. Items under **Candidates** are suggestions found while documenting
the site on 2026-12-12 — **not approved yet**. When the developer approves one, move it to
"Approved", add or update its requirement in [`requirements.md`](requirements.md), and give it a
branch.

## Phase 0 — Foundation (done 2026-12-12)

- [x] Document the live site: requirements with IDs, architecture, design system, rules for agents
- [x] Keep the docs off ur-bam.com (`_config.yml`, [ADR 0002](decisions/0002-docs-in-repo-not-on-site.md))
- [x] Developer reviews `requirements.md`
- [x] Answer the open questions — OQ-01, 02, 04, 05 resolved; OQ-03, 06 still open; OQ-07, 08 added for 2027
- [x] Agents commit, push, open and merge their own PRs ([`AGENTS.md`](../AGENTS.md) § 5a)
- [x] Branch protection on `main`: pull request required (no required reviewers, so agents can
      merge their own PRs), applies to admins too, force-pushes and branch deletion blocked
- [x] Decide which candidates to approve — menu and audio approved; the rest wait (below)

## Phase 1 — Summit 2027 and approved fixes

- [x] **Summit 2027 save-the-date page** `/summit-2027` (S27-01…07)
- [x] **One menu on every page**, Summit 2027 as the highlighted button; 2026 recap in the footer (NAV-07)
- [x] **Announcement bar**: save the date for 2027 (NAV-08)
- [x] **Speaker form**: drop the date from the heading (SPK-04)
- [x] **Compress the 2026 summit MP3s** for speech, same file names (NFR-06)
- [x] **Past Events page** with a tile per event; in the header menu and footer (EVT-01…04)
- [x] **Home hero**: Save the Date for Summit 2027 over a summit/tour photo collage, with 2026 Recap link (HOME-10)

Before March 1, 2027:
- [ ] Summit 2027 registration ([OQ-07](open-questions.md#oq-07))
- [ ] Venue, schedule and speakers as they're confirmed ([OQ-08](open-questions.md#oq-08))

## Candidates — not approved

Grouped by how much they change. **None of them changes the look or layout**, except where marked.

### Small fixes (no visible change)

- [ ] **Link previews**: add a page description and share-preview tags (Open Graph) to each page so
      links sent by text, email or WhatsApp show a title, summary and image. Today none of the pages
      has a description. Especially useful for sharing `/summit-2027`. (GEN)
- [ ] **Remove dead code** in `about.html`: two Cloudflare "email-decode" script tags that 404 (the
      site isn't behind Cloudflare) and an unused copy of the sign-up script. (ABT)
- [ ] **Remove `hero-bg.jpg`** (472 KB) — nothing uses it since the hero became a video. (HOME)
- [ ] **Fix `logo-footer.png`**: it is really a WebP image with a `.png` name. Browsers cope, but some
      tools and previews show it as broken. Re-save as a real PNG (or rename to `.webp` everywhere). (NAV-05)
- [ ] **Home hero button** still says "Summit 2026 Recap" — switch to "Summit 2027" or keep? *Visible.* (HOME-01)
- [ ] **Shrink photos**: gallery photos are 1.4–5.6 MB each and `speakers/hector-troyer.png` is
      1.7 MB. Resizing to ~2000 px / ~300–500 KB would make the Summit page load many times faster
      on phones, with no visible difference. (NFR-04)
- [ ] **Lazy-load** images on the About page (Summit already does). (NFR-04)
- [ ] **404 page**: a friendly "Page not found" in the site style with a link Home. (GEN)
- [ ] **`sitemap.xml` and `robots.txt`** so search engines find every public page and skip
      `/speaker-submit`. (GEN)

### Consistency (small visible change)

- [ ] **Footer year** updates automatically instead of a fixed "© 2026". *Visible in January.*

### Bigger (needs an ADR first)

- [ ] **Shared stylesheet and header/footer**: move the copied colours, base styles, menu and footer
      into one `site.css` (and optionally one small script) so a menu or colour change is one edit
      instead of five. Same look; different structure. Needs ADR.
- [ ] **Audio hosting** outside GitHub before adding another summit's audio ([OQ-02](open-questions.md#oq-02)).
- [ ] **Form reliability**: have the Apps Scripts reply properly so the page can show a real error
      when a sign-up fails (FORM-03 gap), and add basic spam protection ([OQ-03](open-questions.md#oq-03)).
