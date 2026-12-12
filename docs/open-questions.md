# Open questions

Decisions not made yet. **Don't build on an open question** — build around it or ask. Each has a
recommendation so the team can just say "yes".

When resolved: move it to **Resolved** with the answer and date, then update requirements.

---

### OQ-03
**Who owns the Google Apps Scripts and spreadsheets behind the forms, and is spam a problem?**
The sign-up and speaker scripts aren't in this repository. Which Google account owns them, where do
the entries go, and who checks them? Have there been junk sign-ups? **Recommendation:** record the
owner and sheet names (privately — not in this public repo) and add a simple hidden "honeypot"
field if spam appears.

### OQ-06
**Who besides Stephen can approve changes?** Should another Ur-BAM team member review content
changes (wording, beliefs, bios) before they go live? Agents now merge routine changes themselves
([`AGENTS.md`](../AGENTS.md) § 5a). **Recommendation:** anything that changes the About page
wording or team bios waits for a team member's OK before merging.

### OQ-07
**How will Summit 2027 registration work?** Registration opens March 1, 2027. Will it be a form on
this site (like the 2026 registration page, sending to Google Sheets), an outside service, or by
email? Is there a fee? **Recommendation:** a form page on this site (`/summit-2027-register` or a
section of `/summit-2027`), built before March 1, with payment — if any — handled outside the site.

### OQ-08
**Summit 2027 venue and programme.** The venue in Baltimore is "to be announced", and the schedule,
speakers and any city tour are "details to follow". Add them to `/summit-2027` as they're confirmed.

---

## Resolved

### OQ-00 — Where does the project documentation live? *(resolved 2026-12-12)*
In this repository (`AGENTS.md`, `docs/`), excluded from the published site by `_config.yml`.
→ [ADR 0002](decisions/0002-docs-in-repo-not-on-site.md), NFR-08.

### OQ-01 — What's next after the 2026 summit? *(resolved 2026-12-12)*
**Ur-BAM Summit 2027: Friday & Saturday, June 25–26, 2027, Baltimore, MD.** Venue to be announced;
registration opens March 1; details to follow. A new save-the-date page `/summit-2027` sits next to
the 2026 recap (which stays). The announcement bar and the highlighted menu button point to it.
→ S27-\*, NAV-04, NAV-07.

### OQ-02 — Where should summit audio live? *(resolved 2026-12-12)*
Keep the 2026 MP3s here but compress them for speech (mono, ~64 kbps), keeping the same file names
so links keep working. Decide outside hosting before adding another summit's audio. → NFR-06.

### OQ-04 — Same menu on every page? *(resolved 2026-12-12)*
Yes: one menu everywhere — *Home · About · Who We Are · What We Do · Contact* and the highlighted
current-summit button (now **Summit 2027**). The 2026 recap stays in the footer. → NAV-07.

### OQ-05 — What about `/speaker-submit`? *(resolved 2026-12-12)*
Keep it working; drop the date from its heading ("Ur-BAM Summit — Speaker Submission") so it can be
reused for 2027. → SPK-04.
