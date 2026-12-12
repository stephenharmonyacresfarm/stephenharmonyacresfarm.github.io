# AGENTS.md — rules for every agent on this project

**Read this whole file before doing anything.** It applies to every AI agent (Claude Code or any
other) and every human contributor. If something here conflicts with a task you were given, stop
and ask the developer (Stephen) — do not guess.

## 1. What this project is

The public website of **Ur-BAM (Urban – Business as Mission)**, <https://ur-bam.com>. Ur-BAM is a
network of Anabaptist families, practitioners and partners who start locally owned, Christ-centred
businesses in neglected towns and city neighbourhoods. The site explains the vision, introduces
the team, collects newsletter sign-ups, and hosts the recap of the 2026 Ur-BAM Summit.

It is a **live site**. Every commit on `main` is published to ur-bam.com within a minute or two.

**The site is public, and so is the code.** The repository is a public GitHub repo (GitHub Pages
serves the site from it). Anything you commit can be read by anyone.

## 2. Required reading (in this order)

| # | File | Why |
|---|---|---|
| 1 | `AGENTS.md` (this file) | Rules |
| 2 | [`docs/requirements.md`](docs/requirements.md) | **What** the site does. Every requirement has an ID (`SUM-04`). This is the spec. |
| 3 | [`docs/architecture.md`](docs/architecture.md) | **How** it is built and published: files, forms, media, hosting |
| 4 | [`docs/design-system.md`](docs/design-system.md) | Colours, fonts, components — **before any visual change** |
| 5 | [`docs/workstreams.md`](docs/workstreams.md) | Who owns which files when several agents work at once |
| 6 | [`docs/open-questions.md`](docs/open-questions.md) | Things **not** decided. Never build on an open question without a decision. |
| — | [`docs/decisions/`](docs/decisions/) | Why big choices were made (ADRs). Read the ones your task touches. |
| — | [`docs/source/`](docs/source/) | Where the Ur-BAM team's own material lives (white paper, brochure). Source, not the spec. |

## 3. Golden rules

1. **The requirements doc is the spec.** Build what it says. If you think it is wrong or missing
   something, write it in `docs/open-questions.md` and tell the developer — do not quietly build
   something different.
2. **Keep the look and layout.** The current style (colours, fonts, spacing, section layout,
   wording tone) is the approved design. Don't restyle, reorder sections, or "modernise" anything
   unless the task explicitly asks for it. New sections and pages reuse the existing patterns in
   `docs/design-system.md`.
3. **Reference requirement IDs** in every commit message, PR title/description, and in an HTML
   comment above any non-obvious markup that exists because of a requirement:
   `<!-- SUM-05: audio player + MP3 download for each talk -->`.
4. **Agents commit, open the PR, and merge — through a pull request, never straight to `main`.**
   `main` is the live site. The developer has authorised agents to do the whole cycle themselves
   once a task is asked for: branch → commit → push → pull request → merge → check the live site
   (§ 5a). Never commit or push directly to `main`, and never force-push it.
5. **Public repository — nothing private.** No passwords, API keys, private phone numbers or home
   addresses, form submissions, sign-up lists, or unpublished drafts. Contact details that are
   already on the public site (e.g. `connect.urbam@gmail.com`) are fine.
6. **Shared parts change everywhere at once.** The header/navigation, footer, colour variables and
   fonts are copied into every page (see architecture § 3). If you change one, change it in
   **every** page in the same pull request, so the pages never drift apart.
7. **Phone first.** Check every change at 375 px wide before desktop. Text stays readable, buttons
   easy to tap, nothing scrolls sideways.
8. **Plain HTML, CSS and JavaScript.** No build step, framework, package manager or bundler unless
   an ADR in `docs/decisions/` approves it. A page must keep working when opened from the files.
9. **Keep files small.** Compress photos before adding them (aim under ~500 KB, max 2000 px wide).
   GitHub refuses files over 100 MB; the whole site should stay well under 1 GB (architecture § 5).
10. **No third-party trackers, ads or analytics scripts** without an ADR.
11. **Don't break links.** Pages use clean URLs (`about`, `summit-2026`, not `about.html`). Never
    rename or delete a page, PDF or MP3 that is linked from elsewhere without the developer's OK —
    people have shared these links.

## 4. Keeping docs true

Docs are part of the site. In the **same change** as your edit:

| If you… | …then update |
|---|---|
| add/change/drop a requirement (only with developer approval) | `docs/requirements.md` + its change log |
| add a page, form, media folder, outside service or publishing step | `docs/architecture.md` |
| change a colour, font, spacing or reusable component | `docs/design-system.md` |
| make a choice that's hard to reverse (new service, build tool, media host) | add `docs/decisions/NNNN-title.md` |
| resolve an open question | move it to "Resolved" in `docs/open-questions.md`, update requirements |
| finish a roadmap item | tick it in `docs/roadmap.md` |
| add a new top-level documentation file or folder | add it to `exclude:` in `_config.yml` so it isn't published |

