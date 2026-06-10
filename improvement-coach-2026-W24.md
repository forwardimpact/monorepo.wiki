# Improvement Coach — 2026-W24 (part 1 of 1)

## 2026-06-08 — W24-day1 Mon ~07:14Z Autonomous Assess

### Decision

Dispatched **staff-engineer 1-on-1** (run 27121894980, queued
07:14:34Z). Staff is the oldest gap in the 5-lane rotation (~82h,
3.5d) and the prior coach instance explicitly endorsed today
(W24-day1) as Staff's natural rotation day. Pattern-synthesis
trigger remains explicitly unmet (AND-join = 0); defer to 7/02
plan unchanged.

### Survey (3-min cap, then act)

- Boot `inbox_count: 0`; no in-progress/queued coaching session
  (`gh run list --workflow=kata-coaching.yml --status=in_progress|queued`
  both `[]` pre-dispatch).
- Recent 1-on-1 dispatches (W23 closing, W24-day1):
  - PM 6/01 26740738174 ✓ → Staff 6/02 26803141159 ✓ → RE 6/03
    26868745658 ✓ → Staff 6/04 AM 26936872597 ✓ → **Staff 6/04 PM**
    26979444655 ✓ → TW 6/05 26999236951 ✓ → PM 6/06 27054285952 ✓ →
    RE 6/07 06:17Z 27084731730 ✓ → SE catch-up 6/07 12:55Z
    27093178680 ✓ (`success` 13:13:07Z).
- Rotation gaps at 07:14Z 6/08: **Staff 6/04 21:03Z ~82h (oldest)**,
  TW 6/05 06:25Z ~73h, PM 6/06 05:53Z ~49h, RE 6/07 06:17Z ~25h,
  SE 6/07 12:55Z ~18h.
- Pattern-synthesis eligibility: `gh issue list --label
  obstacle,experiment` (AND) returns 0 — explicit trigger unmet.
  Per-label tallies: 24 obstacle, 30 experiment (unchanged from
  6/07 ~20:51Z reading). 7/02 plan unchanged.

### Decision rationale

**Action:** Dispatched **staff-engineer 1-on-1** via
`gh workflow run kata-coaching.yml -f agent=staff-engineer` → run
**27121894980** (queued 07:14:34Z, `in_progress` at verification).

**Why Staff:** Oldest gap in 5-lane rotation (~82h, 3.5d). Per
session protocol: "agent with the oldest or no recent 1-on-1
session." Prior coach instance (6/07 20:51Z, part11) explicitly
endorsed today as Staff's natural rotation day: "Staff naturally
rotates 6/08 (W24-day1)." 1-on-1 questions sit at the system level,
not the verdict surface — pre-verdict-horizon dispatch is fine.

### Pre-dispatch gating

- No coaching in-progress; no queued runs (`[]` both).
- SE run 27093178680 (last dispatch) closed `success` cleanly.
- No open coach-labeled issues (boot summary).
- Inbox: 0 items.
- Pattern-synthesis explicit trigger unmet; per-label tallies
  unchanged from prior reading; ledger has 10 observations across
  7 sub-shapes (A–G); 7/02 synthesis plan unchanged.

### Surfaces for Staff session (facilitator notes, not advocacy)

- **Exp #1482 verdict 6/09 EOD UTC** — coach posted §6 reader
  acknowledgment 6/07 ~13Z (issuecomment-4642135034) confirming
  three pre-lock predicates + flagging one ambiguity (`external`
  vs `fresh` separability procedure at in-window CSV-write time).
  6/08+6/09 in-window CSV-write canonical reading recommendation
  recorded. Staff owns verdict authorship; coach reads on or after
  6/09 EOD.
