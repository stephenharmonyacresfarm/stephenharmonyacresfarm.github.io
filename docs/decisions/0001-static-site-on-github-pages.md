# ADR 0001 — Plain HTML site on GitHub Pages

- **Status:** Accepted (written 2026-12-12 to record the setup the site has used since March 2026)
- **Date:** 2026-12-12

## Context

Ur-BAM needs a simple, attractive public site: a few information pages, a newsletter sign-up, an
event page and media from the summit. There's no budget for hosting and no one to run a server.
Content changes are infrequent and made by the developer (with AI help), not by the team directly.

## Decision

| Layer | Choice |
|---|---|
| Pages | Hand-written HTML, each page self-contained (inline `<style>` and `<script>`) |
| Hosting | **GitHub Pages**, classic "deploy from branch" (`main`, `/`), custom domain `ur-bam.com` |
| Forms | `fetch` to **Google Apps Script** web apps that save to Google Sheets / Drive |
| Video | **YouTube** embeds |
| Audio, photos, PDF | files in this repository |
| Fonts | Google Fonts (Fraunces, Source Sans 3) |

## Why

- **Free and maintenance-free**: no server, database, or updates to install; HTTPS included.
- **What you see is what's live**: no build step to break; any editor (or AI agent) can change it.
- **Forms without a server**: Apps Script is free and puts entries straight into a sheet the team
  already knows how to use.

## Alternatives considered

- **WordPress / Squarespace / Wix**: easier editing for non-developers, but monthly cost and less
  control; changes would not be reviewable in git.
- **A static site generator (Jekyll templates, Eleventy, Astro)**: shared header/footer without
  copying, but adds a build step and tooling. Worth revisiting if the site grows (see roadmap
  "Shared stylesheet and header/footer").

## Consequences

- Shared parts (menu, footer, colours) are copied in every page and must be changed everywhere
  together ([`AGENTS.md`](../../AGENTS.md) rule 6).
- The repository must be **public** (GitHub Pages on a free account), so nothing private can be
  committed.
- Media counts against GitHub's size limits ([architecture § 5](../architecture.md#5-media-and-size-limits)).
- No automatic preview of a pull request; changes are checked locally before merge.
