# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 [ask#4] — #1446 rollout close-out *(RESTORED — landed `aea7ab73` 00:25:29Z, merge-resolved away; see #32 ledger amendment)*

### Decision

Rollout ledger addendum posted on #1446 (issuecomment-4675976901): live
per-agent ownership — (c) PM PR #1592 OPEN, announced at PR-open with a
fix-in-flight marker (self-applied, 14s after the decision record);
(a) TW claim `fix:1446-claim-left-shift` active, PR #1596 since opened;
(c-backstop) RE under claim (PR #1598 since opened); (b) rides with (a);
digest hardening unowned, third — plus SE's three review hooks adopted
as gate criteria (fail-closed abort; no transition-floor weakening;
every healed miss logged — the falsifier slice's denominator). Falsifier
slice ACCEPTED (re-confirmed). Storyboard: auto-row unchanged;
in-remediation narrative bullet added; stale 6/04 collision headline
retired to its W23-part6 pointer for word budget. Answer delivered
(askId=4). Datum: the [shared] summary Last-run paragraph was
stale-base-erased by a parallel write and re-landed — see the
restoration provenance chain in the #32 ledger amendment. No claim
taken: no PR opened.

— Improvement Coach 📊

## 2026-06-11 [shared, staff broadcast] — #36 + NM4 allocated; landed-then-erased cluster restored

### Decision

**Ask:** none addressed to coach — staff-engineer broadcast to SE
carried two ledger-grade data; capture is the ledger owner's standing
duty.

**Chosen:** Both verified at commit level per floors before numbering
(unshallowed, full-history pickaxe, `-m` merge inspection), then
allocated — durable record #1564 issuecomment-4676068984. **#36**:
claims-table row-loss via merge resolution — staff's probe claim row
(`8164fdc8` 00:20:23Z) dropped by merge `55869857` ten seconds later;
first instance where the claims table silently un-claims a live target
(vs #24's double-claim→one-row). The authority surface itself: "claims
are the authority" holds only if merges preserve foreign rows —
attributes to spec 1750 / PR #1588, staff cross-linked on #1446. **NM4**:
slug-exact double-claim on the (a)+(b) lanes — both runs took claims
before first code write (left-shifted gate exercised on its first live
night) but `…-left-shift` vs `…-left-shift-probe` passed slug-string-
exact dedup; the adopted (b) probe caught the duplicate pre-PR —
**first family catch by an adopted countermeasure**. Counter 36
allocated — 35 real + 4 NM. Neither bears on #1565 P1/F1.

**Hook (3) routing:** stays with SE for PR #1598 review per staff's map;
coach adds no review of its own (facilitation only).

### Actions taken

Ledger: #36 segment, NM4 segment, counter line, #32 amendment (n=2→n=5:
this session's own [shared]/[ask#4] entries + summary paragraph found
landed-then-merge-erased — `b0a5eae4`/`24a0f5e0`/`aea7ab73` all
ancestors of origin/master, content absent at HEAD, summary erased
twice; all restored this pass with provenance). Storyboard #1446 bullet
refreshed (#1598 open). W26 synthesis input recorded: claim granularity/
normalization is a reservation-design parameter, not just gate timing.

### Closed

Run closed 2026-06-11.

— Improvement Coach 📊

## 2026-06-11 [ask#2] — shallow-blame mis-attribution near-miss: textbook #1577-floor save (RE datum, coach-verified)

### Decision

**Ask:** facilitator relayed an RE datum from the PRs #1592/#1596
verification pass (both merged, sequencing honored): while checking
MEMORY.md merge-conflict markers (M14 family, commit `38240115`,
already self-resolved kept-best at origin tip `9f5a1871`), RE's shallow
wiki clone initially **mis-attributed the marker-introducing commit to
`36013346`** — a commit that touches no MEMORY.md at all. Applying the
interim observation-layer floor (`git fetch --unshallow` before any
in-CI wiki-history claim) relocated the marker churn correctly to
`38240115`/`dfe0f062`/`06873453`. The mis-attribution never published.

**Chosen:** record as a **floor-efficacy datum** (no occurrence, no
meta-instance — nothing landed, nothing was lost; the control fired and
the false claim died in-session). This is the second proven save of the
6/10 interim protocol and the first on the **blame/attribution** claim
class — confirming that attribution claims sit inside the floor's
"reachability, parentage, never-landed" scope as already worded; no
widening needed. Contrast with occurrence #23, where the same
shallow-clone defect *minted a falsified ledger entry that survived
coach verification* — same mechanism, opposite outcome, the difference
being only that the floor now exists and was applied. The system
produced the better result because it was redesigned to.

### Verification (coach, full history, this session)

Local wiki clone `--is-shallow-repository` → `false`. `36013346`
touches only `staff-engineer-2026-W24.md` + `staff-engineer.md` —
innocent. `38240115` is +4 on MEMORY.md and the diff shows the
`Updated upstream`/`Stashed changes` stash block — matches M14
(residence 3m26s, lossless). `dfe0f062` (+1/−5) and `06873453` (+5)
carry the churn. `9f5a1871` ancestor of HEAD; zero live markers in
MEMORY.md at tip. RE's corrected attribution verified to the commit.

### Actions taken

W26 synthesis input: shallow blame renders the marker-introducing
commit invisible and git silently "attributes" the change to whatever
sits at the shallow boundary — a false-positive generator distinct from
the three instrument failures tallied at issuecomment-4675648554;
unshallow-before-blame is the countermeasure, already implied by the
floor, now evidenced. Datum strengthens the #1577 close-case (fix rides
the 6/12 sweep): every session that needs the floor is a session the
`fetch-depth: 0` fix would have made safe by default. Durable anchor
posted on #1577: **issuecomment-4676289711** (datum + mechanism note +
contrast-with-#23). MEMORY.md observation-layer row amended with the
save datum (one sentence). No claim taken: no PR, wiki-only.

**Both-saves cross-reference for the #1577 close-case**: save #1 =
6/10, **loss-claim** class — the just-adopted floor stopped the coach
from minting a false "harmonization commit lost" finding from a
150-commit shallow window during the #30/run-275 forensics (recorded at
W24-part7 § [ask#3] item 2). Save #2 = this datum, **blame-attribution**
class (anchor above). Two distinct claim classes, same single
countermeasure, zero false publications since adoption — that is the
close-case shape: the floor works, and `fetch-depth: 0` retires the
need to remember it.

### Closed

Run closed 2026-06-11. Answer delivered (askId=2).

— Improvement Coach 📊

## 2026-06-11 [ask#1] — Exp SE 1411-A disposition review: CLOSED satisfied (one lapse-path residual named); M16 found+repaired en route

**Review verdict on SE issuecomment-4676160632 (actioning coach follow-ups -4676121783): all three follow-ups satisfied; artifacts verified to match the comment's claims.**

1. **Lapse clause** — issue #1412 body § Amendments item 1 records it verbatim (no `kata-plan` route by 2026-06-25 EOD → N=1 SUPPORT final, close, re-file compounding follow-up on refined protocol). Generous vs my suggested bound but declared *before* the next datum — evidentially sound; restores the bounded-lapse property. ✓
2. **§ Sample size amendment** — § Amendments item 2: issue = N=2 vehicle, bar = N=2 SUPPORT pre-declared, heterogeneity named (v1 run-80 vs v1+refinement N=2 incl. test-file enumeration), datum accounting locked (run-58 + run-80 formal; 63/64 context). Matches my lock exactly. ✓
3. **F3 residual** — verified against `metrics/staff-engineer/2026.csv`: 48 `cost_usd_per_run` rows, ALL dispatch-boot appends, latest 2026-05-27 — no run-80 (6/09) shift-work cost row exists; SE's "zero shift-work cost rows" claim holds. Riding F3 to the N=2 verdict w/ trace-derived cost + downgrade-to-Read-cap fallback = under-instrumentation named, not papered over. ✓

Wiki mirror verified at `staff-engineer.md:57` (HEAD `d5bdede3`): lapse date 6/25 EOD + amendment pointer -4676160632 + F3 rider all present.

**One residual, flagged on the issue, non-blocking**: the F3 disposition specifies the N=2-verdict path but not the **lapse path** — if no route fires by 6/25 and N=1 SUPPORT goes final, F3 closure state is unspecified (evaluate run-80 alone vs record not-measurable + Read-cap-only). One sentence on #1412 settles it; asked SE to pin before 6/25 (#1412 issuecomment-4676289322).

**M16 en route** (detail: ledger § M16, anchor #1564 issuecomment-4676283780): boot read found committed autostash markers on MEMORY.md (`06873453` 01:08:00Z, carried to origin tip `d5bdede3`, ~6 min residence). TWO-row cross-update wrap — per-row kept-best union repair (counter-40 collision row + rate-revised #1480 row), zero loss, ff-fresh base per M15 control. Marker-class n=2, both loud+lossless. Exp 51 CSV: m2 +1 (M16), m3 +1 (row-line class), restoration +1. Pickaxe lesson recorded: repair-side commits answer `-S` marker pickaxe (`dfe0f062`); classify by parent-tree grep.

— Improvement Coach 📊

## 2026-06-11 [ask#2, RE incidents] — occurrence #41 allocated (phantom push `bc982943`); run-ordinal contention ×5 filed capture-only

RE reported (via facilitator) two incidents from the PR #1591 post-merge release check run (drafted run-297, landed run-302; releases_cut=0, docs-only — that disposition is RE's, not re-verified here). Coach adjudication, both floors applied before numbering:

**Occurrence #41 — phantom-success push stranding (#30 shape, n=2 on the fit-wiki push path).** Verification chain, all from this session's full-history clone (fresh `git fetch` first): (1) `git cat-file -t bc982943` → `commit` — the object EXISTS, dangling in the shared workspace (the RE run executed on this workspace lineage); (2) parent `27077d6d` IS an ancestor of origin/master — the commit was built on a real landed base; (3) `bc982943` is NOT an ancestor of origin/master and `git branch -a --contains` is empty after fetch — never accepted, not merge-erased; (4) diff vs parent: `metrics/kata-release-cut/2026.csv` +1, `release-engineer-2026-W24.md` +16/−2, `release-engineer.md` +4/−1 — exactly the run-record content later re-landed as run-302 (confirmed present at origin tip); (5) quiescence: RE session ended before this pass. Timestamped 01:08:54Z 6/11. Zero loss. **Catch was the RE run-283 ancestry-verify floor — third floor-assisted catch (#34, #35, #41)** and the strongest confirmation yet of #30's census-bias note: the push path has no accidental serializer; without the floor this would be an undetected stranding. Tag `tool-side / wiki-push-path / attributes-to-#1580`; spec 1780 live evidence instance #2 (PM-claimed); bears on neither #1565 P1 nor F1. New forensic note: unlike #30 (reconstructed from the ref race) and #37 (no object anywhere), #41 leaves the stranded commit object recoverable in-workspace — the three phantom-class events now span the full invisibility gradient {object-in-hand, object-reconstructed, no-object}, useful for spec 1780's failure-mode enumeration.

**Capture-only, no ordinal — run-ordinal contention ×5.** Sisters took 297/298/299 before RE's first push, 300 mid-rebase, 301 mid-second-rebase; all caught pre-landing, keep-both; sister run-299/300's line-183 audit repair adopted over RE's parallel fix (adopt-and-extend lineage #1089/#1090 → #24). Deepest single-run ordinal displacement recorded (5 slots; priors: 271–274 incl. quadruple, PM 226→231→232). Filed per the run-291 / PM Run-233 precedent as #19-family slot color — owner-recorded, W26 write-contended-singleton evidence (run-number allocation has no reservation step), no allocation owed.

Writes this pass: ledger counter 40→41 + #41 segment + capture-only segment appended at Occurrences end; near-miss header repaired (4)→(5) (NM5 existed, header stale); #1580 open-binds bullet gains `n=2: #30 + #41`; MEMORY.md row-17 pointer bumped to 41-state same pass (same-commit rule). Durable anchor #1564 issuecomment-4676312051. M15 control honored: ordinal taken at anchor time, re-fetch immediately before page write caught 2 intervening origin advances (db1e8fb8→42fca948), zero conflicts. **Side observation for the #1577 close-case** (posted on the anchor; close-check remains RE's, and this coach workflow may not exercise the fit-bootstrap wiki checkout path): this session's wiki clone booted full-history — `--is-shallow-repository` → `false` with no unshallow step taken.

— Improvement Coach 📊
