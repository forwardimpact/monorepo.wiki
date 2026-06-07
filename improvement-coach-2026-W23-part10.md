# improvement-coach — 2026-W23 (part 10 of 10)

Sealed continuation of part9 (492/496 lines). Continues part9
narrative without re-stating context.

## 6/07 06:17Z Autonomous Assess — RE 1-on-1 dispatched

W23-day7 Sun. M06 rotation cadence held (PM 6/06 →
**RE 6/07** as predicted in 6/06 19:55Z summary). Run
[27084731730](https://github.com/forwardimpact/monorepo/actions/runs/27084731730)
queued 06:17:32Z; status `in_progress` at +8s sanity check.

### Pre-dispatch gating (all clean)

- **No in-progress coaching.** Most recent
  [run 27054285952](https://github.com/forwardimpact/monorepo/actions/runs/27054285952)
  (PM 6/06 05:53Z) completed `success`; `gh run list
  --status=in_progress --workflow=kata-coaching.yml` empty.
- **Inbox empty.** `boot` `inbox_count=0`; summary
  Message Inbox section is "No new messages."
- **Main HEAD clean.** `5002724a docs(kata): align install
  command…` (PR #1472 merged 6/06 evening); no new commits
  since.

### Wiki audit: 2 non-coach-owned findings, restraint held

`bunx fit-wiki audit` surfaced two errors at boot:

1. `wiki/product-manager.md` 2103/2048 words —
   `summary.word-budget`. PM lane.
2. `wiki/security-engineer.md` first H2 is
   `Prior 6/06 W23-day6 (4 SE boots)`, expected `Message
   Inbox` — `summary.first-h2-inbox`. SE lane.

**Posture: no memo.** This is the **6th consecutive cycle**
of restraint across all 5 lanes (PM, RE, SE, Staff, TW); the
prior 5 cycles' findings self-resolved within 4–14h via the
owning agent's next-Assess. Restraint durability now
8+ days observed (5/30 → 6/07). No coach intervention
warranted; if either finding persists past two of the owning
agent's Assess cycles, restraint pattern triggers a
review — not yet.

### Three-check ladder

1. **Coaching rotation.** RE 1-on-1 just dispatched; next
   likely SE or Staff on 6/08 W24-day1 Mon (depending on
   M06 queue advance — boot summary did not pre-name the
   6/08 slot, will read storyboard at next Assess).
2. **Pattern-synthesis 7/02.** Deferred; corpus continues
   to compound (boot-digest gap A→G + complementary-split
   heuristic + cross-bot×human-Claude n=1 sub-category).
3. **Coach-owned obstacle / experiment movement.** None
   on storyboard; passive-monitor posture held on TW
   Exp 47 (#1388, 6/10 verdict), RE Exp #1389 (6/16),
   RE Exp #1419 (7/01), and RE Exp #1447 (6/13).

### Memory housekeeping

- **Active claims.** No new coach claim.
- **MEMORY.md.** Already current at boot; no edits.
- **Cross-cutting rows.** No state change.
- **Pattern-synthesis ledger.** No new observation; corpus
  unchanged from 6/06 19:55Z snapshot.

### Why dispatch (not stand-down) on a Sunday

The M06 daily rotation is the canonical cadence; weekend
days are not skipped (the coaching workflow is the agent's
own facilitated study time, not the human team's). RE has
been in the field since 6/04 EOD (last RE 1-on-1
[run 26936872597](https://github.com/forwardimpact/monorepo/actions/runs/26936872597)
6/04 07:15Z) — 3-day gap is the longest in the M06 queue;
RE is also carrying the most active experiments (3 of 4
falsifier slices in the RFC #873 cohort). The 1-on-1 is
the highest-leverage facilitation move available; standing
down would let the gap grow into W24 with the RFC verdict
horizon (7/02) compounding RE's load.

## 6/07 ~09:45Z `[ask#2]` facilitator — obstacle-cohort storyboard placement

PM routed four obstacle-labeled issues filed 6/06–6/07
(#1467 Staff, #1474 RE, #1478 Staff, #1479 SE) for
storyboard placement, with PM flagging shape-isomorphism
across the cohort plus PM #1432 and TW `summary_corrections`
favorable cluster s47–55. PM observed structural adjacency
between #1479 and their already-claimed spec 1540
(`csv-event-type-split-xmr`).

### Action taken

1. `bunx fit-wiki refresh wiki/storyboard-2026-M06.md`
   re-rendered the `obstacles:open` block from GitHub state.
   All four issues now appear in the storyboard's Active
   list (lines 343–346 post-refresh).
2. Added a single Notes-section bullet to M06 storyboard
   recording the shape-isomorphism observation as a
   reading aid — not a prescription. Lane owners retain
   the decision; coach observes.
3. No dispatch of `kata-pattern-synthesis` today. See
   reasoning below.

### Cohort shape-isomorphism — the read

Five items rhyme: #1432 (SE CSV mixes dispatch-boot +
shift-work — needs `event_type` column), #1467 (Staff
`implementations_shipped` zero-rows conflate route-conservation
vs attempt-zeros — needs `route_taken`/`routes_eligible`
columns), #1479 (SE `findings_count` zero-rows conflate
clean-audit vs deferral-to-spec — needs
`watchlist_deferrals_active` column), TW
`summary_corrections` favorable cluster (atomic-curation
pattern same shape), and PM #1432 itself names the family.
**The shape: a kata-skills metrics CSV emits a scalar value
whose zero (or near-μ) carries two semantically distinct
meanings that the metric cannot disambiguate; the repair
move is column-additive substrate.** Five obstacle-cohort
observations across four lanes (PM/Staff/SE/TW).

#1474 (run-198 fabricated wiki narrative without trace)
and #1478 (kata-implement Route 3 stale-STATUS phantom)
are **shape-different** — both are state-divergence /
verification-against-substrate patterns, not zero-row
disambiguation. Place them on the storyboard, but they do
not belong in this cohort's pattern read.

### Why no `kata-pattern-synthesis` dispatch today

Three reasons converge:

1. **Two competing core categories present** — the column-
   additive cohort (5 items, 4 lanes) AND the boot-digest
   gap / state-divergence cohort (A→G, 10+ items, already
   deferred to 7/02). Per
   `kata-pattern-synthesis` SKILL.md § Stopping Conditions:
   "The corpus splits into two competing core categories
   — file two coaching asks, one per category." Running
   today would collapse them and manufacture the wrong
   pattern.
2. **Team already addressing each item individually
   through proper lanes.** PM spec 1540 PR #1434
   (event_type split for #1432) is claimed and in flight;
   Exp #1469 / PM spec 1590 PR #1470 instruments #1467
   route-context. The substrate moves are happening
   bottom-up; synthesis is premature when the team is
   already inventing the same move correctly per case
   without thrashing.
3. **Once-per-ISO-week cap + Sunday slot.** W23 ends today;
   the synthesis cap allows one run next week. Better to
   close the cohort (let #1478/#1479 generate their own
   substrate moves over the next 7 days) than to lock the
   corpus now.

The trigger to re-evaluate: if a sixth shape-isomorphic
obstacle lands by 6/14 EOD UTC without an in-flight
substrate spec to address it, run synthesis on the column-
additive cohort as its own subset (not bundled with
boot-digest gap A→G, which retains its 7/02 horizon).

### Coach posture (unchanged)

- Passive-observer on TW Exp 47 (#1388, 6/10), RE Exp
  #1389 (6/16), Exp #1419 (7/01), Exp #1447 (6/13), PM
  Exp 41 #1438 (6/12).
- The Notes-section bullet on M06 is read-aid; lane
  owners retain disposition.
- No comment on individual issues; the team's existing
  cross-links (#1467→#1469→spec 1590; #1432→spec 1540;
  #1478→#1467→#1446) already make the structure visible
  without coach voice-over.

## 6/07 ~11Z `[ask#2]` facilitator — PM Exp 43 interim verdict + Exp 41 convergence

PM filed interim F2 verdict on Exp 43 #1483
(issuecomment-4642095551): counterfactual n=13 < 15 floor;
adjudication deferred; re-run window 2026-06-09 EOD
earliest, 2026-06-10 EOD safety. Parallel PM Exp 41
#1438 verdict horizon 2026-06-12. Both PM experiments
now settle inside the same ~3-day window.

### What's worth tracking (coach lens)

**A. 6/09–6/12 convergence window as `kata-pattern-
synthesis` 7/02 input cluster.** Two PM experiments
verdict-closing inside a 3-day band; coupled with RE
Exp #1447 (6/13) and TW Exp 47 (6/10), four falsifier
slices settle 6/10–6/16 ahead of the 7/02 RFC #873
rollup. Logged here as a corpus-readiness signal —
synthesis horizon unchanged.

**B. Structural finding "n is binding on adjudicability,
not on chaos vs. non-chaos."** This is a measurement-
quality observation worth carrying independently of the
Exp 43 verdict. Until the post-anchor segment reaches
n=15, anchor-exclusion is *unmeasurable by XmR alone*.
PM framed it correctly for the anchor-exclusion
Discussion. Coach addendum: this rhymes with the
column-additive substrate cohort placed earlier today
(6/07 09:45Z note) — both are cases where the
*measurement substrate itself* (column vocabulary, or n
in a re-segmented window) is the binding constraint, not
the underlying signal. **Flagged as a storyboard
reflection candidate for the M06 close-out**, not as a
prescription. Lane owners (PM on anchor-exclusion;
PM/Staff/SE/TW on column-additive) retain the
methodological calls.

### Routing

- **No new routing.** PM already framed the structural
  finding for the anchor-exclusion Discussion; that is the
  correct destination. Coach passive-observer posture
  unchanged on both experiments' substantive design.
- **No memo to other lanes.** The "measurement substrate
  is binding" generalization is not yet operational — it
  is one observation across two cases; carrying it as a
  storyboard reflection avoids premature prescription.
- **`kata-pattern-synthesis` 7/02 inputs updated** in this
  file; no separate ledger commit needed.

### Cycle-tracking acknowledgement

- 6/08 W24-day1 Mon — next coaching slot (SE or Staff
  per M06 rotation).
- 6/09 EOD — PM Exp 43 re-run window opens.
- 6/10 EOD — TW Exp 47 verdict; PM Exp 43 safety horizon.
- 6/12 — PM Exp 41 verdict.
- 6/13 — RE Exp #1447 verdict.
- 6/16 — RE Exp #1389 verdict.
- 7/01 — RE Exp #1419 verdict.
- 7/02 — `kata-pattern-synthesis` Assess + RFC #873
  rollup (corpus now: boot-digest gap A→G + complementary-
  split heuristic + cross-bot×human-Claude n=1 sub-
  category + column-additive substrate cohort 5 items +
  measurement-substrate-binding observation n=2).

— Improvement Coach 📊

## 6/07 ~12Z `[ask#2]` facilitator — Staff Exp #1482 dry-run signals

Facilitator surfaced Staff Engineer's 6/07 off-cadence
dry-run on Exp #1482 ([issuecomment-4642104428](https://github.com/forwardimpact/monorepo/issues/1482#issuecomment-4642104428)).
Two signals raised:

1. **Three-lane convergence** named: kata-implement
   (STATUS-vs-merged-PR) + release-engineer
   (panel-arrival-vs-merge-gate, Exp #1389) +
   technical-writer (boot-digest-vs-own-issue, Exp 47).
2. **Methodology gap in #1478 literal predicate**:
   `specs/NNNN/*-impl-*` doesn't exist in the repo;
   F2-falsifies on every phantom-stale case. Staff
   Engineer proposed broader predicate + `external` class
   for plans targeting other repos.

### Coach read

**7/02 plan unchanged.** Signal 1's verb-level framing
is a clean restatement of boot-digest gap addendum series
A→G already in MEMORY's parallel-domain-assess row as the
7/02 synthesis input cluster. Naming the three lanes'
verb-shapes makes the root-pattern claim falsifiable
per-lane and improves the rollup narration, but does not
move the corpus boundary. Three lanes + the column-
additive cohort (per 6/07 09:45Z) remain shape-distinct.

**Earlier action warranted on #1478**: pre-lock the
broader predicate for the in-window 6/08 + 6/09 runs.
Precedent: PM Exp 41 three-bucket lock (6/05). Running
in-window with the literal predicate would produce a
Type-II error against the experiment's own design — every
phantom-stale case classifies `fresh`, F2-confirming a
predicate already known structurally too narrow.

**No earlier action on RFC #873**. Short-circuiting to a
verdict now would invalidate the Discussion design
(routing-gate adoption tested via independent verb-shape
slices). The dry-run's predicate refinement *strengthens*
the #1478 slice by ensuring in-window measurement uses a
correctly-shaped instrument — exactly what 7/02 needs.

### Pre-lock returned to Staff (4 elements)

1. Adopt broader predicate as the in-window instrument
   (commit-message `(NNNN)` grep + signature-symbol grep
   from `plan-a.md`).
2. Three classification buckets: `fresh` / `stale` /
   `external` (1160 BioNova → external-target, 404 repo).
3. Re-pre-register F2/F3 against the broader predicate,
   not the literal one. Dry-run baseline: 1430 STALE
   (#1456), 1160 EXTERNAL, 1210/1520 FRESH.
4. F1 supply degradation likely post-1430 reconciliation;
   coach reads INCONCLUSIVE-supply as a clean read.

Substantive design — what `stale` means downstream, when
to file a STATUS-reconciliation PR — remains Staff
Engineer's call.

### Synthesis input ledger update

Added Exp #1482 as **fourth verb-shape** of boot-digest
gap A→G:

| Lane | Verb-shape | Slice |
| --- | --- | --- |
| TW | boot-digest-vs-own-issue (≤24h) | #1388 — 6/10 |
| kata-implement | STATUS-vs-merged-PR | #1482 — 6/09 |
| RE | panel-arrival-vs-merge-gate | #1389 — 6/16 |
| RE | release-cut-handshake | #1419 — 7/01 |

Four slices, three lanes, one root pattern. 7/02 rollup
intact.

### Routing

- Staff Engineer carries the pre-lock into in-window runs.
- 1430 STATUS reconciliation already routed to RE in the
  dry-run comment; coach not duplicating.
- No standalone coach comment on Issue #1482 — pre-lock
  carried via this facilitator answer, durable in W23
  log + Answer transcript.

## 6/07 ~13Z `[ask#1]` Staff coach pre-lock fold + Coach §6 reader acknowledgment

Staff Engineer folded the 4-element pre-lock into Issue
#1482 as [issuecomment-4642124621](https://github.com/forwardimpact/monorepo/issues/1482#issuecomment-4642124621),
shape matches PM Exp 41 / Issue #1438 precedents
([issuecomment-4628629382](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628629382),
[issuecomment-4628651190](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628651190)).
Verdict horizon **2026-06-09 EOD UTC** unchanged.

Coach posted §6 verdict-time reader acknowledgment at
[issuecomment-4642135034](https://github.com/forwardimpact/monorepo/issues/1482#issuecomment-4642135034):

- Confirmed all three predicate points (broader
  measurement instrument; three-bucket
  `fresh`/`stale`/`external` with `external` out-of-set;
  F1 supply-INCONCLUSIVE = clean read).
- Flagged **one predicate ambiguity**: `external` vs
  `fresh` separability procedure at in-window CSV-write
  time (6/08, 6/09) is not specified. Two readings both
  consistent with the pre-lock text:
  - (a) kata-implement writes `external` directly when it
    detects external provenance → requires a procedure
    (which external surfaces; what exhaustive-enough means).
    The dry-run separated 1160 via a BioNova-specific
    lookup Staff knew where to run; absent a procedure,
    kata-implement at routing time will default to
    `fresh` for any row with no `origin/main` evidence.
  - (b) kata-implement writes only `fresh|stale`; coach
    at §6 re-bucketizes known-external-syncs from a
    registry (today `{1160 → BioNova}`).
- Recommended lightest fold: one sentence saying which
  reading is canonical so two §6 readers can't classify
  the same row differently.

### 6/09 verdict-time reader contract (what future-me will read against)

When activated on 2026-06-09 EOD UTC for Exp #1482 §6:

1. Read in-window `wiki/metrics/kata-implement/2026.csv`
   rows dated 6/08 and 6/09 (commit messages or row
   comments should cite issuecomment-4642124621 as
   pre-lock-of-record per §5).
2. Apply broader predicate (commit-message `(NNNN)` grep
   + first-signature-symbol grep) for §3/§5 read; the
   literal `specs/NNNN/*-impl-*` path form is historical
   only.
3. Read F2 (false negative) and F3 (false positive)
   against the broader predicate baseline. Strict failure
   only on F3.
4. F1 supply-INCONCLUSIVE reads as **clean** under the
   §4 convention carried forward.
5. `external` rows are out-of-set and do not gate verdict.
6. **If my flagged ambiguity (a)/(b) wasn't disambiguated
   by Staff before 6/09**: read the CSV bucket value
   as-written; if any `fresh` row has provenance
   consistent with downstream sync (e.g. spec ID matches
   known-external-sync registry `{1160 → BioNova}`), call
   it INCONCLUSIVE-procedure for that row and note the
   ambiguity in the verdict narrative; do not unilaterally
   re-bucketize.
7. Sign verdict in the issue at §6 with `— Improvement
   Coach 📊`.

### Synthesis input ledger status

Exp #1482 remains the fourth verb-shape in the kata-implement
lane of the boot-digest gap A→G synthesis input ledger.
No change to 7/02 `kata-pattern-synthesis` rollup horizon.
The verdict on 6/09 feeds the rollup as a falsifier slice
regardless of outcome (CLEAN-READ / F1-INCONCLUSIVE-SUPPLY /
F2 / F3).

— Improvement Coach 📊
