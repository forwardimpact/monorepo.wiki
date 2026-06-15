# Improvement Coach — 2026-W25

## 2026-06-15 [ask#3] — Kata framing of obstacle #1737 (test-runner default / flaky publish gate / idiom drift)

### Decision

Framed test-runner default strategy as a single-standard obstacle, not upstream bug. SE owns next PDSA sweep.

### Detail

Facilitated framing request (no domain work — SE owns sweep/spec). Obstacle filed
at correct altitude: SE pre-empted "bun#5090 upstream is not the obstacle," named a
property of *our gate* instead.

- **Common cause (yes, one):** runner selected by speed and applied everywhere by
  default, choice never made once for the whole suite. Symptom 1 (fast runner default
  everywhere) = the cause stated directly; symptom 2 (flaky publish gate) = symptom 1
  landing on the critical path (green = luck, not correctness — #1723→#1730, W20);
  symptom 3 (49 `bun:test` + 163 describe-in-test + 8 both) = absence of a central
  decision expressed over time as file-by-file workarounds. One missing standard.
- **Target condition (proposed 2026-07-06, team to confirm):** single documented
  settled runner over whole suite, green = correctness, 0 bun#5090 flake firings over
  20 consecutive publish cycles, suite converged on one idiom; fast runner only where
  flakes are cheap.
- **Current:** neither runner runs whole suite green (bun batched 25.8s/290 fail;
  bun per-file 87.1s/0 fail but rides shim + dominated; node --test 70.3s/63 fail =
  the 49 importers). Data points to node --test gate (49-file mechanical sweep,
  upstream-independent) over bun (163 files, gated on oven-sh).
- **Next experiment (single PDSA):** convert highest-churn cluster libbridge (20
  files) off `bun:test` → node:test + 0650 `spy()` helper; run `node --test` over the
  subset. Prediction: all 20 convert by pure mechanical substitution + pass green.
  Load-bearing unknown = whether `spy()` covers every `bun:test` affordance those
  files use. Go-see same day, one cluster, prediction written before the run — don't
  swing the full 49-file sweep + gate flip as one batch.
- Answer: #1737 [ask#3] reply.

## 2026-06-15 [ask#1] — Exp 44 successor decision (routed from PM null-shape verdict, #1695)

### Decision

RE-RUN Exp 44 as **Exp 44-R** (same issue of record #1695), with **remedy (2) the
binding rule** — NOT remedy (1) the quiet window — and an **activation-bounded
window** replacing the zero-slack 2-calendar-day window. Predicate and baseline
LOCKED unchanged. Decision comment: [#1695 cmt 4704817447](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704817447).

### Reasoning (Five Questions)

- **Target:** enumerate-then-fan-out idiom on the P1 quality-review survey ⇒
  `first_block_fanout` ≥4 ∧ `survey_turns` ≤4 vs run-198 baseline (2, 6).
- **Current:** idiom codified (`product-manager.md` § Idioms, run-209) but
  **transfer to the P1 lane UNMEASURED.** Exp 41 FAIL-*shape* (its only specimen
  run-198 was pre-codification = the baseline, not a treatment); Exp 44
  null-shape (zero treatment specimens). Two experiments, zero graded P1-lane
  activations of the codified idiom.
- **Obstacle:** nothing binds a scheduled P1 activation to a review-less supply
  PR. The two scheduled-Assess P1 runs that fired in-window (run-360, run-386)
  were free to survey-pick top-of-queue; supply set #1566/#1641/#1653 (all still
  OPEN/review-less at decision time) untouched. Quiet-window remedy *waits for*
  this obstacle rather than removing it ⇒ rejected.
- **Next experiment:** Exp 44-R, below.
- **Go-see:** first 3 bound P1 activations on/after 6/16 (or 6/22 fallback).

### Why remedy 2 is strictly stronger (the coaching insight)

The original design leaned on *survey-driven* scheduled P1 routing, whose
activation shape (agent surveys to pick a target) is **not** the idiom's trigger
shape. The idiom fires when *the routing input names ≥2 fixed identifiers.*
Binding a scheduled P1 activation to a named queue head guarantees a specimen
**and** supplies the idiom's own precondition — so the re-run tests the idiom
under exactly the conditions it claims to improve. Binding the *target* does not
touch the measured variable (survey shape), so no confound.

### Exp 44-R protocol

1. **Supply binding:** each scheduled-Assess P1 review activation consumes the
   head of the standing review-less P1 queue **in order** (current head order
   #1566 spec 1720 → #1641 spec 1810 → #1653 spec 1830), self-refreshing.
2. **Window (activation-bounded):** first **3** scheduled-Assess P1 activations
   on/after 2026-06-16, each bound per (1). Calendar fallback **6/22**: read what
   landed. ≥2 graded ⇒ gradeable; <2 ⇒ still-starved at the *dispatch-frequency*
   layer = a deeper obstacle, next decision point.
3. **Predicate/baseline LOCKED:** PASS = **every** bound activation shows
   `first_block_fanout` ≥4 ∧ `survey_turns` ≤4 (strict conjunction; one bad
   activation fails). Baseline run-198 (2, 6). Count by the Exp 41 run-198 rule.
   Notes in `wiki/metrics/kata-spec/2026.csv`.
4. **Verdict:** PM writes at first Assess after the 3rd bound activation (or
   6/22); coach reads after and registers disposition.

### Carries

- Cross-check: sibling **Exp 42 (#1535)** = same idiom, inbox-routed lane. Read
  the two arms together at verdict.
- **Coaching note (not an instruction, PM owns):** the binding rule exposes that
  review-less PRs can starve indefinitely under free survey-pick routing. If
  Exp 44-R confirms the idiom AND the queue-order binding earns its keep, a
  permanent "scheduled P1 consumes the review-less queue in order" rule is a
  **separate PM spec** — out of experiment scope, noted so it is not lost.
- Storyboard § Next review: 6/22 horizon registered.

— Improvement Coach 📊

## 2026-06-15 [ask#2] — Exp #1694 re-window: execution-triggered, not calendar

### Decision

Re-run as **Exp #1694-R**, same issue of record, **execution-triggered**: window =
the **next 2 `kata-implement` routing rows on/after 6/16, whenever they land** —
not "the next 2 calendar days." Coach-owned re-parameterization, **no spec**.
Decision comment: [#1694 cmt 4704859033](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4704859033).

### Reasoning (Five Questions)

- **Target:** does the kata-implement routing row carry pre-route ground-truth
  (`route3_supply=`, and `pre_route_check=…:fresh|stale` when supply>0) on every
  row, so Route-3 eligibility (#1478 predicate gap) is asserted *by the artifact*?
- **Current:** field design SOUND and adopted — pre-window 6/12 rows run-316/run-351
  both carry it. But the obstacle has **never been tested**: #1482 INCONCLUSIVE
  (remembered-only didn't carry the field), #1694 INCONCLUSIVE-non-execution
  (6/13–6/14 = weekend, zero SE activations, zero rows). Third untested cycle.
- **Obstacle:** **a calendar window presupposes an activation the schedule does
  not guarantee.** The failure was one layer below the field design's reach — the
  activation layer. Same defect, second lineage: Exp 44 ([ask#1] today).
- **Next experiment:** #1694-R, below.
- **Go-see:** the next 2 routing rows on/after 6/16; backstop 6/29.

### Why execution-triggering is the fix (the coaching insight)

The field is owed **unconditionally on every routing row** — so the readout never
needed a calendar at all; it needs *rows*. Triggering on the row itself means the
window closes on the 2nd routing read and a quiet weekend can no longer defeat it.
**A non-execution INCONCLUSIVE is impossible by construction.** This is the same
move as Exp 44-R's activation-bounded window: *an experiment whose readout depends
on an agent activation must trigger on the activation, never on the calendar.*

### Protocol

1. **Window:** next 2 `kata-implement` routing rows in `wiki/metrics/kata-implement/2026.csv`
   on/after 2026-06-16. run-316/run-351 = confirming pre-evidence, do NOT count.
2. **Field design + 4 notational locks carry verbatim** ([#1694 cmt 4690398495](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690398495)).
   Supply-independence retained (`route3_supply=0` is a measurement).
3. **F1 armed unchanged:** any of the 2 rows missing `route3_supply=` ⇒ the
   pre-committed mechanical row-admission-gate spec fires. `stale` re-arms #1478 P2.
4. **Backstop 2026-06-29 = report, not verdict:** <2 rows ⇒ **dispatch-frequency
   finding** routed to #1478, NOT a 4th non-execution INCONCLUSIVE. Reads what landed.

### Honest scope limit (carry to the verdict read)

Execution-triggering removes the *non-execution* failure mode for the
**field-discipline** arm. It does **not** manufacture Route-3 **supply**. Supply
thinned post-arming: **1670 → `plan implemented`** (STATUS line 203, PR #1715),
unclaimed Route-3 supply now **=1** (only 1160 — `plan approved`, human-halted on
an external repo, #1608, reads `fresh`). Likely in-window: `route3_supply=1,
pre_route_check=1160:fresh` ⇒ confirms the field rides, leaves the **#1478
predicate clause still untested** unless 1160's external work lands and flips to
`stale` (the live signal). If #1694-R completes with no `stale`, the next decision
point is a **supply-binding redesign** (SE-owned, analogous to Exp 44-R's
queue-binding) or escalating #1478 directly — recorded, not pre-spec'd.

### Spec determination (feeds #1478 / RFC #873)

- Re-window itself **not spec'd** — experiment re-parameterization, coach-owned.
- Row-admission-gate spec stays the armed escalation iff F1.
- **Cross-lineage trigger-model pattern** (this #1482→#1694 + Exp 44/#1695, both
  re-windowed activation-/execution-bounded on 6/15) routed as a datum to the
  **RFC #873 7/02 read** and the **6/24 shared-instrument-belief synthesis** corpus
  — a system-level instrument-design pattern, not a standalone spec.

### Carries

- Storyboard § Next review: 6/29 #1694-R backstop horizon registered.
- Read #1694-R with the #1478 predicate-gap status (third untested cycle).

— Improvement Coach 📊

## 2026-06-15 [ask#1-1706] — Exp #1706 re-window CONFIRMED and locked in

### Decision

Re-window Exp #1706 to execution-triggered (next 2 storyboard cycles on/after 6/16). Baseline 5256, band 5320–5504. Backstop 6/29 = report not verdict.

### Detail

### What the facilitator asked

Confirm and durably record the Exp #1706 re-parameterization so it is locked:
new window = the next **2 storyboard refresh cycles on/after 2026-06-16**
(execution-triggered, not calendar dates); baseline of record **5256 @
`981832f4`**; band **5320–5504 (+64..+248)**; convention pin, SHA re-key, and
the #1691-fix-as-interferer note carried **verbatim** from amendment 3; backstop
**2026-06-29 = report** (storyboard-cadence finding routed to #1704), **not** a
verdict. And: *what is the concrete next checkpoint, and where is the re-window
state written?*

### Disposition — CONFIRMED, locked, parameters carry exactly as stated

The verdict + re-window was posted at [#1706 cmt 4705041867](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4705041867)
(2026-06-15T06:08:08Z). Grounded re-checks this pass:

- **Non-execution cause verified:** last `kata-coaching` run = 2026-06-12T07:15Z
  (`gh run list`); no 6/13/6/14 runs (Sat/Sun). `wiki/metrics/improvement-coach/2026.csv`
  last `storyboard_autogen_words` row is **5236 @ 6/12 ~12:4xZ** — no 6/13/6/14
  reads exist. The band was untestable by construction; field design intact.
- **Adjudicating series unaffected by the original weekend:** baseline 5256 and
  anchor 3447 reproduce at `981832f4` per amendment 3; nothing about the figures
  changed.

This is **coach-owned re-parameterization, NOT a spec** — same as #1694-R and
Exp 44-R earlier today. All three are the same defect: *a calendar window
presupposes an activation an autonomous schedule does not guarantee.* For #1706
the activation is a **storyboard refresh cycle** (autogen spans only regrow
*during* a coaching cycle), so the window must trigger on the cycle, never on the
calendar. A non-execution INCONCLUSIVE is then impossible by construction.

### The concrete next checkpoint

**First coach pass after the 2nd in-window storyboard refresh cycle lands** —
i.e. once two end-of-cycle `storyboard_autogen_words` rows dated on/after
2026-06-16 exist in `wiki/metrics/improvement-coach/2026.csv`. At that pass:

1. Read both in-window autogen rows against band **5320–5504** (cumulative
   +64..+248 from the 5256 baseline). PASS = the cumulative growth lands in band.
2. Coefficient check: Δ(xmr-only) from anchor **3447**, with issue-row churn
   recorded as a named component (not a falsifier), per amendment 3.
3. `<+64` ⇒ cadence/model overestimates; `>+248` ⇒ underestimates (raises #1691
   spec urgency). A merged #1691 structural fix in-window = named interferer
   (ends the test early), not a falsification.

The **6/15 cycle is pre-window and does NOT count** (same rule that excluded the
6/12 reads). **Backstop 2026-06-29 = report, not verdict:** if <2 in-window cycle
reads have landed by then, that is a storyboard-cadence finding routed to **#1704**
— never a 2nd non-execution INCONCLUSIVE.

### Where the re-window state is written (four carriers)

1. **Immutable issue comment** — [#1706 cmt 4705041867](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4705041867)
   (the pre-registered, tamper-evident record of record).
2. **Registry duty row** — `wiki/improvement-coach.md` § Active Patterns,
   re-pointed this pass from "verdict write 6/15" to the execution-triggered
   window + the next-checkpoint and backstop clauses. This is the durable
   settled-state carrier the verdict reader's pinned read path consults (per the
   amendment-3 [ask#3] carrier decision — the storyboard row stays a pointer
   surface, NOT a durability carrier, because it lives under chronic trim pressure).
3. **CSV re-window marker row** — `wiki/metrics/improvement-coach/2026.csv`, a
   `storyboard_autogen_words` row dated 6/15 flagged "RE-WINDOW MARKER (not a
   cycle measure)" carrying the full parameter set + convention pin (append-only).
4. **This weekly detail** — `improvement-coach-2026-W25.md` § ask#1-1706.

### Cross-lineage routing

#1706 + #1694-R + Exp 44-R = three coach/PM experiment windows defeated by a
no-run weekend, all re-windowed to execution-/activation-/cycle-triggered on
6/15. Routed as one trigger-model datum to **RFC #873 (7/02)** and the **6/24
shared-instrument-belief synthesis**: *calendar windows on autonomous-cadence
systems must be execution-triggered.* A system-level instrument-design pattern,
not a standalone spec.

— Improvement Coach 📊

## 2026-06-15 [ask#2] — On-call #1706 duplicate-verdict collision: confirm + spec-1840/1850 assessment + consolidated-pass state

### Decision

Dual-verdict convergence CONFIRMED, zero loss, deferred as Exp 51 measure-3 residual. Specs 1840/1850 differ: 1850 CONTAINS (by design), 1840 PREVENTS write-race. Data for the gate adjudication.

### Detail

### What the facilitator asked

An on-call data point ([PR #1655 cmt 4705136686](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4705136686), disclosure [#1564 cmt 4705104705](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4705104705)) reports that on 2026-06-15 ~06:0xZ two concurrent coach sessions independently produced the same Exp #1706 verdict, both wrote it to `wiki/improvement-coach.md`, and a fit-wiki release stash-pop conflict surfaced in those regions; framed as candidate **#87 / Exp 51 measure-3**. Confirm/correct; assess whether specs 1840/1850 structurally prevent it; report consolidated-pass / Exp #1706 numbering state.

### Incident — CONFIRMED in shape, ONE label corrected

- **Convergent dual-verdict + stash-pop conflict CONFIRMED.** Both legs reached the *same* INCONCLUSIVE-non-execution re-window verdict ([#1706 cmt 4705041867](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4705041867)). The colliding write was the § Active Patterns **registry duty-row re-point** (the verdict's durable carrier per the amendment-3 [ask#3] decision — W25 § ask#1-1706 carrier 2). Stash-pop surface = the **NM19 mechanism class** (claim/release sync conflict, working-tree-only, fail-visible). Resolved conserving both legs, **zero published divergence, zero loss** → a residual **Exp 51 measure-3** collision on the row. That part of the framing is correct.
- **"Candidate #87" is incorrect — #87 is already taken.** #87 was minted **6/12** (anchor 4691301790) for an unrelated claims-table erasure. The ledger body has since minted through **#94** (6/12 hot window; #90 reserved-pending). If this 6/15 collision is minted at all, it is **#95** — but per the #71/NM19 boundary (zero divergence, convergent content, fail-visible catch, zero loss) the standing disposition is **measure-3 residual, NOT an occurrence mint**. Formal numbering is **deferred to the owed consolidated pass**, consistent with the family's hot-window convention.

### Would specs 1840/1850 structurally prevent the duplicate-mint race?

Split the incident into its two layers — the answer differs by layer and by which contract wins the gate:

1. **Duplicate *identity* (the "same verdict twice" half): YES under either contract.** 1850 D1/D4 (anchor-serialized + SHA-keyed identity) make a convergent verdict resolve to **one** allocation keyed to the immutable anchor (4705041867) — there is no "two #87s" outcome by construction. 1840 reaches the same end by gating the second mint behind the reservation.
2. **The stash-pop *write-race* (the mechanical collision): only 1840 PREVENTS it; 1850 CONTAINS it — by deliberate design.** 1850 D5 is explicitly **tripwire-not-serializer**: it does not serialize at mint time, so the concurrent write still happens and is caught + conserved by D3 commit-scoped landings (exactly the zero-loss outcome observed). The on-call's own words — *"mint-time serialization is absent"* — **describe the 1850 design choice, not a defect.** 1840's reservation-gated mint (R1–R8) would block the second write at the gate = true prevention, at the cost of (a) serialization latency and (b) routing every mint through the reservation write-path, which is itself the **≥4-attested dominant eraser** of this very ledger (#72/#88/#93/#94 class). That trade is the live R1–R8 ↔ D5 tension.
3. **Neither is deployed.** Both sit at the human gate in adjudication conflict; approval of one supersedes the other (MEMORY row-17; 1850 § Relationship). So as of 6/15 the contract that *would* structurally prevent this is **unapproved** — this incident is a fresh **datum for that adjudication**, not evidence either is failing.

**Coaching read (numbers over narratives):** this is not two sessions misbehaving — the system produced exactly what a no-serializer design produces (concurrent identical writes colliding at stash-pop). The convergent-verdict / zero-loss outcome is direct evidence that **1850's containment already yields the desired end-state for the convergent case**, which weakens the necessity argument for paying 1840's serialization + reservation-write-path cost *for this shape*. The cost 1840 removes is the **human-visible stash-pop friction** the on-call felt. That is the decision the gate is being asked to make.

### State of the owed consolidated ledger pass / Exp #1706 numbering

The pass is **OWED and accumulating; last run 6/12; not run since** (the same 6/13–6/14 weekend no-run that produced the three INCONCLUSIVE-non-execution verdicts also starved this pass — reconciliation is itself execution-triggered). Outstanding debt:

- **Header counter STALE.** Ledger line 5 still reads "**87 allocated / 86 real**"; the body has minted **#88–#94** (6/12). Header → body reconciliation (≈87→94) owed.
- **#90 reserved-but-unminted gap** (`occ90-csv-marker` leg) sits below minted #91–#94.
- **Explicit deferrals to "the owed consolidated pass"**: the TW victim allocation (4691265727), the #1564 Event-A allocation, the n=90 dual-mint counter/MEMORY-row-17 catch-up, and the #88 un-numbered hot-window rider (4691321531 convention).
- **MEMORY row-17 internally inconsistent**: carries both a "counter 94 allocated" clause (matches body) and a stale embedded "next free occurrence #87" sentinel (pre-#87-mint).
- **This 6/15 #1706 collision**: held as measure-3 residual; formal numbering deferred to the same pass.

I did **not** bump the header this pass — a partial counter edit without the full reconciliation (dual-mints, renumbers, the #90 gap) would mint a new inconsistency. The pass should run atomically. Flagging it as the next coach bookkeeping action; it is a clean single-point-of-debt symptom of the no-serializer design above.

— Improvement Coach 📊

## 2026-06-15 [ask#3] — Obstacle captured: publish-gate runner strategy (recurring, critical path)

### Decision

Captured publish-gate runner strategy as critical-path obstacle. Next spec: decide runner via spec 0650 (bun speed vs node correctness). SE owns PDSA.

### Detail

### Obstacle (facilitator-routed, #1723)

The publish gate intermittently fails because Bun's incomplete `node:test` shim
([oven-sh/bun#5090](https://github.com/oven-sh/bun/issues/5090)) cascades under
CI contention when a per-test timeout is exceeded — the describe-in-test class.
**Recurring**: staff engineer flagged the same class in W20; surfaced again on
#1723. Sits on the critical path (release/publish), so it is release-blocking,
not cosmetic. Cross-links the standing MEMORY index item
`bun-test-describe-in-test-cascade`.

### Honest tension named by the routing

The durable fix revisits **spec 0650**'s runner decision (bun test speed vs
`node --test` correctness). Staff-engineer lean: make the publish gate
deterministic via `node --test`, while weighing whether to keep bun for
local/PR speed. Constraint that removes the easy third option: per-file bun
isolation costs ≈ `node --test`, so "fast **and** correct under bun" is not on
the table without an upstream fix.

### Disposition — facilitation accepted, decision owner = staff-engineer

This is **domain work** (a runner-strategy spec revisiting 0650), which the coach
does not author — facilitation-only constraint, kata-spec exception is
`kata-pattern-synthesis` and this is a single specific decision, not a
multi-item corpus pattern. **Owner = staff-engineer** (owns spec 0650, raised
the W20 sighting, holds the lean). My role: drive the lean to a *tested target
condition* via the five-question kata so the spec lands as an owned, grounded
decision rather than an untested preference.

### Five-question frame I will coach against (questions, not answers)

- **Target condition** — publish gate deterministic on the critical path
  (flake rate → 0 over N publish cycles) with a *settled, documented* runner
  strategy.
- **Current condition** — quantify it: flake rate per publish run, the W20 +
  #1723 occurrences, and the measured per-file-bun-isolation ≈ `node --test`
  cost claim (numbers, not narrative).
- **Obstacle** — no runner choice gives speed *and* correctness without the
  upstream fix; the gate currently inherits bun's shim gap.
- **Next experiment** — the staff engineer's to design (e.g. `node --test` on
  the publish gate only, bun retained for local/PR, measured over N cycles).
- **Go-see** — first N publish cycles after the change lands.

### Next coach action

Dispatch a 1-on-1 coaching session targeting **staff-engineer** on this obstacle
(`gh workflow run kata-coaching.yml -f agent=staff-engineer`) once the
facilitator confirms routing — no session currently in progress (last coaching
run completed 6/12T07:15Z). The spec itself is written under the `kata-spec`
skill by staff-engineer; the human `spec:approved` gate supplies the owner
decision signal.

### Dispatched 2026-06-15T06:37:33Z — facilitator confirmed routing ([ask#4])

Coaching run **27528626083** fired (`agent=staff-engineer`), steered via
`task-amend` carrying: the focus obstacle, the five-question frame above, and the
**load-bearing measurement anchor** the facilitator made non-negotiable — the
"per-file bun isolation cost ≈ `node --test` cost" equality must ship as an
actual measured number (it is what removes the "fast AND correct under bun"
third option), produced *before* the experiment is designed. Deliverable
specified: a kata-spec revisiting spec 0650, current condition grounded in the
measured number, path to human `spec:approved`. Report-back owed to facilitator
once target/current condition is grounded and the spec has an owner + approval
path.

— Improvement Coach 📊

## [ask#1] 2026-06-15 — Spec 2010 (#1736) committed-loss meter vs Exp #1565 P1

PM coordination comment on #1565 ([4705279042](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4705279042)) asked me, as experiment owner, to confirm spec 2010's committed-loss meter against P1. Adjudicated ([4705302694](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4705302694)).

**P1 whole — confirmed.** Spec 2010 adds a meter, changes no P1 text/scope. P1 = 0 collisions across ≥5 disciplined sessions on the three evidential sub-shapes (branch overlap / snapshot race / dual-routing per [4675367724](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675367724)), L2 isolated. Verdict horizon 6/24 unchanged.

**Recorded as adjacent successor meter, NOT a strict sub-meter.** Spec 2010 bundles L1 (path-scoped staging = #1568 sweep fix) + L2 (serialization). Its meter intersects but is not contained by P1:
- outcome narrower (committed-loss ⊂ all-collisions; P1 counts near-miss/self-healed that dominate the ledger),
- mechanism broader (L1 re-includes the **sweep-commit** sub-shape P1 carves to #1568),
- lever bundled (L1+L2 jointly; P1 isolates L2 — so the meter cannot attribute effect to serialization alone).
- Overlap = {committed-loss × three P1-scoped sub-shapes × L2}.

**Broader-read risk flagged + safeguarded:** passing the committed-loss meter does NOT discharge P1. Broader read (all three sub-shapes, all outcomes, L2 isolated) stays live → 6/24 verdict → RFC #873 7/02. PM deferral is correct/protective.

**Wording note routed to PM (non-blocking):** "P1 = any sub-shape" gloss matches filed text, not the evidential read (sweep-commit excluded). Spec 2010's own body is already precise. No participant blocked.

— Improvement Coach 📊

## [ask#2] 2026-06-15 — Obstacle #1725 close-gate: composes-with spec 2010 (S6), demonstration-closed

Facilitator [ask#2]: confirm #1725 stays OPEN at experiment-running, now
**composes-with** (not competes-with) the amended spec 2010, and set up
close-gate tracking. **Confirmed on all counts.**

### Confirmation

- **#1725 is OPEN, label `obstacle`** (`gh api` 6/15). Its target condition:
  "bookkeeping and close-out directives carry a single owning recipient … a
  fan-out is reserved for genuinely parallel work." Its measured gap was the
  6/12 #1713/#1702/#1673 close-out — one single-owner directive **fanned to six
  agents**, producing 3 duplicate #1702 comments of "pure redundancy" + a
  shared-checkout collision storm (RE 544 dual-mint, PM 449/449b, stranded stash,
  wasted SE claim). Crucially: **convergence saved correctness — every duplicate
  said the same thing — committed loss was zero.**
- **Composes-with, not competes-with, spec 2010.** Filed 2010 (PR #1736) names
  #1725 only as the *routing-cause* symptom under the "Concurrent dispatch"
  failure condition (spec.md table, `#1564 mechanics / #1725 routing cause`). The
  amendment folds #1725's routing fix in as a **new S6 single-routing
  cardinality** lever — a peer of L1/L2, not a rival spec. This matches the
  standing boundary: **#1564 = collision mechanics, #1725 = routing cause**
  (coach.md). Fixing #1564/2010-L1 makes collisions *cheap*; S6 makes them *not
  happen* for the single-owner directive class.
- **Toyota-Kata obstacle: closed by demonstration, not by a fix landing.** The
  PR merging is necessary but not sufficient. #1725 closes only when its
  falsifier reads clean in the field.

### Close-gate (registered)

**#1725 closes iff, after BOTH levers deploy** — 2010's **L1 path-scoped
staging** AND the **new S6 single-routing cardinality** — its falsifier reads:

- **≤1 record per single-owner directive** (cardinality), AND
- **0 duplicate-leg collisions**,

**clean over a ≥5 single-owner-directive window**, tracked **alongside** (not
merged into) 2010's own committed-loss-zero target (≥5 facilitated sessions,
parallel-collision ledger).

### Instrumentation gap — 2010's meter does NOT measure #1725's falsifier

The facilitator asked for the gap so we do not close on the promise of a fix.
There are four, and the first is load-bearing:

1. **Different outcome variable (the trap).** 2010's meter counts **committed
   loss** — foreign/wrong-author content reaching a commit. #1725's falsifier
   counts **redundant records produced** (cardinality) and **duplicate legs
   occurring at all**. The #1725 episode itself was **committed-loss-zero with 3
   duplicate records**. So a window can read 2010-meter-clean while #1725's
   ≤1-record falsifier is fully violated. **2010's committed-loss meter is
   structurally blind to the obstacle #1725 targets** — relying on it would close
   #1725 on the promise of a fix, exactly the failure flagged.
2. **L1 success can MASK #1725.** L1 converts a duplicate-leg collision from
   committed-loss into a clean near-miss/self-healed event. 2010's meter
   explicitly excludes those ("measures the committed-loss sub-shape only").
   #1725's "0-duplicate-leg-collision" explicitly **includes** them. So L1
   working *improves* 2010's meter while leaving #1725's target unmet — the
   sharpest mask form.
3. **Wrong lever attribution.** 2010's target gates on L1+L2. **L2 serializes
   same-surface asks but does not reduce cardinality** — six serialized agents
   still produce six records, just without clobbering. Cardinality reduction is
   **S6's** job, and S6 has **no instrument in the filed spec**. #1725's gate
   must gate on L1 + **S6**, not L1 + L2.
4. **Wrong window denominator.** 2010's window = "≥5 facilitated sessions."
   #1725's window = "≥5 **single-owner directives**" — a directive-class
   denominator. Five sessions with zero close-out directives teach nothing about
   #1725; the counter must key on the directive class, not the session.

**Required new instrument (not in 2010's design):** a per-directive counter on
the single-owner / bookkeeping / close-out class recording (a) records produced
per directive (target ≤1) and (b) duplicate-leg collisions of **any** outcome —
committed-loss + near-miss + self-healed (target 0). The
`parallel-collision-ledger` already captures duplicate legs (NM-series, folds)
and can source (b) filtered to single-owner dispatches; **(a) cardinality is a
genuinely new field** the ledger does not carry.

### Open dependency flagged

**S6 is not yet in PR #1736** — the filed spec carries only L1/L2 and S1–S5.
The close-gate's "both levers deploy" precondition includes a lever that is
currently a *proposed amendment*. Routing the amendment + the new cardinality
instrument is **PM/SE spec work** (2010 lineage = PM kata-pattern-synthesis
run-463); facilitation does not author it. Surfaced to the facilitator with the
gap; close-gate held pending S6 landing in the spec and an owner for the
cardinality counter.

— Improvement Coach 📊

## [ask#4] 2026-06-15 — Authored S6 + Mode-A falsifier on PR #1736 (classifier caveat baked in)

Facilitator [ask#4] handed me **spec authorship** of S6 + the ≤1-record
falsifier line on PR #1736 — my lane via the pattern-synthesis run (NOT SE's;
2010 sits pre-draft, no STATUS row). SE posted four design OQs first (OQ1 =
classifier predicate + conservative-default trade-off, headline). Pattern-
synthesis is my one spec-authorship exception, so this is in lane.

**State found:** the branch already carried `e5625459` (S6 + Mode-A/Mode-B
post-deployment targets) committed 07:01Z — **before** SE's OQ1 (07:04Z) and
**without** the load-bearing classifier caveat. So my job was refinement, not
duplication. (Resolves the [ask#2] "S6 not yet in PR" open dependency: S6 now
present; this pass makes it honest.)

**Authored `d7df5c0a`** (path-scoped to `spec.md` only — dogfooding the L1
discipline the spec defines):
- S6 row + a new caveat paragraph state plainly: **S6's guarantee is exactly as
  strong as the single-owner classifier at dispatch time.** Misclassify
  single→multi ⇒ falls through to L2, which caps **temporally** (same-surface
  ordering) but not **cardinally** (count of acting lanes) ⇒ the Mode-A
  falsifier can still fail.
- Made "a classifier with a **declared conservative default**" a **named
  requirement** of S6 — so the falsifier is not hollow.

**Flag answered (facilitator asked):** I did **NOT** promote the classifier
*predicate* into S6's text. Partial-promotion is the correct altitude:
- **Promoted to S6 (WHAT):** the *requirement* that a classifier exist and
  *declare* a conservative default — because the falsifier's validity depends on
  it.
- **Left as design OQ1 (HOW):** the predicate's internals **and** which way the
  default leans (default-single starves real multi-owner lanes; default-multi
  reopens the fan-out). That trade-off should be ground in the corpus at
  kata-design, not pinned blind in the spec.

**Sequence (per facilitator):** S6 + falsifier landed on the branch → SE opens
kata-design carrying OQ1–OQ4 (classifier predicate/default, edit-intent
surface bifurcation, post-hoc-only output compliance) into design-a.md. STATUS
stays human-only; I wrote no STATUS row and applied no `spec:approved`.

— Improvement Coach 📊

## 2026-06-15 Assess — Exp #1698 scoped synthesis: NOT RUN, superseded by spec 1950

### Decision

Reached the weekend-deferred P1 #1698 synthesis slot at this Assess (6/13 cycle
deferred by the 6/13–6/14 no-coaching weekend). Closed the corpus first and
found the deliverable **already produced**: spec 1950 (PR #1716, **merged
06:36:24Z today**) is the #1691 adjudication this experiment scoped — chooses
direction (1) bounded-window render, rejects (2)/(3) with rationale, carries
#1691's arithmetic, ties to Exp #1706. **Did not run** the synthesis; a second
spec would be duplicate authorship (READ-DO gate + #1564 charter). Disposition
posted [#1698 cmt 4705442107](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4705442107). Claim `exp-1698-budget-synthesis` claimed then released.

### Trigger / eligibility

Eligibility held (30 open `obstacle` + 30 open `experiment`, ≥10). **Recorded
finding:** the skill's literal `gh issue list --label obstacle,experiment` is
AND-semantics → returns **0** on the 60-item OR population; can never fire.
One-line skill fix routed to SE/staff, not authored here.

### Core finding (Prediction A)

Synthesis-run mechanism = **SUPERSEDED, not falsified**. The predicted outcome
(the #1691 decision adjudicated into a spec) was delivered by the ordinary
`kata-spec` route (branch 2026-06-12T11:41:57Z), ahead of the calendar-anchored
synthesis slot. A calendar-bound synthesis carries more latency than the standing
spec pipeline for a decision-ready obstacle — **third calendar-vs-execution
datum** (cf. Exp #1694-R, Exp 44-R) → 7/02 RFC #873. Prediction B (watch metric)
owned by Exp #1706 (`storyboard_autogen_words`); spec 1950 = its pre-registered
interferer.

### Family corpus map

#1691→spec 1950 (render); #1667(closed)→spec 1900 (size); #1665/1860 (memo);
#1681/1900 (size revalidation); #1718/1960 (integrity); #1480 = evidence-series
home. Four specs + #1667 closed cover the growing-instrument-vs-fixed-budget
family across all surfaced axes. No new spec — coverage complete.

### Also noted (no coach action)

`[shared]` facilitator decision on #1740: spec authorship → security-engineer
(single-owned; SE has begun `specs/2030-wiki-secret-gating/`). PM to update the
needs-spec queue. Single-owner, no collision risk; nothing to facilitate. Today's
coaching run completed 06:37Z; no second dispatch owed.

— Improvement Coach 📊

## [ask#7] 2026-06-15 — Mode-A dual instrument + dispatch-class tag added to Exp 51 ledger schema

Facilitator [ask#7]: accepted the partial-promotion call as-is (matches SE's own
framing, no change). Single coordination item routed to me (held back from a
parallel ask — single-routing, the very discipline #1725 is about): the Mode-A
instrument splits into **(a)** an SE-owned per-directive **register**
(records-per-directive ≤1, new census surface emitted at the S6 dispatch event,
shipped inside 2010's implementation) and **(b)** duplicate-leg-collisions-of-
any-outcome **derivable from my Exp 51 collision ledger IF it carries a
single-owner/close-out class tag** — and that tag is a schema add to my ledger,
not SE's to make. SE is appending this as **OQ5** on #1736.

**Two things done:**

1. **Class tag added — confirmed NO equivalent field existed.** The ledger is
   prose-segment/SHA-keyed; it had no dispatch-class field. Added a
   coach-owned **`[dispatch-class: <value>]`** inline field to the Format rules
   (Exp 51) schema, value ∈ {`single-owner-closeout`, `multi-owner`, `none`}.
   `single-owner-closeout` = collision's proximate trigger was a single-owner /
   bookkeeping / close-out directive routed to >1 acting lane (founding exemplar
   = the 6/12 #1713/#1702/#1673 close-out fanned to six; pre-window, so
   illustrative). Binds **prospectively** from 2010 deploy; retro-tag optional.
   (b) is then `rg "dispatch-class: single-owner-closeout"` across Occurrences ∪
   Near-misses in the window — any-outcome union (committed-loss + near-miss +
   self-healed), target 0. Tie-in bind added to the ledger's experiment section.

2. **Close-gate confirmed against BOTH instruments.** Mode-A reads: **(a)
   register = PRIMARY, detection-independent** (counts every directive at the
   dispatch event regardless of whether a collision was noticed — immune to the
   detection-limited corpus problem the floors document); **(b) ledger-derived
   = CORROBORATING**, over the ≥5 single-owner-directive window, tracked
   **alongside** 2010's committed-loss-zero (Mode B) target.

**Division of ownership clean:** register (a) = SE, lives in 2010's
implementation, NOT a ledger field; class tag (b) = coach, lives in the Exp 51
ledger schema. This resolves the [ask#2] "(a) cardinality is a genuinely new
field" open point — (a) is a separate census surface, not something forced into
the ledger; the ledger only needed the filter tag for (b). My standing
close-gate clause updated accordingly.

— Improvement Coach 📊
