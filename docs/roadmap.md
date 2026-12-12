# Roadmap

Check items off as PRs merge. Items under **Candidates** are suggestions found while documenting
the site on 2026-12-12 — **none are approved yet**. When the developer approves one, move it to
"Approved", add or update its requirement in [`requirements.md`](requirements.md), and give it a
branch.

## Phase 0 — Foundation (now)

- [x] Document the live site: requirements with IDs, architecture, design system, rules for agents
- [x] Keep the docs off ur-bam.com (`_config.yml`, [ADR 0002](decisions/0002-docs-in-repo-not-on-site.md))
- [x] Developer reviews `requirements.md` (done 2026-12-12)
- [ ] Answer the open questions in [`open-questions.md`](open-questions.md)
- [x] Agents commit, push, open and merge their own PRs ([`AGENTS.md`](../AGENTS.md) § 5a)
- [ ] Turn on branch protection for `main`: require a pull request (no required reviewers, so
      agents can still merge their own PRs) and block force-pushes
- [ ] Decide which candidates below to approve

## Approved

*(nothing yet)*

## Candidates — not approved

Grouped by how much they change. **None of them changes the look or layout**, except where marked.

### Small fixes (no visible change)

- [ ] **Link previews**: add a page description and share-preview tags (Open Graph) to each page so
      links sent by text, email or WhatsApp show a title, summary and image. Today none of the pages
      has a description. (GEN)
- [ ] **Remove dead code** in `about.html`: two Cloudflare "email-decode" script tags that 404 (the
      site isn't behind Cloudflare) and an unused copy of the sign-up script. (ABT)
- [ ] **Remove `hero-bg.jpg`** (472 KB) — nothing uses it since the hero became a video. (HOME)
- [ ] **Shrink photos**: gallery photos are 1.4–5.6 MB each and `speakers/hector-troyer.png` is
      1.7 MB. Resizing to ~2000 px / ~300–500 KB would make the Summit page load many times faster
      on phones, with no visible difference. (NFR-04)
- [ ] **Lazy-load** images on the About page (Summit already does). (NFR-04)
- [ ] **404 page**: a friendly "Page not found" in the site style with a link Home. (GEN)
- [ ] **`sitemap.xml` and `robots.txt`** so search engines find every public page and skip
      `/speaker-submit`. (GEN)

### Consistency (small visible change)

- [ ] **Same menu on every page** (NAV-02 gap) — see [OQ-04](open-questions.md#oq-04). *Visible.*
- [ ] **Footer year** updates automatically instead of a fixed "© 2026". *Visible in January.*

### Bigger (needs an ADR first)

- [ ] **Shared stylesheet and header/footer**: move the copied colours, base styles, menu and footer
      into one `site.css` (and optionally one small script) so a menu or colour change is one edit
      instead of four. Same look; different structure. Needs ADR.
- [ ] **Audio hosting plan** before the next summit ([OQ-02](open-questions.md#oq-02)).
- [ ] **Form reliability**: have the Apps Scripts reply properly so the page can show a real error
      when a sign-up fails (FORM-03 gap), and add basic spam protection ([OQ-03](open-questions.md#oq-03)).
- [ ] **Summit 2027** page and announcement bar, when there's a date ([OQ-01](open-questions.md#oq-01)).
