# Ur-BAM — website

The public website for **Ur-BAM (Urban – Business as Mission)** at <https://ur-bam.com>: who we
are, what we do, a newsletter sign-up, and the recap of the 2026 Ur-BAM Summit (photos, talk
videos and audio).

> **This repository is public** (GitHub Pages serves the site from it). Never commit passwords,
> private contact details, form submissions or anything else that shouldn't be on the internet.

**Status:** live. Plain HTML pages, no build step, published by GitHub Pages from the `main`
branch. Documentation added December 2026 so changes can be made safely and consistently.

## Start here

- **Working on this site (person or AI agent)?** Read [`AGENTS.md`](AGENTS.md) first.
- **What the site does (the spec):** [`docs/requirements.md`](docs/requirements.md)
- **How it's built and published:** [`docs/architecture.md`](docs/architecture.md)
- **Look and feel — keep it this way:** [`docs/design-system.md`](docs/design-system.md)
- **Still undecided:** [`docs/open-questions.md`](docs/open-questions.md)
- **Planned and possible upgrades:** [`docs/roadmap.md`](docs/roadmap.md)

## Folder map

```
index.html           Home page                      → ur-bam.com/
about.html           Who We Are                     → ur-bam.com/about
summit-2026.html     Summit 2026 recap              → ur-bam.com/summit-2026
summit-2027.html     Summit 2027 save the date      → ur-bam.com/summit-2027
summit-2027/         media for the 2027 page
past-events.html     Past Events (event tiles)      → ur-bam.com/past-events
home/                web-sized photos for the Home hero collage
speaker-submit.html  Hidden speaker form (noindex)  → ur-bam.com/speaker-submit
audio/               summit talk MP3s
gallery/             summit and city-tour photos
speakers/            team photos (About page)
logo.png, logo-footer.png, favicon.png, UrBAM_Summit_Brochure.pdf
CNAME                custom domain (ur-bam.com) — do not edit
_config.yml          tells GitHub Pages which files NOT to publish (the docs)

AGENTS.md            rules every agent and contributor must read
CLAUDE.md            points Claude Code at AGENTS.md
docs/
  requirements.md    what the site does (requirement IDs)
  architecture.md    files, hosting, forms, media, publishing
  design-system.md   colours, fonts, components, breakpoints
  workstreams.md     who edits which files when several people/agents work at once
  roadmap.md         planned and candidate upgrades
  open-questions.md  decisions waiting on the Ur-BAM team
  decisions/         ADRs — why big choices were made
  source/            where the source material lives (white paper, brochure)
```

The documentation files are kept in the repository but are **not published** to ur-bam.com
(see [`_config.yml`](_config.yml) and [ADR 0002](docs/decisions/0002-docs-in-repo-not-on-site.md)).
They *are* visible to anyone who opens the repository on GitHub.
