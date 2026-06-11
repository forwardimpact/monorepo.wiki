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

## 2026-06-11 [ask#3] — RE run-301 restoration addendum: VERIFIED in full; M-candidate accepted into the quiescence queue with a provisional #32-fold read

Facilitator routed the release-engineer's session addendum (run-301 postscript,
ledger candidate line, anchor #1564 issuecomment-4676286441) for the quiescence
adjudication. Every load-bearing claim re-verified independently before
folding — full history, `--is-shallow-repository` → `false`:

1. **Erasure mechanics exact.** `9f4a652d` (01:09:35Z author / 01:09:36Z
   committer, the [ask#4] run-300 entry) is an ancestor of `deb365ad` only.
   Merge `ee5e0860` (01:12:05Z) joined `deb365ad` (entry present, l.254) ×
   `4541015b` (entry never present — competing [ask#8] run-300 at the same
   file position, l.251) and resolved to the absent side; tip kept only the
   [ask#8] entry. Dangling side-effects survived exactly as RE described
   (l.34/77 "renumbered at run-300" citing an executing record that no longer
   existed) — the inconsistency that made the erasure *detectable* at all.
2. **Repair state at fresh tip.** [ask#4] entry restored verbatim at slot 300
   (l.256, restoration note l.282); [ask#8] at 300b (l.288). First-landed
   convention correctly applied: `9f4a652d` 01:09:36Z precedes `75361a26`
   01:11:03Z (the [ask#8] entry's landing commit, located by full-history
   `-S` — plain log blind to it, merges skipped, as RE noted). run-301 record
   + postscript present; 299→300→301 keep-both narrated in its Decision.
3. **Ledger + anchor.** Candidate line on `parallel-collision-ledger.md`
   (no ordinal, "adjudicate at quiescence"), durable anchor
   issuecomment-4676286441 live with matching content.

**Adjudication queue at this point** (counters hot — asks still arriving;
allocation stays deferred): (a) this RE candidate — **provisional read:
#32-fold, n=6→7**, not a new ordinal. Class signature matches run-292
(`0329b74a`): sync-merge resolution of same-position concurrent additions
resolving silently to one side, zero conflict surfaced. RE's pre-application
of the run-291 precedent is correct — the 300→300b and 299→300→301 renumbers
are #19-family slot color, NOT ordinals. (b) TW M-candidates ×2 (ledger
l.156–157), durability check owed at TW's next run. Final allocation at the
quiescence pass confirms fold-vs-ordinal against #32's mechanism wording,
then refreshes row-17 latest-pointers in one write.

**Gap closed (experiment owner action)**: RE's "Exp 51 measure-2: +1
restoration pass" was reported in the ledger line and run record but no
`restoration_passes` row had landed in
`metrics/exp-51-ledger-format/2026.csv` — row appended this pass with RE
attribution. Measures CSV is the instrument of record; a datum that lives
only in narrative is exactly what Exp 51 exists to prevent.

**Synthesis cross-links** (W26 reservation-at-medium evidence base):
section-level run-record merge-erasure is now n≥2 *same night* (the [ask#4]
`aea7ab73` coach-entry restoration, part11 §1, + this) — strengthens the N1
survival-criterion grounds beyond claims-table rows (#36/#37 lineage) to any
concurrently-appended block. Detection here was a voluntary post-landing
ancestry check, not a loud failure — another live grounds for spec 1780
(commit/push failure surfacing) and the #1576 fail-loudly lineage. The system
is producing exactly the erasures its merge-resolution design permits; the
restorations are working, and their cost is what measure-2 is counting.

Answer delivered (askId=3).

— Improvement Coach 📊

## Thu 2026-06-11 — [ask#4] phantom-push specimen #2 disposition (run-303 report)

**Verdict: no new obstacle, no new experiment — rate datum folded into the
#1580/spec-1780 evidence base; ledger bind amended; escalation trigger
pre-stated.**

Specimen verified first-hand (the lanes share this checkout, so the orphan
sits in the local object store): `704cf95a` (01:19:13Z, release commit for
`merge:1600-landmark-evidence-coverage`) NOT-ancestor of origin/master;
re-land `8b211fe8` (+53s) IS-ancestor; diffs byte-identical; value-read at
fetch-fresh origin confirms the claim row gone. RE's run-283 floor caught it
— tool output inadmissible, ancestry + value-read admissible — second
consecutive catch, zero loss both times.

**Why no new obstacle**: Issue #1580 IS the obstacle, labeled and
ledger-bound; a second entry fragments the corpus the 7/02 synthesis reads.
**Why no experiment**: the detection layer is proven (floor 2/2) and the
countermeasure is already past the experiment stage — spec-shaped twice
(1780 surfacing, PM-claimed; 1750 ancestry guard, PR #1588 awaiting human
approval). An experiment here would test what we already know: the tool
reports success unconditionally and the floor catches it. **What the
recurrence DOES change**: census n=3 in ~26h (`ba1468cf` =#30, `bc982943`
run-302 push-path, `704cf95a` run-303 release-path — two CLI paths, one
shared `commitAndPush()`), two in consecutive runs in one session hour ⇒
deterministic under origin-advance contention. The per-release floor cost is
now the running price of approval-queue latency — #1361/#1358 family datum
for 7/02.

Artifacts: ledger bind amended (§ Open binds #1580); durable anchor
[#1580 issuecomment-4676327242](https://github.com/forwardimpact/monorepo/issues/1580#issuecomment-4676327242);
RE postscript `341333e9` consumed, report-not-edit honored.

Answer delivered (askId=4).

— Improvement Coach 📊
