# Requirements — Ur-BAM website

| | |
|---|---|
| **Status** | v1.0 — describes the **live site as of 2026-12-12** (commit `c4d4b70`). Reviewed by the developer 2026-12-12. |
| **Owner** | Stephen Stoltzfus (developer) |
| **Last updated** | 2026-12-12 |
| **Source** | The live site · [Source material](source/README.md) (white paper, summit brochure) |

This is the single source of truth for **what** the site does. How it is built lives in
[`architecture.md`](architecture.md). Anything not decided yet is in
[`open-questions.md`](open-questions.md), not here. Upgrades that are proposed but not yet approved
are in [`roadmap.md`](roadmap.md); they become requirements here only once the developer approves
them.

---

## 0. How to read this document

### Requirement IDs

Every requirement has a stable ID like `SUM-04`. IDs are **never reused or renumbered**. If a
requirement is dropped, mark it ~~struck through~~ with a note; do not delete the row.
Commits, pull requests and HTML comments reference these IDs (see [`AGENTS.md`](../AGENTS.md)).

| Prefix | Area |
|---|---|
| `GEN` | General / site-wide behaviour |
| `NAV` | Header, menu, announcement bar, footer |
| `HOME` | Home page (`/`) |
| `ABT` | Who We Are page (`/about`) |
| `SUM` | Summit 2026 recap page (`/summit-2026`) |
| `S27` | Summit 2027 page (`/summit-2027`) |
| `EVT` | Past Events page (`/past-events`) |
| `SPK` | Hidden speaker submission page (`/speaker-submit`) |
| `FORM` | Newsletter sign-up |
| `NFR` | Non-functional (hosting, speed, privacy, accessibility) |

### Status

| Status | Meaning |
|---|---|
| **Live** | On ur-bam.com today. Changing it needs a reason and the developer's OK. |
| **Live — gap** | On the site, but it doesn't fully do what's written. The gap is noted and tracked in the roadmap. |
| **Approved** | Agreed, not built yet. |

### Who uses the site

| Person | What they need |
|---|---|
| **Visitor** | Understand what Ur-BAM is and who is behind it; sign up for news; watch or listen to summit talks; download the brochure. Many arrive from a shared link on a phone. |
| **Summit speaker** | Submit their photo, bio and talk summary through a private link before an event. |
| **Ur-BAM team** | Get sign-ups and speaker submissions (in Google Sheets/Drive); ask for content changes. Not developers. |
| **Developer** | Change the site safely. Stephen, plus AI agents. |

### Guiding principles (apply to every requirement)

1. **Keep the look.** The warm terracotta-and-cream design, the Fraunces/Source Sans fonts and the
   calm section layout are the approved design ([`design-system.md`](design-system.md)).
2. **Phone first.** Every page works at 375 px wide.
3. **Plain and warm words.** Short sentences, faith-centred, no marketing jargon.
4. **Simple to host.** Plain files on GitHub Pages; no servers or monthly fees.

---

## 1. General (`GEN`)

| ID | Requirement | Status |
|---|---|---|
| GEN-01 | The site explains Ur-BAM — *Urban – Business as Mission* — a network helping Anabaptist families and practitioners start locally owned, Christ-centred enterprises in neglected towns and city neighbourhoods. Tagline: **"Love your neighborhood."** | Live |
| GEN-02 | Look and feel as in [`design-system.md`](design-system.md): cream backgrounds, terracotta accent buttons, deep brown headings, Fraunces serif headings, Source Sans 3 body text, rounded pill buttons, soft fade-in on scroll. | Live |
| GEN-03 | Every page works on a phone (375 px) and desktop; layouts collapse to one column on small screens. | Live |
| GEN-04 | Served at **https://ur-bam.com** (and `www.ur-bam.com`) over HTTPS. | Live |
| GEN-05 | Pages have clean URLs: `/`, `/about`, `/summit-2026`, `/speaker-submit`. Links between pages use these, not `.html`. | Live |
| GEN-06 | Every page shows the Ur-BAM favicon (browser tab and phone home-screen icon). | Live |
| GEN-07 | Each page has a clear title in the browser tab: "Ur-BAM \| Love Your Neighborhood", "Who We Are \| Ur-BAM", "Summit 2026 Recap \| Ur-BAM", "Speaker Submission \| Ur-BAM Summit 2026". | Live |

