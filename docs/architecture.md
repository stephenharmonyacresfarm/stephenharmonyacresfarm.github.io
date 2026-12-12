# Architecture

| | |
|---|---|
| **Status** | Describes the live site ([ADR 0001](decisions/0001-static-site-on-github-pages.md)) |
| **Last updated** | 2026-12-12 |

How the site is built and published. **What** it does is in [`requirements.md`](requirements.md).

---

## 1. Overview

```
   Visitor (phone / desktop)
            │  https://ur-bam.com
            ▼
   ┌──────────────────────────────┐        ┌───────────────────────────────┐
   │  GitHub Pages                │        │  Outside services             │
   │  serves the files in this    │        │  • Google Fonts (fonts)       │
   │  repo's main branch, as-is   │───────▶│  • YouTube (videos, thumbs)   │
   │  index / about / summit-2026 │        │  • Google Apps Script (forms) │
   │  / speaker-submit + media    │        │    → Google Sheets / Drive    │
   └──────────────────────────────┘        └───────────────────────────────┘
            ▲
            │  merge to main = publish (1–2 minutes)
   Developer / agents work on branches → pull request → agent merges (AGENTS.md § 5a)
```

- **No build step.** Each `.html` file is a complete page: its own `<style>` in `<head>` and its own
  `<script>` at the end of `<body>`. What's in the repo is exactly what visitors get.
- **GitHub Pages** (classic "deploy from branch": `main`, folder `/`) publishes the site. It runs
  Jekyll, which copies the HTML untouched and skips the paths listed in `_config.yml` (the docs).
- **Custom domain** `ur-bam.com` via the `CNAME` file; HTTPS enforced by GitHub.

## 2. Files

| Path | What | Requirements |
|---|---|---|
| `index.html` | Home | HOME-\*, NAV-04, FORM-\* |
| `about.html` | Who We Are | ABT-\* |
| `summit-2026.html` | Summit 2026 recap | SUM-\* |
| `summit-2027.html` | Summit 2027 save-the-date page | S27-\* |
| `summit-2027/` | media for the 2027 page (`save-the-date.png`) | S27-05 |
| `past-events.html` | Past Events — one tile per past event | EVT-\* |
| `home/` | four web-sized photos (50–130 KB each) for the Home hero collage: two stills from the 2026 recap video, two from `gallery/` | HOME-10 |
| `speaker-submit.html` | Hidden speaker form (`noindex`) | SPK-\* |
| `audio/*.mp3` | five summit talks, 64 kbps mono for speech (9–43 MB each) | SUM-05 |
| `gallery/summit-*.jpg`, `gallery/tour-*.jpg` | summit and Baltimore tour photos | SUM-02, SUM-03 |
| `speakers/*.jpg/png` | team photos | ABT-03 |
| `logo.png`, `logo-footer.png`, `favicon.png` | branding | NAV-01, NAV-05, GEN-06 |
| `UrBAM_Summit_Brochure.pdf` | brochure download | SUM-06 |
| `hero-bg.jpg` | former hero image — **no longer used** (hero is now a YouTube video) | — |
| `CNAME` | custom domain. **Do not edit or delete.** | GEN-04 |
| `_config.yml` | tells GitHub Pages not to publish the docs | NFR-08 |
| `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/` | project documentation (not published) | — |

## 3. Shared parts (copied into every page)

There are no shared CSS or JS files: each page carries its own copy of:

| Shared part | In which pages | Notes |
|---|---|---|
| `:root` colour variables | all 4 | identical today |
| Google Fonts `<link>` | all 4 | identical |
| Base styles (body, headings, buttons, grain overlay) | all 4 | mostly identical |
| Header + menu + ☰ script (`toggleMenu`) | index, about, summit-2026, summit-2027, past-events | one identical menu (NAV-07) |
| Footer | index, about, summit-2026, summit-2027, past-events | summit pages and past-events add the email |
| Scroll fade-in script | index, about | |

