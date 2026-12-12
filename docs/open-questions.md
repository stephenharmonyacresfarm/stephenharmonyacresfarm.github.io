# Open questions

Decisions not made yet. **Don't build on an open question** — build around it or ask. Each has a
recommendation so the team can just say "yes".

When resolved: move it to **Resolved** with the answer and date, then update requirements.

---

### OQ-01
**What's next after the 2026 summit?** The home page still leads with "The 2026 Ur-BAM Summit has
wrapped!". Is there a 2027 summit (date, place) or other news to feature? **Recommendation:** keep
the recap banner until there's a new date, then add a `summit-2027` page alongside the 2026 recap
(never replacing it, so shared links keep working).

### OQ-02
**Where should summit audio live long-term?** The 2026 talks take ~250 MB of the site's ~1 GB
GitHub Pages allowance, and one file (81 MB) is close to GitHub's 100 MB per-file limit. Options:
(a) keep MP3s here and compress them (a talk at 64 kbps mono is ~25 MB with little loss for speech);
(b) host audio on an outside service (e.g. Cloudflare R2 or archive.org) and link to it;
(c) YouTube only. **Recommendation:** (a) for 2026 now; decide (b) before adding another summit.

### OQ-03
**Who owns the Google Apps Scripts and spreadsheets behind the forms, and is spam a problem?**
The sign-up and speaker scripts aren't in this repository. Which Google account owns them, where do
the entries go, and who checks them? Have there been junk sign-ups? **Recommendation:** record the
owner and sheet names (privately — not in this public repo) and add a simple hidden "honeypot"
field if spam appears.

### OQ-04
**Should every page have the same menu?** Home shows *About · Who We Are · What We Do · Contact ·
Summit 2026*; About and Summit show *Home · About Ur-BAM · Who We Are · Contact · Summit 2026*.
**Recommendation:** one menu everywhere — *Home · About · Who We Are · What We Do · Contact ·
Summit 2026* — with the links on inner pages pointing to the home-page sections.

### OQ-05
**Should `/speaker-submit` stay live** now the 2026 summit is over? It still says "Ur-BAM Summit
2026 | June 26th" and still sends to the speaker spreadsheet. **Recommendation:** keep the file but
change the heading to "Ur-BAM Summit — Speaker Submission" without a date, or take it down until the
next event.

### OQ-06
**Who besides Stephen can approve changes?** Should another Ur-BAM team member review content
changes (wording, beliefs, bios) before they go live? Agents now merge routine changes themselves
([`AGENTS.md`](../AGENTS.md) § 5a). **Recommendation:** anything that changes the About page
wording or team bios waits for a team member's OK before merging.

---

## Resolved

### OQ-00 — Where does the project documentation live? *(resolved 2026-12-12)*
In this repository (`AGENTS.md`, `docs/`), excluded from the published site by `_config.yml`.
→ [ADR 0002](decisions/0002-docs-in-repo-not-on-site.md), NFR-08.
