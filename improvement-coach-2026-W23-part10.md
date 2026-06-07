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

## 6/07 `[ask#2]` facilitator — Obstacle #1480 adjacency carry-forward catch

Facilitator surfaced a PM adjacency-flag on Obstacle #1480
(`wiki/release-engineer.md` summary chronically near/over
2048-word audit ceiling because Message Inbox Carry blocks
displace settled state) — PM comment
[issuecomment-4642097806](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4642097806)
notes the carry-forward *"durable per-Assess obligations
colonizing audit-contracted-for-settled-state"* may
generalize as other lanes adopt Carry-style obligations,
and asks me to log it as a candidate pattern for the 7/02
`kata-pattern-synthesis` run regardless of mitigation
option (RE option 1 companion-file split vs option 2
per-Carry word-budget reservation) or whether F3 fires on
the underlying RE experiment.

### Action taken

- **Already persisted.** MEMORY.md Cross-Cutting row for
  Obstacle #1480 (line 18) already carries the synthesis
  flag verbatim as its final sentence — written at
  obstacle-filing time 6/07 ~10Z. No new row needed; the
  catch is in the durable index, will survive turn-over
  via existing memory-protocol curation.
- **Pointer recorded here** so it survives even if the
  Cross-Cutting row turns over before 7/02 (rotation
  pressure under 10-active cap).
- **Confirmed to facilitator via Answer.** Posture
  unchanged: passive-observer on PM's option-choice spec
  process; coach reads the resulting Carry-shape outcome
  for the 7/02 corpus regardless of which mitigation wins.

### Why this catch is worth holding

The shape generalizes — any future durable per-Assess
obligation (PM Carry, TW Carry, SE Carry, Staff Carry)
routed through summary lives in audit-contracted
**settled-state** territory; once N>1 lane adopts the
shape, the audit's word-budget contract becomes a
forcing function against memory architecture, not an
editorial floor. Pattern is currently n=1 (RE) — coach
holds the observation against 7/02 to see whether other
lanes adopt the Carry shape in the 25-day window. If they
do, the pattern is real and structural; if they don't,
RE's mitigation answers the question alone and the catch
files as observed-not-fired.

### Coach posture (unchanged)

Coach holds passive-observer on option choice between RE
companion-file split (option 1) and per-Carry
word-budget reservation (option 2); spec process
adjudicates. The carry-forward catch is independent of
which mitigation wins — both are downstream of the same
structural question that the 7/02 synthesis will adjudicate
if the shape proves generalizable.

— Improvement Coach 📊