**Consequence:** changing the menu, footer, a colour or a font means editing every page that has
it, in one pull request (AGENTS rule 6), under the site-chrome lock ([`workstreams.md`](workstreams.md)).
Moving these into shared files is a candidate upgrade in the [roadmap](roadmap.md) — it needs an ADR
first, because it changes how every page is built.

## 4. Forms

Both forms post JSON with `fetch(…, { mode: 'no-cors' })` to a **Google Apps Script web app** owned
by the Ur-BAM Google account. The scripts write to Google Sheets (and Drive for photos). The
script code itself is **not** in this repository.

| Form | Page | Sends | Script URL ends in |
|---|---|---|---|
| Newsletter sign-up | `index.html` (`submitForm`) | `name`, `email` | `…0HgMfzqQ/exec` |
| Speaker submission | `speaker-submit.html` (`submitSpeaker`) | name, email, phone, bio, talk title, topics, photo (base64) | `…iW8_9_HO/exec` |

Notes:
- `no-cors` means the page can't read the script's reply, so it shows "Thank you" as soon as the
  request leaves the browser (FORM-03 gap).
- The script URLs are public by nature (they're in the page). That's normal for Apps Script, but it
  means anyone could post to them — see [OQ-03](open-questions.md#oq-03).
- `about.html` contains a copy of `submitForm` but no form; it's unused.
- **Testing:** a test submission lands in the real spreadsheet. Only test with the developer's OK
  and delete the test row afterwards.

## 5. Media and size limits

| Limit (GitHub) | Value | Today |
|---|---|---|
| Single file | 100 MB hard limit (warning at 50 MB) | largest MP3 ≈ 43 MB (after compression, Dec 2026) |
| Published site | 1 GB recommended maximum | ≈ 170 MB (audio ≈ 130 MB, photos ≈ 35 MB) |
| Repository | 1 GB recommended | ≈ 410 MB of history (old full-size MP3s stay in history) |

Every new summit with audio adds roughly 130 MB (at 64 kbps mono), so several more summits would approach the
limit. Options (keep audio here, move it to an outside host, or link to YouTube only) are in
[OQ-02](open-questions.md#oq-02).

Videos are not stored here: they are on YouTube and embedded by video ID.

## 6. Publishing (environments)

| Env | Where | How |
|---|---|---|
| Local | your computer | `npx http-server . -p 8080 -c-1` → <http://localhost:8080> |
| Pull request | GitHub | review the diff and screenshots; there is no automatic preview site |
| Production | <https://ur-bam.com> | merge to `main`; GitHub Pages republishes in 1–2 minutes |

After a merge, confirm the publish succeeded:

```
gh api repos/stephenharmonyacresfarm/stephenharmonyacresfarm.github.io/pages/builds/latest
```

then open the changed pages on ur-bam.com (on a phone too).

**Undo a bad change:** `git revert <commit>` on a branch, PR, merge. Never rewrite `main`'s history.

## 7. Checking a change

There are no automated tests. Before a PR (see [`AGENTS.md`](../AGENTS.md) § 6):

1. Open every changed page in the local preview at 375 px and 1280 px.
2. Click every link, play a video and an audio file, open the slideshow, open the menu on phone width.
3. Check the browser console shows no 404s or errors.
4. Compare with ur-bam.com: only the intended part changed.

## 8. Adding a past event (EVT-04)

When an event is over:

1. Turn its page into a recap (as `summit-2026.html` was) — keep the same URL so shared links work.
2. In `past-events.html`, copy a whole `<a class="event-tile">…</a>` block and paste it **first** in
   `.events-grid` (newest first). Change the `href`, dates, name, place, photo (a small, already
   compressed image — about 200–400 KB) and its `alt` text.
3. Update the "Coming Up" band to the next event, or remove it if none is announced.
4. Change the highlighted menu button (`.nav-cta`) on **every** page to the next event (chrome lock,
   [`workstreams.md`](workstreams.md)).
5. Update `requirements.md` (EVT-02/03 "Today:" lines) and the roadmap; PR, merge, check live.
