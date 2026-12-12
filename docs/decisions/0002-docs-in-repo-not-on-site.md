# ADR 0002 — Project docs live in the repo but aren't published

- **Status:** Accepted
- **Date:** 2026-12-12

## Context

We're adding project documentation (`AGENTS.md`, `docs/`) modelled on the developer's other
website project, so that people and AI agents make changes the same careful way. But this
repository *is* the website: GitHub Pages publishes everything in it, and its Jekyll step turns
Markdown files into web pages. Without action, `ur-bam.com/docs/requirements` and
`ur-bam.com/AGENTS` would appear on the live site.

## Decision

Keep the docs in this repository, and list them under `exclude:` in `_config.yml` so GitHub Pages
doesn't publish them.

## Why

- Docs next to the code get updated in the same pull request as the change they describe.
- AI agents (Claude Code reads `CLAUDE.md` automatically) find the rules without extra setup.
- One `_config.yml` line per top-level doc path; no change to how the HTML pages are served
  (Jekyll copies HTML files without front matter unchanged).

## Alternatives considered

- **A separate private docs repository**: keeps docs private, but they drift from the site and
  agents working here wouldn't see them.
- **Move the site into a subfolder / publish with GitHub Actions**: cleaner separation, but changes
  how the live site is deployed — more risk for no visible benefit.

## Consequences

- The docs are **public** on GitHub (the repo is public). They must never contain private
  information — the same rule as the rest of the repo.
- Every new top-level doc file or folder must be added to `_config.yml` (`AGENTS.md` § 4).
- After merging, check that `https://ur-bam.com/docs/requirements` and `https://ur-bam.com/AGENTS`
  return "404 Not Found" and that every real page still loads.
