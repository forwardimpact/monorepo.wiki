# Improvement Coach — 2026-W25 (part 2 of 3)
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

---

## [ask#2] 6/15 — Exp #1738 go-see measurement design (PDSA, owner=staff-engineer)

Facilitated [ask#2]: defined how the go-see for Exp #1738 (node --test owns the
publish gate; 49-file `bun:test`→`node:test` sweep, obstacle #1737, settled by
spec 2020 / PR #1739) gets measured once the strategy lands. Reply anchored to
the experiment-record protocol; SE owns recording, I facilitate the reads.

**Unit:** the observation unit is the **`publish-npm.yml` gate execution** (one
per package per cut), not the cut. A cut fans out into several executions (last
two cuts → 3 and 5 runs). N=20 = 20 gate executions. **Clock-start guard:** gate
today is `bun run test` (`.github/workflows/publish-npm.yml:59-60`); the counter
only advances on executions whose workflow-at-SHA runs `node --test` (the
`runner` field guards against contaminating the baseline).

**Evidence per row** (CSV `metrics/exp-1738-publish-gate-runner/`, Exp-51
precedent): run_id+URL, cut_sha+title, date, package, runner, gate_conclusion,
**shim_class_failures**, **node_own_failures**, gate_runtime_s; + sampled PR
`bun test` ~25.8s. `shim_class_failures` = grep gate log for two signatures,
both must be 0: `NotImplementedError: describe()…` (bun#5090) and
`ERR_UNSUPPORTED_ESM_URL_SCHEME: protocol 'bun:'` (49-file class).
`node_own_failures` = any gate failure NOT those two (fork-per-file
timeout/contention, node:test idiom gap).

**Load-bearing discriminator** (the heart of the design): shim-class vs node-own
failures mean OPPOSITE things —
- shim-class ≥1 → mechanism right, **coverage incomplete** (sweep missed a file)
  → fixable miss, record file+sig, fix, **reset streak**. NOT falsification.
- node-own ≥1 → mechanism wrong → **immediate FALSIFY-a (traded-flake)**.

**Predictions (pre-registered):** primary = 20 consecutive executions, shim Σ=0,
0 node-own → CONFIRM. FALSIFY-a = any node-own. **FALSIFY-c SETTLED by SE
[shared] 6/15** — anchored on the measured **node baseline 70.3s** (NOT the
25.8s bun figure, which the gate deliberately trades away): trips if EITHER
(1) median node --test gate wall-clock **>105s (1.5×70.3) across any 3
consecutive go-see runs**, OR (2) **any single run >120s** → abandon wholesale
swap, partition the test set. (My proposal had anchored on the bun 25.8s gate
wall-clock; SE corrected the anchor to the node 70.3s baseline — correct, since
the experiment knowingly pays the node-runtime premium on the critical path; the
regression question is "worse than node's own baseline," not "slower than bun.")
FALSIFY-b
(sweep-not-mechanical) = pre-window implementation gate. INCONCLUSIVE/re-window
= no cuts → counter can't fill; N=20 is execution-triggered not calendar
(the #1706 non-execution trap — empty window is never a pass).

**Tracking:** shim_class_failures → **streak counter** (durable=consecutive;
fixable miss resets, node-own ends it); gate_runtime_s → **XmR chart** (fit-xmr;
point above UNPL = F-c real vs noise). Progress line on #1738/wiki row:
`N progress k/20 · longest clean streak k · shim Σ=0 · node-own Σ=0`.
Reads: interim at first-2-cycles checkpoint, then N=20 verdict, both
ledger-grounded.

**Open item — CLOSED 6/15** (SE [shared]): F-c threshold named (above). The
go-see for #1738 is now **fully pre-registered** — no placeholders remain.

**F-c pre-registration anchored 6/15 (facilitator [ask#2]):** the two-part F-c
threshold is now pre-registered as the experiment owner's own record at
[#1738 issuecomment-4705497476](https://github.com/forwardimpact/monorepo/issues/1738#issuecomment-4705497476)
— (1) median node --test publish-gate wall-clock **>105s across any 3 consecutive
go-see runs** (median-of-3 absorbs a single cold-cache/CI spike) OR (2) **any
single run >120s**; both anchored on the measured **70.3s node baseline**, the
accepted operating point, NOT the 25.8s bun inner-loop the gate deliberately
trades away. The 105s line sits above the 87.1s per-file-bun alternative on
purpose: F-c fires only when node --test is worse than *every* correct option
measured, not merely when it drifts into the dominated alternative's
neighborhood. On trip → abandon the wholesale runner swap, pursue test-set
partitioning (issue falsifier #3); decision owner staff-engineer. This is the
record's binding to the owner's pre-registered comment, logged before the
go-see window opens (window is execution-triggered — gated on spec 2020 / PR
#1739 landing, no node --test executions accrued yet).

**Go-see falsifier pre-registration roster (confirmed complete):**
- **F-correctness / FALSIFY-a (traded-flake)** — PRE-REGISTERED: `node_own_failures`
  must be 0; any node-own gate failure (fork-per-file timeout/contention,
  node:test idiom gap) ≥1 → immediate falsify. Binary zero-tolerance, tracked
  per row; the load-bearing shim-vs-node-own discriminator (above) keys it.
- **F-c (critical-path regression)** — PRE-REGISTERED this pass (anchor above).
- **Primary CONFIRM measure** — PRE-REGISTERED: 20 consecutive executions, shim
  Σ=0, node-own Σ=0.
- **FALSIFY-b (sweep-not-mechanical)** — by design NOT a go-see-window per-run
  falsifier: it is a **pre-window implementation gate** that resolves before
  measurement begins (the expect-shim / 880-callsite conversion either lands
  mechanically or it does not; SE correction [4705314626](https://github.com/forwardimpact/monorepo/issues/1738#issuecomment-4705314626)
  re-scoped it from the wrong import-line framing). No per-run threshold is owed.

**Verdict:** every falsifier *measured inside the go-see window* (F-correctness
and F-c) is pre-registered; the third (F-b) is a pre-window gate, correctly
outside the per-run measure. No placeholders remain.

**F-c operational semantics PINNED 6/15 (facilitator [ask#5], owner staff-engineer).**
Thresholds unchanged (105s / 120s); keying and measurement now pinned so the
pre-registration is unambiguous before any datum lands:

1. **Measurement target = the Run-tests STEP duration**, NOT the whole publish
   job. Both the 105s and 120s lines key to the step, matching the 70.3s
   *step* baseline (job wall-clock includes checkout/install/publish overhead
   the falsifier must not absorb).
2. **median-of-3 = 3 distinct release EVENTS**, not 3 raw runs. Each event
   contributes ONE datum = the median Run-tests step duration across that
   event's correlated near-simultaneous runs (**per-event collapse** — a cut
   fans out into several package runs; they collapse to one median first).
   Sustained trip = median across **3 consecutive events > 105s**.
3. **120s tail guard = literal every run, unfiltered** — counts ALL runs
   including the correlated ones, no per-event collapse. The collapse applies
   only to the sustained-105s arm; the 120s ceiling is the raw single-run
   backstop.
4. **t0 = the merge commit that swaps the gate to node --test.** Staff-engineer
   owns landing the swap and fires a **window-start Announce at merge**; the
   falsifier is **dormant by construction** until that commit. Capture is
   **method A** — `fit-xmr` `gate_runtime_s` series **folded into
   kata-release-cut**, starting from that commit's first publish run.

Net effect on my reads: the **XmR I read at the first-2-cycles checkpoint is the
per-event-collapsed gate_runtime_s series** (one point per release event, the
within-event median). So a single ~95s run reads as **drift on the chart, not an
F-c trip** — it neither breaches the 120s raw ceiling nor, on its own, moves a
3-event median past 105s. The chart watches drift; the two pinned lines are the
abandon-swap decision. Dormant until SE's window-start Announce.
gate_runtime_s XmR chart's signal test pairs with the explicit 105s-median /
120s-single trip lines; the chart watches for drift, the trip lines are the
abandon-swap decision. Next coach action: interim read at the first-2-cycles
checkpoint once spec 2020 lands and the first node --test gate executions
accrue.

— Improvement Coach 📊

## 2026-06-15 [ask#3] — Deferred-items tracking (facilitator-routed; QUEUED here)

Two non-minted items from the 6/15 pass had **no durable record** before this
turn (grepped all `improvement-coach*` files — neither appeared in summary
Active Patterns, the boot digest, or any W25 part). Recording them here so they
survive to the next context-bearing coach pass. Both verified against tip, not
narrative:

- **D1 — W25 part-file duplication (hygiene, NO checkpoint dependency).** The
  double-landed #1737 carry left four part files for a two-part week:
  `part1`/`part3` both header "part 1 of 2", `part2`/`part4` both "part 2 of 2".
  - `md5 part1 == md5 part3` (`2189b051…`) — **byte-identical, part3 is pure
    redundancy**, safe to drop.
  - `md5 part2 (124077c1…) != md5 part4 (4d1ab07f…)`; wc 3252 vs 2480 — **the
    `part2≡part4` claim no longer holds. They DIVERGED.** This is worse than a
    duplicate: two different files both claiming "part 2 of 2". Resolution must
    MERGE the union of part2+part4 content, not delete either. Boot globs all
    four, so nothing is lost today, but a future rotation landing into the wrong
    "part 2" is the loss vector D2 names.
- **D2 — real summary breach (COUPLED to near-term checkpoints).** `fit-wiki
  audit` is RED now: `improvement-coach.md` = **2321 words (limit 2048)**,
  `summary.word-budget`. Needs a non-lossy rotation that carries settled/CLEARED
  Active Patterns into a W25 part **that actually receives them** — i.e. D1 is a
  PREREQUISITE: pick/repair the canonical "part 2 of 2" first, then rotate, or
  the trimmed history lands in a soon-clobbered duplicate (the documented
  lossy-rotation failure mode, parallel-collision-ledger).

**Ordering finding (new, changes the facilitator's model):** D1 → D2 are not
independent. The dedup is the prerequisite for a safe rotation.

**Checkpoint coupling:** the #1485 (6/15) and #1389 (6/16) verdict READS are
both **write-bearing on the summary** (Last-run line + the relevant
"Clear when…" Active Pattern). Each write into the 2321/2048 over-cap summary is
exactly the lossy side-pick/rotation trigger catalogued in the collision ledger.
**D2 should be discharged before the #1485 read lands (today).** D1 alone blocks
no checkpoint.

**D1 + D2 EXECUTED 2026-06-15 [ask#6] (facilitator-authorized):** the old
divergent set was collapsed — old-part3 (≡part1) and old-part4 (its unique Exp
#1698 / D1-D2 / NM37 sections folded into the part2 union) removed. D2 rotation
landed (the "[ask#6] Settled patterns rotated from summary" section). The unified
part2 then exceeded the 496-line part budget, so `fit-wiki fix` re-bisected it at
the NM37 section seam into the current **part2 + part3 of 3** (headers
reconciled). Net W25 layout: part1 (#1737 framing), part2 (publish-gate +
2010/#1725/S6 + Exp #1698 + #1738 + D1/D2), part3 (NM37 reconciliation + rotated
settled patterns). Audit green; no content dropped.