## 2. Header, menu, announcement bar, footer (`NAV`)

| ID | Requirement | Status |
|---|---|---|
| NAV-01 | Every public page has a header at the top with the Ur-BAM logo (links Home) and the main menu. | Live |
| ~~NAV-02~~ | ~~Different menus on Home vs. inner pages.~~ Replaced 2026-12-12 by NAV-07 (OQ-04). Original text: Menu items. **Home page:** About · Who We Are · What We Do · Contact · **Summit 2026** (highlighted button). **About and Summit pages:** Home · About Ur-BAM · Who We Are · Contact · **Summit 2026**. | Live — gap: the two menus differ (no "What We Do" off the home page; no "Home" on the home page). See [OQ-04](open-questions.md#oq-04). |
| NAV-03 | On phones the menu collapses behind a menu (☰) button; tapping a menu link closes it. | Live |
| NAV-04 | The home page has an **announcement bar** above the header for the current news. Today: "The 2026 Ur-BAM Summit has wrapped! See the Recap →". | Live |
| NAV-05 | Every public page ends with the same footer: footer logo, tagline, short description, "Learn More" links (About Ur-BAM, Who We Are, What We Do, Summit 2026), "Connect" (Contact Us), copyright line and "Locally Owned Enterprise for Lasting Neighborhood Renewal". | Live |
| NAV-07 | **One menu on every page** (Home, About, Summit 2026, Summit 2027, Past Events): Home · About · Who We Are · What We Do · Contact · **Past Events** · and the current summit as the highlighted button (**Summit 2027** → `/summit-2027`). On inner pages, About / What We Do / Contact go to the Home page sections (`/#about`, `/#what-we-do`, `/#contact`). The footer's "Learn More" column also links **Summit 2027** and **Past Events**. Labels stay on one line at every width (see design-system Header). | Live |
| NAV-08 | Announcement bar (NAV-04) text: "Registration for Ur-BAM Summit 2027 opens March 1" with a "Get updates →" link to the sign-up (`#contact`). (Was "Save the date…" until the hero took that role, HOME-10.) | Live |
| NAV-06 | The speaker submission page shows only the logo (linking Home) — no menu or site footer (it's a stand-alone form page). | Live |

## 3. Home page (`HOME`)

| ID | Requirement | Status |
|---|---|---|
| ~~HOME-01~~ | ~~**Hero**: muted looping YouTube background video with "Transforming our business mindset…" headline and Summit 2026 Recap / Learn More / Watch Video buttons.~~ Replaced 2026-12-12 by HOME-10. | — |
| HOME-02 | **Watch Video** opens the Ur-BAM video (YouTube `fUakaLffY1M`) with sound in a pop-up player (lightbox) that closes with ✕, a click outside, or Esc. | Live |
| HOME-03 | **Why This Initiative?** (`#about`): the problem in two short paragraphs, "Ur-BAM exists to make the connections that close this gap", and three cards: No Clear On-Ramps · Trusted Local Partnerships · Patient Capital. | Live |
| HOME-04 | **What Is Ur-BAM?** (`#what-we-do`): a paragraph and three numbered pillars — 01 Connect · 02 Convene · 03 Empower. | Live |
| HOME-05 | **Want to Know More About Us?** band with a **Who We Are** button to `/about`. | Live |
| HOME-06 | **Invitation** band with a **Join the Community** button (jumps to sign-up). | Live |
| HOME-07 | **Stay Connected** (`#contact`): email `connect.urbam@gmail.com`, a link to the Ur-BAM Telegram community, and the newsletter sign-up form (FORM-01). | Live |
| HOME-10 | **Save the Date hero** (in the spirit of the Caleb Summit home page — idea only): a collage of four photos from the 2026 summit and Baltimore tour (full room and two speakers — stills from the 2026 recap video — plus the tour group and a workshop; web-sized copies in `home/`) under a deep-brown overlay; centred on it: "Urban – Business as Mission" label, a date pill "Save the Date · Friday & Saturday, June 25–26, 2027", the title **Ur-BAM Summit 2027** ("2027" in gold), "Baltimore, MD · Registration opens March 1", the mission line, and buttons **Summit 2027 Details** (→ `/summit-2027`), **2026 Recap** (→ `/summit-2026`) and **Watch Video** (HOME-02). Four photos side by side on desktop; 2 × 2 on phones. | Live |

## 4. Who We Are (`ABT`)

| ID | Requirement | Status |
|---|---|---|
| ABT-01 | Page hero "Who We Are" with the question "Who are we, what do we believe, and in what category do we belong?" | Live |
| ABT-02 | Statement of belief in three sections, each with a heading and, where present, a scripture quote: **Love in Deed & Truth** (1 John 3:18) · **A Faith We Own** · **No Cheap Gospel** (John 1:14), ending with "You can call us Anabaptist, you can call us Christians, but we are children of God…". | Live |
| ABT-03 | **The Team Behind Ur-BAM**: photo, name and short bio for Hector Troyer, Stephen Stoltzfus, Michael Esh and Austin Shenk. | Live |
| ABT-04 | A "← Back to Home" link at the end of the content. | Live |

## 5. Summit 2026 recap (`SUM`)

| ID | Requirement | Status |
|---|---|---|
| SUM-01 | Page hero: "June 26 – 27, 2026 · The First Ur-BAM Summit · Quarryville, PA" and a thank-you message to attendees. | Live |
| SUM-02 | **Summit Highlights** photo gallery (4 photos) as thumbnails; clicking one opens a full-screen slideshow with caption, "n / total" counter, ‹ › arrows, keyboard arrows, Esc and ✕ to close. | Live |
| SUM-03 | **Baltimore City Tour** photo gallery (8 photos), same slideshow behaviour as SUM-02. | Live |
| SUM-04 | **Summit Talks**: five talks, each with a label, title and one-sentence description — Opening Message: *The Moravians* · *Urban Business Discussion* · *Urban Life Discussion* · *Urban Farming Discussion* · Closing Message: *Where Do We Go From Here*. Each shows its YouTube thumbnail; clicking plays the video in a pop-up player. | Live |
| SUM-05 | Each talk has an **audio player** and an **MP3 download** button (files in `audio/`), so people can listen without video or save it for later. | Live |
| SUM-06 | **Download Summit Brochure** button for `UrBAM_Summit_Brochure.pdf`. | Live |
| SUM-07 | The summit page footer also shows the contact email. | Live |

## 5a. Summit 2027 (`S27`)

Source: the "Save the Date — Summit 2027" graphic (2026-12-12), kept at `summit-2027/save-the-date.png`.

| ID | Requirement | Status |
|---|---|---|
| S27-01 | Page at `/summit-2027` in the site's usual style (header, page hero, footer — design-system components only). Browser title "Summit 2027 \| Ur-BAM". | Live |
| S27-02 | Hero: "Save the Date" label, **Ur-BAM Summit 2027**, **June 25 – 26, 2027 · Friday & Saturday**, **Baltimore, MD**, "Venue to be announced". | Live |
| S27-03 | **Registration opens March 1, 2027** shown clearly. No registration form until it opens ([OQ-07](open-questions.md#oq-07)). | Live |
| S27-04 | "Details to follow" note with a **Get updates** button to the Home page sign-up (`/#contact`) and the contact email. | Live |
| S27-05 | The save-the-date graphic shown on the page, with a **Download the Save the Date** button so people can share it. | Live |
| S27-06 | A short "Last year" band linking to the **Summit 2026 Recap** (`/summit-2026`). | Live |
| S27-07 | As details are confirmed (venue, schedule, speakers, tour), they're added to this page; the page then becomes the 2027 recap after the event, as 2026's did. | Approved |

## 5b. Past Events (`EVT`)

| ID | Requirement | Status |
|---|---|---|
| EVT-01 | Page at `/past-events` in the site style: page hero "Past Events" with one line of intro. Linked from the header menu and footer on every page (NAV-07). | Live |
| EVT-02 | One **tile per past event**, newest first, in a centred grid (one column on phones). Each tile: terracotta top with the dates, event name and place; a photo; and a "Photos, talks & audio →" line. **The whole tile is one link** to that event's page. Today: Ur-BAM Summit 2026 → `/summit-2026`. | Live |
| EVT-03 | A "Coming Up" band below the tiles linking to the next event (today: Summit 2027 → `/summit-2027`). | Live |
| EVT-04 | When an event ends, its page becomes a recap and a tile for it is added at the top of the grid (see architecture § 8). | Live |

## 6. Speaker submission (`SPK`)

| ID | Requirement | Status |
|---|---|---|
| SPK-01 | A **hidden** page at `/speaker-submit` for invited summit speakers: not linked from the site and marked `noindex, nofollow` so search engines don't list it. The link is shared privately. | Live |
| SPK-02 | Fields: First name\*, Last name\*, Email\*, Phone\*, Headshot photo\* (JPG/PNG, max 5 MB, with preview), Short bio\*, Suggested talk title, "What will you be sharing about?"\*. (\* = required) | Live |
| SPK-03 | On submit, the form sends everything (photo included) to the Ur-BAM speaker Google Apps Script, shows a progress bar, then a thank-you message — or an error message with the contact email. | Live |
| SPK-04 | The page header reads "Ur-BAM Summit — Speaker Submission" with no date, so the page can be reused for each summit (was "Ur-BAM Summit 2026 \| June 26th"; changed per OQ-05). | Live |

## 7. Newsletter sign-up (`FORM`)

| ID | Requirement | Status |
|---|---|---|
| FORM-01 | Sign-up form with **Name** and **Email** and a **Subscribe** button, in the home page's Stay Connected section. | Live |
| FORM-02 | On submit it sends name and email to the Ur-BAM sign-up Google Apps Script, shows "Sending…", then "Thank you for signing up! We'll be in touch soon." | Live |
| FORM-03 | If sending fails, it shows "Something went wrong. Please try again or email us directly." and lets the visitor try again. | Live — gap: the form uses `no-cors`, so the browser can't see whether the script actually saved the entry; the error message only appears if the visitor is offline. |

## 8. Non-functional (`NFR`)

| ID | Requirement | Status |
|---|---|---|
| NFR-01 | **Hosting**: GitHub Pages from the `main` branch of this repository; no servers, no monthly cost. | Live |
| NFR-02 | **Publishing**: a change goes live only when it is merged into `main` (see [`AGENTS.md`](../AGENTS.md) § 5). | Live (process added 2026-12-12) |
| NFR-03 | **Privacy**: no advertising, analytics or tracking scripts. Known outside requests: Google Fonts, YouTube (videos and thumbnails), Google Apps Script (forms only, on submit). | Live |
| NFR-04 | **Speed**: pages should load quickly on a phone over 4G. | Live — gap: several gallery photos are 2–5.5 MB each; see roadmap. |
| NFR-05 | **Accessibility**: images have alt text; readable contrast; works by keyboard; text readable when the phone's text size is increased. | Live — not yet audited. |
| NFR-06 | **Size limits**: no file over 100 MB (GitHub limit); whole site well under 1 GB (GitHub Pages limit). Today: ~290 MB, of which ~250 MB is summit audio. Summit MP3s are encoded for speech (mono, ~64 kbps) with unchanged file names (OQ-02). | Live |
| NFR-07 | **Public repository**: nothing private or secret is committed (see [`AGENTS.md`](../AGENTS.md) § 3). | Live |
| NFR-08 | **Docs not published**: the project documentation is kept in the repository but excluded from ur-bam.com ([ADR 0002](decisions/0002-docs-in-repo-not-on-site.md)). | Live |

---

## 9. Out of scope (for now)

- Online registration or payments for events (the 2026 registration page was replaced by the recap).
- Member accounts or sign-in of any kind.
- A blog or news feed.
- Hosting video ourselves (videos stay on YouTube).

## 10. Change log

| Date | Change | By |
|---|---|---|
| 2026-12-12 | First version, written from the live site so future changes can reference IDs. | Stephen (with Claude) |
| 2026-12-12 | HOME-10 Save the Date hero with photo collage replaces HOME-01 (background video removed); NAV-08 banner now points to registration/updates. | Stephen (with Claude) |
| 2026-12-12 | Added EVT-01…04 (Past Events page, inspired by the Caleb Summit "Previous Summits" page — idea only). NAV-07: Past Events added to menu; footer links Past Events instead of Summit 2026 Recap. | Stephen (with Claude) |
| 2026-12-12 | Phase 0 decisions: added S27-01…07 (Summit 2027 page), NAV-07 (one menu; replaces NAV-02), NAV-08 (2027 banner); SPK-04 date removed; NFR-06 audio compression. | Stephen (with Claude) |
| 2026-12-12 | Reviewed and accepted by the developer. NFR-02: agents merge their own PRs (AGENTS.md § 5a). | Stephen (with Claude) |
