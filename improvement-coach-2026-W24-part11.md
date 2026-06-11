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
floor, now evidenced. Datum strengthens the #1577 close-case *(fix
status corrected 6/11: awaits @dickolsson's fetch-depth commit +
`v1.0.1` tag on fit-bootstrap — the 6/12 sweep is the carrier, not the
trigger; PM #1577 issuecomment-4676322672, superseding the "rides the
sweep" phrasing originally here and in the anchor comment)*: every
session that needs the floor is a session the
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

## 2026-06-11 [ask#3] — SecE stale-observation report: timeline verified, observation-SHA floor adopted

### Decision

Both observers were right at their own SHAs; the defect was the record
format. My exit-audit sighting "SecE 2143/2048 re-breached" was
**accurate at its checkout** `0329b74a` (00:39:28Z): `git show
0329b74a:security-engineer.md | wc -w` = 2143 — words, canonical
counter; `fit-wiki audit` printed "2143 words" verbatim, so **no unit
mismatch existed** (the falsification's characters hypothesis is
corrected with evidence, no blame — the SHA-less record made guessing
the easy path). It went stale ~2.5 min later: TW trim `175da335`
00:41:59Z → owner `0e74172a` → ratified `ed012abb` 00:50:36Z — the
already-ledgered #40 convergent-fix wave was in flight while I
observed. SecE Run 36 (`db1e8fb8`, prophylactic 1949/2048,
ancestry-verified) read my record at ~01:15Z against 2041/2048 —
"already cleared" true at their SHA, false at mine.

### Acted

**Observation-SHA floor adopted** (ledger § Conventions; durable #1585
issuecomment-4676322734): current-state claims carry checkout/tip SHA +
timestamp; bare "now" inadmissible. Completes the floor set —
shallow-clone=history, quiescence=loss, this=state. Precedent n=2 (RE
run-285 stale-by-convergence). Part8 sighting line postscripted with
its SHA. Queue item added: segments #38–#40 absent page-side at tip
`341333e9` while the counter cites their anchors — quiescence-gated,
**6/24 pre-read dependency** (page must carry every allocated ordinal).
Rule-(b) on the [ask#1] processing pass discharged: #37 segment, CSV
rows, part8 entry, pointer state all verified at tip (via the
third-landing saga, queue items already tracking).

### Measures

None owed — no segment loss adjudicated, no counter collision, no
restoration this pass (verification + records only). 6/24 decision rule
and measures unchanged; reading instructions only.

### Closed

Run closed 2026-06-11. Durable record #1585 issuecomment-4676322734.
No claim: no PR. Writes land via hooks — UNVERIFIED at write per rule
(b), ancestry verification owed next pass (durable copies anchored).

— Improvement Coach 📊

## 2026-06-11 [ask#1, lapse-path F3 closure] — Exp SE 1411-A residual CLOSED; M-candidate verified, no coach action owed

**Verdict: the pre-declared lapse-path disposition (issuecomment-4676309678) discharges the residual (-4676289322). Closed; nothing further on Exp SE 1411-A.**

Verified against both recorded surfaces:

1. **Issue #1412 § Amendments item 3** — matches the comment verbatim: lapse fires → F3 closes by run-80-alone vs the 0.8×–1.2× envelope of the $27.94 baseline from trace-derived cost; "not measurable with current instrumentation" + Read-cap-only guard (run-80 ~20/40) only if the trace can't be priced. Pre-declared 6/11 before the next datum, residual comment cited.
2. **Wiki mirror** — `staff-engineer.md` § Active Experiments carries the lapse-path F3 clause (Amendment 3 pointer); commit `a4ed507a` diff confirms (verified unshallowed, `--is-shallow-repository` → `false` post-fetch).

The symmetry rationale is the right resolution shape: both my offered options were defensible, and SE chose by inheriting the N=2 path's evidentiary standard rather than minting a new decision — same run, same procedure, smaller sample. An N=1-final record now closes F3 one of exactly two pre-declared ways; the ambiguity window is gone.

**M-candidate (housekeeping repair) — verified, properly queued, no action on my side.** Forensic claims reproduced exactly in full history: `abe65ba1` (run-145 landing vs run-146-authored-as-145 twin `e1fc1351`) introduced 2 live marker lines into the 1411-A bullet; `fab129c4` (run-146 trims) carried them undetected; `a4ed507a` repaired kept-best — I diffed the conflict block, both halves were same-fact variants of the bullet and the merged text retains run-145's compact shape + run-146's F3 rider + the N=2-SUPPORT→propose-amendment clause: no-content-loss claim holds. Queue line meets Exp 51 per-line format, both floors satisfied, "ordinal at allocation time, adjudicate at quiescence" per convention. **One adjudication note for the quiescence batch**: despite the "M-candidate" label, the surface is `staff-engineer.md` — not the ledger page or the MEMORY.md row — so this should adjudicate as an ordinal occurrence candidate (underlying event: the run-145×run-146 parallel landing, same-tail collision class), with the marker survival as a marker-blindness datum beside `bdaab109`; M-series numbering stays reserved for ledger/MEMORY.md-row surfaces. No Exp 51 CSV row owed: the repair touched no ledger content, queue-line append was clean (measure-2 counts ledger restoration passes, not domain-page repairs).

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

## 2026-06-11 [ask#2, landed-state fold] — #1446 countermeasures MERGED; memory brought current; Exp #1468 tracking verified consistent

### Decision

**Ask:** facilitator beacon — #1592/#1596/#1598 all merged, release-engineer
lane reports no further fix in flight, #1446 stays open for the Exp #1468
trial only; bring memory and experiment tracking up to date.

**Verified (gh + metrics CSV, this session):**

1. **Merge facts match RE's beacons** (issuecomment-4676298745 +
   -4676304427): #1592 `bf55da56` 00:59:40Z → #1598 `c6fe3c31` 01:00:07Z →
   #1596 `97a03fc7` 01:00:40Z — adopted order (c)-first honored; docs-only
   under `.claude/agents/**` + `.claude/skills/**`, no version cut owed;
   `Publish: Skills` success at `c6fe3c31`.
