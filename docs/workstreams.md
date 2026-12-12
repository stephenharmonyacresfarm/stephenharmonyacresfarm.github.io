# Workstreams — working in parallel

The site is small, so most changes are one person or agent at a time. When several work at once,
each stays inside the files its workstream owns. This file says who owns what, how shared pieces
are changed, and which locks are currently held.

## 1. How it works

1. Pick (or be given) a task from [`roadmap.md`](roadmap.md). Note its workstream.
2. Create a branch (and a git worktree if others are working too): `ws/<workstream>/<short-task>`.
3. Edit **only** paths your workstream owns. Reading anything is fine.
4. Need a change in someone else's paths or in a shared part? See § 3.
5. Open a PR, tick [`AGENTS.md`](../AGENTS.md) § 6, merge it and check the live site (§ 5a).

## 2. Workstreams and owned paths

| Workstream | Owns (may edit) | Requirement areas |
|---|---|---|
| **chrome** 🔒 | the shared parts in every page: `:root` colours, fonts `<link>`, base styles, header/menu, footer, announcement bar; `logo*.png`, `favicon.png` | GEN, NAV |
| **home** | `index.html` page content (between header and footer) | HOME, FORM |
| **about** | `about.html` page content, `speakers/` | ABT |
| **summit** | `summit-*.html` page content, `gallery/`, `audio/`, brochure PDFs | SUM |
| **speaker** | `speaker-submit.html` | SPK |
| **docs** | `README.md`, `AGENTS.md`, `CLAUDE.md`, `docs/`, `_config.yml` | NFR, process |

🔒 = single-writer lock (only one branch at a time).

`CNAME` belongs to no workstream: only the developer changes it.

## 3. Shared parts

The shared parts are **copied into each page** (see [architecture § 3](architecture.md#3-shared-parts-copied-into-every-page)),
so a page-content workstream can accidentally touch them. Rules:

- Page workstreams **don't edit** the header, menu, footer, `:root` block or font link in their page,
  even to "just fix one page". Note it under "Follow-ups" in the PR instead.
- The **chrome** workstream changes a shared part in **every page that has it, in one PR**, after
  taking the lock below.
- Adding a page-specific style (a new class used only on that page) is fine for page workstreams.
- A new colour or font is a design change: developer's OK first, then `design-system.md`.

## 4. Locks currently held

| Lock | Held by (branch) | Since | Purpose |
|---|---|---|---|
| chrome | — | — | — |

Add a row when you take a lock; remove it in the same PR that merges your change.
