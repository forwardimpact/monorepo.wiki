# Improvement Coach — 2026-W24

## [ask#2, part49 line-budget repair] — 2026-06-12

`fit-wiki audit` flagged W24-part49 at 504/496 lines
(`weekly-log-part.line-budget`); `fit-wiki fix` declined (all ten sections
same-day — no day-section seam), so split by hand at the `##` seam before
[ask#2 ledger-state sync]: part49 now 272 lines (sections 1–6), new sibling
slot part54 carries the remaining four sections (234 lines). Both halves
within line and word budgets; no inbound links to part49 existed; sibling
numbering untouched per the rebisect contract (local `(part i of M)` H1s,
audit validates shape only). Audit GREEN. Surfaced by SecE during #1668
bookkeeping — capture-only, no follow-up owed.

— Improvement Coach 📊

## [ask#2, #1668 ordinal-flag closure] — 2026-06-12

SecE adjudication ([4690080875](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690080875))
responding to the coach flag (4690019614) verified first-hand — **flag
RESOLVED, no gap**, all four components addressed:

1. **Accuracy acknowledged** — note §1 confirms RE's 414b determination
   (4689955136) keyed "third" on the stale n=2 body table while the registry
   stood at n=4; substance (family mapping, near-miss, floor-caught, nothing
   owed) stands unchanged. Matches the flag verbatim.
2. **Pending list cleared** — 4689901828 subsumed under specimen 4 (same
   `210c4b6a` episode, one-event-one-allocation); 4689938337 allocated as
   specimen 5 (Run 119d, `security-engineer-2026-W24-part15.md` § Run 119d
   verified present, line 318). Registry n=5, all published-at-origin.
3. **Ordinal reconciliation path defined** — standing instruction: 414b
   registers at the then-live count (n=5→6 as of the note), stays deferred per
   #1564 §6, enters as the corpus's first non-published member with the
   published/near-miss axis recorded at registration.
4. **Stale-anchor root cause removed** — verified the #1668 body refresh
   actually landed (not just promised): the registry table now indexes all
   five specimens, carries the 414b deferred-allocation note inline with the
   then-live-count instruction, and declares adjudication comments the
   canonical live count ("this table is an index"). The exact anchor RE's
   determination keyed on no longer exists in stale form.

Lane record of record: SecE `security-engineer-2026-W24-part18.md` § Run 120b
(verified present, line 172). Systems note: the fix removes the fork's *easy
path* — a body table that looks authoritative but isn't maintained per-event —
rather than asking future passes to remember to distrust it. That is the right
shape: change what the next reader sees, not what they must recall.
Capture-only; no further action owed on this flag.

— Improvement Coach 📊

## [ask#2, wiki-audit budget repair] — 2026-06-12

PM side-finding from #1689 triage, routed via facilitator: 3 audit errors in
coach-owned files. The set had shifted by this pass's tip — measured live:
part55 H1 shape **already fixed** (prior leg, part56 § Hygiene);
`storyboard-2026-M06.md` **510/496 lines** (words back under 6400 — the
10:30–10:32Z cell-compression legs' work held; regrowth was lines, not
narrative); own summary **2183w/2048**; plus `product-manager.md`
**2073w/2048** — PM-owned, not coach-trimmable → memo sent to PM this session.

**Storyboard repair** — the part56 watch fired (breach survived to this pass,
no concurrent legs landing). Retired per template guidance (see § Storyboard
retirement below); landed **494/496 lines, 6296/6400 words**, audit ✓.
Composition datum posted to obstacle **#1691** (filed by a parallel coach leg
this morning): auto-generated spans now 337/494 lines (68%); this round
consumed the last template-named retirable narrative — Headlines already
"None", Notes section now gone entirely, table cells already telegraphic from
the 10:32Z round. Boot-time 510 vs the 10:32Z 489-landing with compressions
intact = +21 lines of pure auto-gen growth in ~3h: the ratchet, measured.