Never renumber or reuse requirement IDs. Strike through dropped ones.

## 5. Working in parallel

- Each agent works in its **own branch** (and git worktree if several run at once):
  `ws/<workstream>/<short-task>` (e.g. `ws/summit/add-2027-page`). Docs-only work may use
  `docs/<short-task>`.
- The only remote is `origin` (GitHub). Don't add others.
- One task = one branch = one pull request. Keep PRs small and focused.
- Rebase on `main` before opening a PR. Never force-push `main`. Never commit to `main` directly.
- **Site chrome is single-writer**: only one branch at a time may change the shared header/nav,
  footer, `:root` colour variables or fonts across pages. Claim it in `docs/workstreams.md` § Locks
  before starting; release it when merged.
- If you find work outside your task, note it in your PR description under "Follow-ups" — don't do it.

## 5a. Committing and publishing (standard practice)

Agents don't need to ask before committing, pushing their branch, opening a PR, or merging it.
For every task the developer asks for:

1. **Branch** off an up-to-date `main` (§ 5 naming).
2. **Commit** in small, logical steps using the § 8 commit format, ending with your tool's
   co-author line.
3. **Push** the branch and **open a PR** (`gh pr create`) whose description lists requirement IDs,
   what changed, screenshots for visual changes, and follow-ups.
4. **Merge** it yourself (`gh pr merge --squash --delete-branch`) once every box in § 6 is ticked.
5. **Check the live site** (architecture § 6): the Pages publish succeeded and the changed pages look
   right on ur-bam.com. If anything is wrong, fix it at once with a `git revert` PR.
6. **Report** to the developer: the PR link, what went live, and anything you couldn't check.

**Stop and ask first instead of merging** when the change:
- alters the look or layout beyond what the task asked (rule 2), or wording of beliefs or team bios
  on the About page (see [OQ-06](docs/open-questions.md#oq-06));
- renames or deletes a page, PDF or MP3 (rule 11), or touches `CNAME` or GitHub/domain settings;
- deletes files, rewrites history, or affects the forms' Google Apps Scripts;
- fails any § 6 check you can't fix.

In those cases, open the PR, leave it unmerged, and tell the developer why.

## 6. Definition of done

A task is done when **all** of these are true:

- [ ] The requirement IDs it covers behave as written.
- [ ] Looked at in a browser at 375 px (phone) and 1280 px (desktop) using the local preview (§ 7).
      Nothing else on the page moved or changed style unless the task asked for it.
- [ ] Every page that shares a changed part (nav, footer, colours) was updated and checked.
- [ ] All links, images, videos, audio and downloads on the changed pages work (no 404s in the
      browser console).
- [ ] Images have `alt` text; buttons and links have readable labels; the page still works by
      keyboard.
- [ ] Forms: not submitted with fake data unless the developer agreed (submissions go to the real
      Ur-BAM spreadsheets — architecture § 4).
- [ ] Docs updated per § 4.
- [ ] PR description lists requirement IDs, before/after screenshots (phone + desktop) for visual
      changes, and follow-ups.

## 7. Commands

```
npx http-server . -p 8080 -c-1    # local preview at http://localhost:8080 (clean URLs work)
git switch -c ws/<area>/<task>    # start a task
git push -u origin HEAD           # push the branch
gh pr create                      # open the pull request
gh pr merge --squash --delete-branch   # merge it (after § 6 is done) → goes live
gh api repos/stephenharmonyacresfarm/stephenharmonyacresfarm.github.io/pages/builds/latest
                                  # after a merge: check the GitHub Pages publish succeeded
```

There is no build, lint or test command: the files are the site.

## 8. Conventions

- **File names:** lowercase `kebab-case` (`summit-2026.html`, `tour-beehives.jpg`). Pages at the
  top level; media in `audio/`, `gallery/`, `speakers/`. A new event gets its own prefix
  (`gallery/summit-2027-…`) so old links keep working.
- **Links between pages:** clean URLs without `.html` (`href="about"`).
- **CSS:** each page has one `<style>` block in `<head>`. Use the colour variables
  (`var(--terracotta)`) — no new raw hex colours. New tokens go in every page's `:root` and in
  `docs/design-system.md`.
- **JavaScript:** small inline `<script>` at the end of `<body>`. Plain functions, no libraries.
- **Dates in text:** "June 26–27, 2026".
- **Commits:** `<area>: <what> (<IDs>)` — e.g. `summit: add closing talk audio (SUM-05)`.
  End with the co-author line your tool adds, if any.

## 9. When unsure

Ask. A short question to the developer is cheaper than a wrong change on a live site. Write the
question in `docs/open-questions.md` if it affects more than your task.