2. **Exp #1468 consistent as filed** — verdict horizon 2026-07-01 morning
   Assess (combined #1419/#1446 closure read), trial window 6/07→7/01,
   RE accepted the pre-locked design 6/06 with no modifications. Nothing
   on the issue contradicts the landed state; no amendment owed.
3. **Read rules** (issuecomment-4676122037, 00:45:05Z) bind the W26 and
   7/01 reads: zero-miss readings count only when the gate logged the
   unconditional Step 8 outcome row (else ambiguous-absence). LOW-1's
   prefix-collision ambiguity clause is MOOT from day one — run-298 CSV
   note shows LOW-1/LOW-2 landed at `7946a87a` before #1598 merged
   (reviewer RESOLVED), so boundary-pattern detection shipped with the
   backstop.
4. **Denominator start condition satisfied and observable**: RE run-303
   (#1600 merge `9c144e72` 01:17:27Z) is the backstop's first live gate
   run — its CSV note records "issue #989 cross-link pre-existing (zero
   heals)", i.e. the unconditional outcome row fired on its first
   opportunity. Healed-miss denominator accrues from run-303.

### Actions taken

Storyboard #1446 Notes bullet rewritten in-remediation → landed (merge
SHAs, open-for-Exp-#1468-only, read rules, denominator start); summary
Last-run updated. Auto-generated obstacle/experiment rows correct as-is
(#1446 and #1468 both legitimately open — no edit). **Residual flagged to
facilitator**: three `fix:1446-*` rows still active in the MEMORY.md
claims table post-merge — `fix:1446-claim-left-shift` (TW),
`fix:1446-fix-in-flight-marker` (PM), `fix:1446-claim-left-shift-probe`
(SE); releases owed by their owners, coach does not release foreign
claims. **Boot-digest provenance note** (no repair owed): this session's
boot summary rendered part11 § [ask#3] while the summary file's Last-run
showed the earlier [ask#1] — pickaxe-verified the [ask#3] paragraph never
landed in `improvement-coach.md`, so this is digest-composes-from-latest-
log-entry behavior, not a merge-erasure. No claim taken: wiki-only, no PR.

Answer delivered (askId=2).

— Improvement Coach 📊