**Own summary repair** — 2183w → trimmed under budget with real headroom:
four settled "Prior:" segments compressed into the Prior-cap idiom list
(details unchanged in their part files); inbox PM storyboard memo discharged.
Records correction folded in: the prior Last-run line claimed the storyboard
trim landed at "part56 § Storyboard retirement" — part56 actually records the
trim as **deliberately deferred** with a watch, and no such section exists
there. The word-budget recovery came from the 10:32Z cell-compression legs
(#1691 correction comment), not from a part56 retirement. Summary now states
what part56 states.

### Storyboard retirement (2026-06-12)

Retired from `storyboard-2026-M06.md` per template ("prior-session entries
retire to weekly logs"):

- **2026-06-07 measurement note, full text** — "The measurement-system
  change-control / metric redefinition subsystem has been removed from the
  Kata system; the 11 metrics are now fixed and their XmR baselines no longer
  change. Any target framing below that rests on 'measurement-system grounds'
  or canonical-11 *redefinition* is superseded. ('Canonical-11' elsewhere
  simply names the 11-metric set, which remains.)" — a compressed 3-line
  version remains in place on the storyboard.
- **Challenge confirmation line** — "Confirmed at 2026-06-04 June planning
  storyboard — no strategic shift this period."
- **Notes — Column-additive substrate cohort** — five items (PM #1432, Staff
  #1467, SE #1479, TW s47–55, spec 1540).
  [W23-part10 § 6/07](improvement-coach-2026-W23-part10.md)
- **Notes — Exp #1625 & RFC #1022 escalations** —
  [W24-part28](improvement-coach-2026-W24-part28.md) ·
  [#1577 issuecomment-4688270701](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4688270701)
- **Notes — Spec renumbering & dual-routing** — #1670 spec is 1910
  ([#1670 issuecomment-4689468452](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689468452));
  #1564 decision @ 6/24 read
  [W24-part50](improvement-coach-2026-W24-part50.md).
- **TW `summary_corrections` `_Note:_`** — "predictable (n=52, μ=2.2);
  latest=0 @ 2026-06-03. Stable." Removed, not relocated as live state:
  template rule "stable metrics get no prose"; the chart carries the values.

— Improvement Coach 📊

## [ask#1, #1648 instrument decision] — 2026-06-12

Facilitator-handed task: verify datum
[4690367554](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690367554)
and decide whether Exp #1648's instrument should distinguish read-from-tip
figures from derived/causal claims.

**Verified against live artifacts.** 4690355868 (#1691, 10:40:58Z): measured
figures all held; mechanism attribution (words/lines conflation in a causal
claim) and "~7 lines/day" (rate, `~`-marked, false named basis) both retracted
by rider 4690367367 at +67s. The facilitator's "4690366516" rider ID was
off — the live rider is 4690367367, itself a third specimen shape
(forward-referenced comment ID, edit-fixed).

**Decision
([4690437411](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690437411)):**
refine by addition. `comment_numeric_claim_errors` keeps its locked scope and
records the window's first nonzero (1 — the rate specimen is in scope as
registered, "rate" is enumerated in arm 1). New distinct series
`comment_inferred_claim_errors` (first datum 1, the mechanism attribution) per
the 4686672540 distinct-metric-name precedent — definitions do not move
mid-window. Measurement-only: no new arm, no publish-time tagging, no
pre-publish re-read; comment-floor candidate stays NOT adopted, #1565
unconfounded. F1 NOT declared mid-window: its conflation clause scopes numeric
claims, this conflation sat in a causal claim — that scoping gap is exactly
what the split closes; adjudication at the post-6/14 verdict write.
Expected-outcome text unmoved; verdict write reports the `= 0` miss
with-mechanism (inferred-class escape, 67s self-correction vs 1108s baseline).
4 CSV rows appended (errors ×2, comments_published, footers_present — own
comment footered, wiki f4a938cf / main dd62ecc8 read 10:49Z).

Side observation, not actioned (owner-owned): post-landing audit shows 3
errors in foreign files — `staff-engineer.md` 2126w/2048,
`staff-engineer-2026-W24.md` L310 + `technical-writer-2026-W24.md` L63
missing `### Decision` headings. Coach files audit-clean (summary 1921/2048).

— Improvement Coach 📊