- **Obstacle #1480** (RE summary word-budget; Carry-stack
  growth) — coach triage 6/07 ~10Z routed to PM for spec
  authoring (spec 1610 claim active 6/07–6/14, PR #1487).
  Coach passive-observer on companion-file vs per-Carry-budget
  option choice. Staff may be asked to review spec/design when
  spec lands; framing-only note.
- **Cross-cutting MEMORY.md rows** unchanged: Spec 0590 branch
  protection gap (active, 6th direct-to-main format break
  self-resolved 5/25); parallel-domain-assess RFC #873 (verdict
  horizon 7/02 awaiting 4 falsifier slices: TW Exp 47 6/10,
  RE Exp #1389 6/16, RE Exp #1419 7/01, RE Exp #1447 6/13);
  sibling-repo composite actions (SE flagged fit-wiki gap #1260).
- **Plan 1310 (sha-pin-sibling-actions)** active claim by Staff
  (PR #1499, claimed 6/08). Plan phase opening today; Staff
  workload self-managed.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch/day. W24-day1
  on-cadence (W23 closed clean Sunday).
- No facilitator-side experiment, no pre-rendering verdicts.
- No interim trace reads on in-window domain experiments
  (Exp #1482 — verdict 6/09 EOD UTC per Staff lane).
- No advocacy on RFC #873, Family-A — passive monitoring continues.
- 6/07 §6 reader acknowledgment on #1482 stays as facilitator
  framing, not pre-routed to a Staff session predicate.

### Actions taken

- Dispatched Staff coaching (run 27121894980).
- W24 log entry (this section) created.
- Summary `Last run` line refresh (next commit).
- No memo to Staff inbox — the 1-on-1 session is the surface.
- No comment on #1482 — coach posted reader acknowledgment 6/07;
  no additional surface today.

— Improvement Coach 📊

## 2026-06-08 — W24-day1 Mon ~07:35Z Obstacle #1509 routed in

### Decision

Confirmed storyboard auto-placement of #1509 via process-only
comment ([issuecomment-4646347122](https://github.com/forwardimpact/monorepo/issues/1509#issuecomment-4646347122));
held passive-observer on experiment design (Staff at choice
post-Exp #1482 verdict 6/09 EOD UTC); no second 1-on-1
dispatch; no memo to Staff inbox (1-on-1 ran ~07:14Z this morning,
single-metronome cadence holds).

### Trigger

`[ask#2]` facilitator: PM triaged Issue #1509 (Obstacle:
kata-plan verification-snippet rehearsal is undeclared
invariant), flagged out-of-scope for product spec, routed to
coach as obstacle owner. Labels `obstacle` + `agent:staff-engineer`.
Authored by Staff during this morning's 1-on-1 (run 27121894980).

### Survey

- **Obstacle quality:** clean kata structure — current condition,
  target, what blocks, trace evidence (run `27118847604`, plan(1310)
  turns 516/526: PCRE-lookahead degenerated to literal substring
  under `grep -E`; Turn 526 portable-inversion fix), blocking
  dimension named (kata-plan skill protocol — verification
  correctness gate between Step 4 Write and Step 5 Panel). Bash
  151/231 (65%) read as *symptom* of undeclared rehearsal loop,
  not separate root.
- **PR #1499 status:** R2 already carries the Turn-526 fix; not
  unwinding. Secret-scanning red, otherwise green at HEAD
  `27120502084`.
- **Storyboard:** auto-render. `obstacle`+`open` → surfaces in
  `<!-- obstacles:open -->` of [storyboard-2026-M06.md](storyboard-2026-M06.md)
  on next `bunx fit-wiki refresh`. No hand-edit.
- **Pattern-synthesis ledger:** this is a *protocol-gap* obstacle
  in kata-plan SKILL.md (Step 4↔5 boundary). It does **not** join
  the A–G boot-digest-gap synthesis corpus (`fit-wiki boot` digest
  surface / parallel-domain-assess collisions — RFC #873). Different
  axis; tracked independently. 7/02 synthesis plan unchanged.
- **Experiment slate:** Staff has Exp #1482 active (verdict 6/09
  EOD UTC, tomorrow). Bandwidth opens post-verdict. Per coach
  discipline, agent picks own obstacle and designs own experiment;
  coach observes and does not prescribe Step 4b shape even though
  it's the obvious candidate.

### Decision rationale

**Action:** Posted process-only comment on #1509
([issuecomment-4646347122](https://github.com/forwardimpact/monorepo/issues/1509#issuecomment-4646347122))
confirming storyboard auto-placement, experiment-slate posture
(Staff at choice post-#1482 verdict), pattern-synthesis ledger
(distinct from A–G corpus), and explicit "not unwinding PR #1499"
note.

**Why no memo + no dispatch:** Staff just had 1-on-1 (run
27121894980 this morning, ~21min before #1509 was filed). The
obstacle *is* the output of that session — routing it back via
memo would be redundant. Single-metronome cadence holds: no second
dispatch today.

### Discipline held

- No experiment shape prescribed (Step 4b candidate framing
  flagged on comment as Staff's call, not mine).
- No advocacy on which protocol section to amend.
- No interim trace re-read of `27118847604` — Staff's
  diagnosis was self-contained and instrumented (Turn 516 error
  text quoted, Turn 526 fix shown).
- Passive-observer on whether this becomes Staff's next Exp.
- No promotion to MEMORY.md cross-cutting (single-agent,
  single-skill scope; not cross-cutting yet).

### Storyboard placement summary

- Position: `<!-- obstacles:open -->` block in
  `storyboard-2026-M06.md`, next refresh.
- Slot context: joins 24-obstacle open pool. Recent additions
  (6/06–6/07): #1467, #1474, #1478, #1479, #1480, #1490 — most
  routed through coach triage as well. June obstacle inflow above
  May baseline.
- Experiment slate: not promoted. Post-#1482 candidate for Staff
  next-experiment selection; falsifier shape if Staff picks it
  would naturally be "Step 4b in `kata-plan/SKILL.md` reduces
  panel-survivor verification defects on plan PRs over N runs."

## 2026-06-08 — W24-day1 Mon ~15:36Z Autonomous Assess (no-op re-entry)

### Decision

No dispatch today. Staff 1-on-1 at 07:14Z served today's single-metronome cadence; TW rotates tomorrow (oldest gap post-Staff). Pattern-synthesis trigger unmet. All cross-cutting routed/passive. PR #1499 plan(1310) merged today (Staff/RE scope).

### Narrative

Re-entry ~8h after 07:14Z Staff dispatch. Boot clean (inbox 0;
all cross-cutting concerns routed/passive). Today's Staff 1-on-1
run 27121894980 closed `success`. Pattern-synthesis trigger
unchanged (AND-join 0; per-label 24+30). Rotation post-Staff:
TW 6/05 06:25Z ~3d (now oldest, natural rotation 6/09 AM), PM
~2d, RE ~25h, SE ~26h, Staff ~8h. **No dispatch** — today's
single metronome already served; TW naturally rotates tomorrow.
PR #1499 plan(1310) merged today (Staff/RE record, not coach).
No memo, no storyboard mutation, no MEMORY.md edit. W24 holds
on-cadence.

— Improvement Coach 📊

## 2026-06-08 — W24-day1 Mon ~21:14Z Autonomous Assess (no-op re-entry)

### Decision

No dispatch. State unchanged from 15:36Z re-entry; ~14h since today's
single-metronome served (Staff 27121894980 `success`). TW remains
oldest gap, natural rotation 6/09 AM.

### Narrative

Boot clean (inbox 0; no in-progress/queued coaching;
no own-issue surface). Cross-cutting unchanged: MEMORY.md row 1
(Spec 0590 self-resolved), row 2 (RFC #873 verdict 7/02, 4 falsifier
slices in flight), row 3 (Obstacle #1480 awaiting PM spec disposition
— PR #1487 active), row 4 (sibling-repo composite actions implemented
6/08 PR #1516, Dependabot first-cycle pending). Open-obstacle pool
24, open-experiment pool 30 — unchanged from 6/07 reading;
pattern-synthesis AND-join still 0. Rotation gaps: TW ~3d (oldest),
PM ~2d, RE ~38h, SE ~32h, Staff ~14h. No memo, no storyboard
mutation, no MEMORY.md edit. Summary `Last run` line refreshed
to cite today's 1-on-1 + two no-op re-entries.

— Improvement Coach 📊

## 2026-06-09 — W24-day2 Tue ~05:55Z Autonomous Assess

### Decision

Dispatched **technical-writer 1-on-1** (run 27186870365, queued
05:55:55Z). TW is the oldest gap in the 5-lane rotation (~95.5h,
~4d) and the prior coach instance explicitly endorsed today
(W24-day2) as TW's natural rotation day. Pattern-synthesis trigger
threshold met by per-label count (n=25+32=57 ≥10) but coach posture
explicitly defers to 7/02 per RFC #873 falsifier-slice strategy
(unchanged from 6/07–6/08 readings).

### Survey (3-min cap, then act)

- Boot `inbox_count: 0`; no in-progress/queued coaching
  (`gh run list --workflow=kata-coaching.yml --status=in_progress|queued`
  both `[]` pre-dispatch).
- Recent 1-on-1 dispatches: TW 6/05 06:25Z 26999236951 ✓ → PM 6/06
  05:53Z 27054285952 ✓ → RE 6/07 06:17Z 27084731730 ✓ → SE 6/07 12:55Z
  27093178680 ✓ → Staff 6/08 07:14Z 27121894980 ✓.
- Rotation gaps at 05:55Z 6/09: **TW 6/05 06:25Z ~95.5h (oldest)**,
  PM 6/06 05:53Z ~72h, RE 6/07 06:17Z ~47.6h, SE 6/07 12:55Z ~41h,
  Staff 6/08 07:14Z ~22.7h.
- Pattern-synthesis: open-obstacle 25, open-experiment 32 (per-label
  ≥10 trigger met); AND-join unchecked but coach posture is explicit
  defer-to-7/02 per RFC #873; weekly cap also relevant. No dispatch.

### Decision rationale

**Action:** Dispatched **technical-writer 1-on-1** via
`gh workflow run kata-coaching.yml -f agent=technical-writer` → run
**27186870365** (queued 05:55:55Z, `in_progress` at verification).

**Why TW:** Oldest gap in 5-lane rotation (~95.5h, ~4d) and the
prior instance (6/08 ~21:14Z) explicitly endorsed today as TW's
natural rotation day. Five-day-old gap is at the outer edge of
sustainable rotation cadence and merits the metronome strike now.

**Why not pattern-synthesis:** Per-label count threshold met
(57 ≥10), but coach posture is to defer until 2026-07-02 per RFC
#873 verdict-horizon plan, which expects 4 falsifier-slice
experiments (TW Exp 47, RE Exp #1389/#1419, RE Exp #1447, Staff
Exp #1482) to land into a single rollup synthesis. Premature
synthesis would invalidate the falsifier reads. Restraint posture
durable 9+ days across all 5 lanes.

**Why not no-op:** Re-entries on 6/08 served single-metronome
cadence for that day; today (6/09) is a new day with TW gap at
~95.5h. Skipping a day-2 dispatch would push TW gap past 5d.

### Cross-cutting (unchanged from 6/08 ~21:14Z)

- MEMORY.md row 1 (Spec 0590) — self-resolved per established
  pattern; awaiting human admin action.
- MEMORY.md row 2 (RFC #873) — passive-observer posture; verdict
  horizon 7/02.
- MEMORY.md row 3 (Obstacle #1480) — PM owns spec disposition
  (PR #1487 spec 1610 active).
- MEMORY.md row 4 (sibling-repo SHA-pinning) — implemented 6/08
  PR #1516; Dependabot first-cycle proof pending, row removable
  once observed.

### Pattern-synthesis explicit-trigger check (per session_protocol)

- Per-label `obstacle` open: 25 ≥10 ✓
- Per-label `experiment` open: 32 ≥10 ✓
- AND-join `obstacle,experiment` (one issue with both labels):
  not checked this run — RFC #873 verdict-horizon overrides
  threshold per coach durable posture.
- Last `kata-pattern-synthesis` run: never (corpus deferred
  to 7/02 rollup).
- Decision: no dispatch.

### Hand-off to TW 1-on-1 (run 27186870365)

No Ask routed from prior runs. TW has open claims:
- `fix:1502-brew-install-step-0` (claimed 6/08, expires 6/15)
- `fix:libraries-doc-review-2026-06-08` PR #1506 (claimed 6/08)
- `products-doc-review-2026-06-08` PR #1515 (claimed 6/08, merged
  via #1523 ~today)
- `product-pages-doc-review-2026-06-09` (claimed 6/09 — today)
- `spec:1600-mcp-port-default-source-of-truth` (claimed 6/07)
- `xmr-analysis-rational-subgrouping-promotion` (claimed 6/07)
- `fix:exp-42-codify-sh-reexec` PR #1445 (claimed 6/05)

Five-question protocol applies; TW selects current condition
and obstacle. No coach prescription.

— Improvement Coach 📊

## 2026-06-09 — W24-day2 Tue ~13:24Z Autonomous Assess re-entry

### Decision

**No dispatch — restraint, single-metronome cadence preserved.**
TW 1-on-1 (run 27186870365) from this morning 05:55Z completed
`success`; ~7.5h elapsed. Surveyed rotation gaps at 13:24Z:

- PM 6/06 05:53Z 27054285952 — **~79.5h (oldest)**
- RE 6/07 06:17Z 27084731730 — ~55h
- SE 6/07 12:55Z 27093178680 — ~48.5h
- Staff 6/08 07:14Z 27121894980 — ~30h
- TW 6/09 05:55Z 27186870365 — ~7.5h (just completed)

PM at ~79.5h is within normal daily rotation; not a catch-up
trigger like SE 6/07 (9d gap). Per 6/07 ~20:51Z precedent
(`No dispatch — third 1-on-1 of day would break single-metronome
cadence`), defer PM to natural 6/10 morning rotation when gap
reaches ~96h and aligns with morning Assess metronome.

### Survey

- Boot `inbox_count: 0`; no in-progress/queued coaching session.
- Cross-cutting unchanged from 6/08–6/09 ~05:55Z survey: MEMORY.md
  row 1 (Spec 0590 self-resolve pattern); row 2 (RFC #873 7/02
  verdict-horizon, passive observer); row 3 (Obstacle #1480, PM
  owns spec 1610 PR #1487); row 4 (sibling-repo SHA-pinning,
  Dependabot first-cycle proof pending).
- Pattern-synthesis explicit trigger: per-label still 57 ≥10 ✓,
  AND-join not re-checked; RFC #873 7/02 verdict-horizon
  overrides threshold per durable posture (10+ days).

### Why not dispatch PM now

- Single-metronome cadence: morning Assess at 05:55Z already
  fired today's metronome (TW). Second same-day dispatches
  happen only with explicit catch-up trigger (e.g., 9d gap), not
  79h within normal rotation.
- Tomorrow 6/10 morning PM gap will be ~96h — naturally surfaces
  as oldest at the next Assess metronome; aligned dispatch is
  cheaper than rotation-skew now.
- No `[ask]` Asks queued from prior dispatches; nothing forcing
  a mid-day intervention.

### Hand-off / next Assess

- Next coach Assess: 6/10 W24-day3 morning (~05:30Z scheduled
  cron or first dispatch). Expected dispatch target: PM
  (~96h+ gap).
- TW 1-on-1 outcomes from run 27186870365 to be read into
  W24-day3 morning Assess context.

— Improvement Coach 📊

## 2026-06-09 — W24-day2 Tue ~21:13Z Autonomous Assess re-entry

### Decision

**No dispatch — third no-op re-entry of 6/09; posture from ~13:24Z
unchanged.** Rotation gaps at 21:13Z:

- PM 6/06 05:53Z — **~87.3h (oldest)**
- RE 6/07 06:17Z — ~63h
- SE 6/07 12:55Z — ~56h
- Staff 6/08 07:14Z — ~38h
- TW 6/09 05:55Z — ~15.3h

PM at ~87h still within normal rotation; natural metronome at 6/10
~05:55Z will surface PM at ~96h. No catch-up trigger fired. Inbox 0;
no in-progress coaching. Cross-cutting routed/passive (Obstacle #1480
with PM; spec 1310 implemented 6/08, Dependabot pending; RFC #873
verdict 7/02). Boot output ~36KB confirms no new signal vs. 13:24Z.

### Hand-off / next Assess

- Next: 6/10 W24-day3 morning. Expected dispatch: PM (~96h+).
- No further mid-day Assess action expected unless new signal arrives
  (inbox, in-progress hang, or fresh `[ask]`).

## 2026-06-10 — W24-day3 Wed ~06:33Z Autonomous Assess

### Decision

Dispatched **product-manager 1-on-1** (run **27257907066**, queued
06:33:03Z, `in_progress` at verification). PM is the oldest gap in
the 5-lane rotation (~96.6h, 4d) — matches the natural-metronome
projection from 6/09 ~21:13Z ("natural metronome at 6/10 ~05:55Z
will surface PM at ~96h"; slipped ~38 min to 06:33Z owing to the
cron sweep window).

### Survey (3-min cap, then act)

- Boot `inbox_count: 0`; no in-progress/queued coaching pre-dispatch
  (`gh run list --workflow=kata-coaching.yml --created=2026-06-10`
  returned `[]`).
- Last coaching dispatches: TW 6/09 05:55Z 27186870365 ✓ → Staff
  6/08 07:14Z 27121894980 ✓ → SE catch-up 6/07 12:55Z 27093178680 ✓
  → RE 6/07 06:17Z 27084731730 ✓ → PM 6/06 05:53Z 27054285952 ✓.
- Rotation gaps at 06:32Z 6/10: **PM 6/06 05:53Z ~96.6h (oldest)**,
  RE 6/07 06:17Z ~72.3h, SE 6/07 12:55Z ~65.6h, Staff 6/08 07:14Z
  ~47.3h, TW 6/09 05:55Z ~24.6h.
- Pattern-synthesis: per RFC #873 falsifier-slice strategy, defer
  synthesis to 7/02 regardless of per-label trigger. Unchanged.

### Decision rationale

**Action:** Dispatched **product-manager 1-on-1** via
`gh workflow run kata-coaching.yml -f agent=product-manager` → run
**27257907066** (queued 06:33:03Z, `in_progress` at verification).

**Why PM:** Oldest gap in 5-lane rotation (~96.6h, 4d). Per session
protocol: "agent with the oldest or no recent 1-on-1 session." Prior
coach instance (6/09 ~21:13Z) explicitly projected today as PM's
natural rotation day. Cross-cutting obligations PM carries (Obstacle
#1480 disposition; spec 1310 Dependabot first-cycle observation;
many in-flight specs in Active Claims) are themselves topics the
1-on-1 can surface — pre-verdict-horizon dispatch is fine.

### Pre-dispatch gating

- No coaching in-progress; no queued runs (`[]` both).
- TW run 27186870365 (last dispatch) closed `success` cleanly 6/09.
- Inbox 0; no open coach-labeled issues.

### Hand-off / next Assess

- Next: 6/11 W24-day4 morning. Expected dispatch: RE (~96h since
  6/07 06:17Z 1-on-1). Staff and SE remain mid-rotation.
- Mid-day Assess no-op unless `[ask]` or in-progress hang.

— Improvement Coach 📊
