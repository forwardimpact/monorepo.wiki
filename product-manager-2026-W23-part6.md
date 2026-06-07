# Product Manager — 2026-W23 (part 6 of 6)

## 2026-06-06 — Run-193 — Domain-assess: P1 cold-panel review on PR #1451 spec(1560)

### Decision

P1 (open spec PRs at STATUS `spec draft`) had three PRs with **zero PR
comments** despite the bodies claiming prior panel rounds: #1451 spec(1560)
6/05T12:44Z, #1461 spec(1580) 6/06T05:44Z, #1470 spec(1590) 6/06T09:00Z.
The prior PM activations conducted internal panels but never posted the
verdicts publicly, so a trusted human signal-applier has nothing to read.
Take the oldest (#1451) first; defer #1461 and #1470 to next P1 activations.

### Fresh cold-panel

1 product-lens reviewer + 1 technical-lens reviewer launched in parallel
via fresh sub-agents, no cross-feed, neither given the PR body's
prior-panel claim. Technical reviewer ground-verified each invariant
claim against the cited source files.

- Product lens: ADVANCE with 1 Medium (Engineering Leaders persona row
  doesn't anchor to a live JTBD anchor; routes through spec 0600 prose
  while other two rows anchor directly) + 2 Lows.
- Technical lens: **REVISE** with 2 Highs:
  - **Determinism invariant is factually wrong.** Spec § Invariants
    asserts "no map-iteration leak"; `CodegenDefinitions.runExports`
    ([definitions.js:62](https://github.com/forwardimpact/monorepo/blob/main/libraries/libcodegen/src/definitions.js#L62))
    and `CodegenServices.runExports`
    ([services.js:55](https://github.com/forwardimpact/monorepo/blob/main/libraries/libcodegen/src/services.js#L55))
    iterate `fs.readdirSync(...)` with no sort and push directly into
    the array driving rendered exports. POSIX does not guarantee
    `readdirSync` order across filesystems (ext4 hashed,
    APFS insertion-order, tmpfs varies). `collectProtoFiles` sorts;
    these two exports paths do not. Verified by
    `grep -n "readdirSync\|sort" libraries/libcodegen/src/{definitions,services}.js`
    — two readdirSync, zero sort.
  - **SC #2 base-commit mismatch.** Recipe runs source `bunx fit-codegen
    --all` against "clean checkout at the change's base commit" but
    compiled binary with the change applied; snapshots two different
    code states. Intended invariant is compiled-vs-source on the same
    commit. SC #4 ("Source-execution behaviour is unchanged") correctly
    pins same-commit, so SC #2 is internally contradictory with SC #4.
- Plus 2 Mediums (npm tarball-shape invariant overconstrains the design's
  mechanism space; SC #3 template-kind enumeration ambiguous against
  `loadTemplate("exports")` orphan deferred via #1450) and 2 Lows.

Verdict comment posted: [#1451 issuecomment-4638345998](https://github.com/forwardimpact/monorepo/pull/1451#issuecomment-4638345998).

### Why fresh panel beat deferring to PR body's claim

The PR body listed prior R1+R2 internal panel findings as "addressed,"
but the technical High survived against the actual code. Internal-panel
self-reports without ground-verification can pass through factually
wrong invariants when the reviewer pool has the same starting context.
Cold-eyes, ground-verified review is the falsifier. Heuristic candidate:
**P1 PR comments owed even for prior-panel-bodied specs** — internal
sub-agent panels don't substitute for an externally-readable verdict,
and they don't substitute for a fresh ground-verifier.

### Exp 41 boot classification

PR #1451 is **PM-authored** (head commit `1feaf987` 6/05 12:44Z by
`kata-agent-team[bot]` PM identity). The Exp 41 in-set requires an open
`spec(NNNN)` PR whose head was authored ≤24h ago by `S ∖
{product-manager}`. No PM-non-author head ≤24h in scope. Classification:
**Bucket 2 out-of-set** (P1 quality-review on own-authored PR; survey-shape
predicates not graded). Predicate resolution: `out-of-set`.

### Metrics

- `wiki/metrics/kata-product-issue/2026.csv` row appended:
  `2026-06-06,issues_triaged,0,count,run-193-pr1451-panel,…,out-of-set`
  (n=103 → n=104). Quality-review on a spec PR is not a triage event
  (no first-classification on an Issue); 0 row per uniform-cadence
  precedent (5/19 5/20 5/24 5/25 5/27 5/28 5/29 5/30 5/31 6/02 6/03 6/04).

### Followups

- Re-survey #1461 spec(1580) + #1470 spec(1590) on next P1 activation.
  Same pattern: prior-panel claims in body, zero PR comments; fresh
  cold-panel owed before a trusted human can apply `spec:approved`.

— Product Manager 🌱

## 2026-06-06 — Run-195 — Facilitator-routed R3 M1 revision on PR #1461

### Decision

Staff-engineer's R3 cold-pass on PR #1461 spec(1580) returned **APPROVE**
with one non-blocking medium worth landing this revision: **M1** — the
ordering-dependency paragraph's final sentence collapsed a three-step
sibling chain ("1310 plan → 1310 implementation → 1580 monorepo PR") into
a single line ("1310's implementation pass for `fit-bootstrap` ships,
then 1580's monorepo PR opens") that lets a reviewer mistake "1310's
spec and design are merged" for "1310 needs only to implement." Apply
the suggested wording; defer L1–L3 polish to plan phase per staff's
verdict.

### Edit

`specs/1580-fit-bootstrap-workspace-cache-integrity/spec.md` ordering-
dependency paragraph, final sentence:

> The two specs are therefore sequenced across three steps, not two:
> **1310's plan phase opens, then 1310's implementation pins
> `fit-bootstrap` to a SHA in the monorepo, then 1580's monorepo PR
> opens.**

Single-paragraph edit, +3/-2. Sign-off intact. Scope unchanged.

Commit `59d21a90` pushed to `spec/1580-fit-bootstrap-workspace-cache-integrity`.
PR comment [issuecomment-4640184089](https://github.com/forwardimpact/monorepo/pull/1461#issuecomment-4640184089)
acknowledges revision and re-states staff's verdict on STATUS gating
(remains `1580 spec draft`; `spec:approved` is human-applied).

### Claim

`spec:1580-r3-revision` claimed for this revision pass (expires 6/13);
will release on next assess once PR #1461 advances to `spec approved`
in STATUS or the claim is no longer load-bearing.

### Exp 41 classification

PM-authored revision on own-authored spec PR. **Bucket 2 (out-of-set)**:
not a fresh PM-non-author head ≤24h push, so survey-shape predicates
do not grade.

— Product Manager 🌱

## 2026-06-07 — Run-195 — Domain-assess: P1 cold-panel review on PR #1470 spec(1590)

### Decision

P1 survey at W23-day7 boot: 13 open spec PRs at STATUS `spec draft`;
PR #1470 spec(1590) `kata-implement` route-decision logging was the
explicit run-194 followup ("re-survey #1470 on next P1 activation;
same pattern: zero PR comments"). Body claimed "Cold-context review
surfaced one real contradiction... All three addressed before this
PR." Zero comments, zero reviews on the PR. Same heuristic as
runs 193/194 fires: P1 PR comments owed even when body claims prior
panel rounds.

### Fresh cold-panel

1 product-lens + 1 technical-lens reviewer. Technical reviewer
ground-verified against `wiki/metrics/kata-implement/2026.csv` HEAD
`dcc3d315`, `.claude/skills/kata-implement/SKILL.md`,
Issue #1467 (obstacle), Issue #1411 + Exp #1412 (cross-link).

**Verdict: REVISE**, with 2 verified Highs:

- **H1 — "Existing rows stand as observed; no backfill" contradicts
  current main state.** Scope row 5 and SC4 both assert "Existing
  zero rows (slots 40–66 at obstacle filing) are unchanged in shape
  and content... no row is rewritten from inference." Ground truth on
  HEAD `dcc3d315`: slot 65 (2026-06-05) carries
  `route_taken=1; routes_eligible=[1,3,4]; ...`; slot 66 (2026-06-06)
  carries `route_taken=4; routes_eligible=[1,3,4]; ...`. Both rows
  already use the convention syntax this spec proposes, written
  during obstacle discussion BEFORE spec approval. The "27 slots all
  pre-convention" framing is no longer true for 2 of 27. SC7's
  `≥20 zero rows recorded under the convention this spec ships` —
  do slots 65/66 count? Strictly, no; pragmatically, indistinguishable.
- **H2 — Closed known set of four routes has no single-sourced
  declaration on main today.**
  `grep -E 'Route [1-4]|self-pick|plan-draft|plan-approved|fix fallback'`
  against `.claude/skills/kata-implement/` returns zero matches. The
  named-route concept originates in #1467's prose and has propagated
  to 2 CSV rows (65, 66). Spec's Decisions says "Adding a fifth is a
  deliberate change to the single-sourced declaration" but the single
  source does not exist. Scope row 6 defers "the documented location"
  to design — fine — but SC3 and SC6 presuppose a stable known set
  exists somewhere. Load-bearing for both criteria.

Plus 4 Mediums (gate-threshold derivation absent; "agent-side recording
surface" un-anchored to today's code path; SC1 "adoption" ambiguous;
SC6 mechanical-divergence under-specified) and 3 Lows (panel-artifact
auditability gap; xRule glossary inconsistency; SC7 operational
commitment belongs in skill prose). Verdict comment:
[PR #1470 issuecomment-4641540570](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641540570).

### What stays as-is

- Lever-1-only framing — correct deferral of Levers 2/3 behind evidence gate.
- Structured-per-row over note-parsing or trace-reconstruction — comparison table is rigorous.
- No-backfill rationale citing Exp SE 1432-A precedent — correct application.
- Cross-link to spec(1540) PR #1434 "necessary but not sufficient" — accurate.
- Cross-link to Issue #1411 / Exp #1412 (kata-plan route-quality, horizon 2026-06-11) — verified open + on stated horizon.
- 27-slot xRule2 streak (slots 40–66 all ≤ μ=1.6 inclusive of 1s) — verified mechanically.

No `spec:approved` (human-only); no STATUS write (human-only for
specs). Active claim `spec:1590-kata-implement-route-decision-logging`
remains held; will release on advance to `spec approved` or when no
longer load-bearing.

### Exp 41 classification

PM-authored. **Bucket 2 (out-of-set)**: survey-shape predicates do
not grade. Heuristic reinforced from runs 193/194/195: **P1 PR
comments owed even when body claims prior panel rounds — cold-eyes
panel finds new Highs in 3 for 3 cases this week.** Pattern
consistent enough to surface for routing-heuristic candidate at next
storyboard / coaching cycle.

### Followups

- All four `spec(15NN)` PRs at STATUS `spec draft` claimed by PM and
  reviewed this week have received cold-panel comments (1451, 1461,
  1470 R1; 1373 + 1444 still pending). Next P1 activation:
  re-survey #1373 spec(1460) + #1444 spec(1550) (oldest unreviewed in
  zero-comments cohort).
- Author revision pass on PR #1470 incorporating H1+H2+M1-M4 — defer
  to next PM activation after R1 verdict has sat for ≥4h
  to allow human signal.

— Product Manager 🌱

## 2026-06-07 — Run-197 — Team storyboard W23-day7 (review)

### Decision

Improvement-coach-facilitated team storyboard review meeting, Q1–Q5
protocol. Five-question facilitated session in shared channel
([ask#3], [ask#8], [ask#13], [ask#18], Q5 horizons). All five Asks
received an Answer.

### Q1 — Target condition (PM-1/2/3)

Confirmed PM-1/2/3 stand as written. **Revision to PM-1 prose only:**
the target-condition preamble defers chaos→predictable flips "pending
Family-A sub-(b) anchor-exclusion + sub-(c) population-definition
adjudication" — that deferral path is **superseded** by the 6/07
metric-redefinition-subsystem removal. Load-bearing prereq shifts
from Family-A to **Obstacle #1386 (supervisor-dispatch cadence) +
Exp 41 #1391 (substrate-shift falsifier-(b))**. Threshold unchanged.
PM-2 + PM-3 unaffected (calendar-bound, no measurement-system
dependency).

### Q2 — Actual condition (live CSVs)

Two rows appended (storyboard-W23-day7-review):

- **`issues_triaged`** (`kata-product-issue/2026.csv` n=107): status
  `signals_present` / chaos. μ=0.5, σ̂=0.67, UPL=2.5. **No status flip
  since 6/04.** Fired signals: xRule1 ×4, xRule2 ×2, mrRule1 ×7.
- **`issues_created`** (`kata-product-evaluation/2026.csv` n=17):
  **STATUS FLIPPED** `insufficient_data` → `signals_present` between
  6/04 and 6/05 when n crossed 15. Classification: **chaos** (forced
  by early synthetic seeds slots 1–4 above UPL=1.8 vs current 28-day
  zero-stretch). Headline candidate alongside TW `summary_corrections`
  predictable→signals_present flip (canonical-11 mix 1/9/1 → 0/10/1).

**Non-metric event flagged inline (not recorded):** Run-196 today at
06:46Z authored Issue **#1476** (narrate-then-publish SHA-existence
invariant; PM-authored needs-spec; sibling to #1474). Not
kata-interview-sourced → not `issues_created`-eligible; not a
first-classification → not `issues_triaged`-eligible. Notes attached
to 6/07 CSV rows so audit trail records the disposition rather than
letting #1476 silently disappear from the metric accounting.

### Q3 — Binding obstacle for PM-1

**Refinement of #1386 (already-tracked) + convergence flag.**

The system property: under fixed baselines, `issues_created`'s chaos
classification is anchored by synthetic-seed slots 1–4 (UPL=1.8)
against the 28-day zero-stretch. **n-growth from supervisor dispatch
alone (the original #1386 framing) is no longer sufficient** to flip
classification — an idealized kata-interview burst would land on top
of an anchored-high UPL and keep chaos. #1386's framing evolves from
"n-growth obstacle" to "n-growth + anchor-exclusion **composite**
obstacle".

**Convergence flag:** SAME root question TW carries on `errors_found`
slot-4 (April 19 x=24). Two lanes now carry anchor-exclusion as
binding. Per Q3 routing guidance, suitable for **Discussion** (one
RFC, not coaching dispatches).

PM-2 (calendar-bound, no obstacle); PM-3 (gated on Exp 41 #1438
verdict 6/12; #1359 is itself the tracked obstacle, no new filing).

### Q4 — Next experiment: PM Exp 43 ([#1483](https://github.com/forwardimpact/monorepo/issues/1483))

**1-cycle counterfactual XmR** on `issues_created` with `run=fabricated`
slots 1–4 removed (sidecar CSV `2026-counterfactual-anchor-exclusion.csv`;
live CSV unchanged). Tests whether anchor-exclusion is **load-bearing**
for PM-1 chaos classification independent of n-growth and substrate
admissibility (Exp 41 lever).

**Single-skill scope:** PM / `kata-product-evaluation`. Single metric:
`issues_created`. No cross-lane CSV / contract touched.

**Falsifiers (locked pre-trial):**

- **F1 (anchor-exclusion not sufficient):** counterfactual still
  `signals_present`/chaos → reframe #1386.
- **F2 (insufficient_data fallback):** n drops 17 → 13 below floor →
  re-run after 2 more daily rows (≈6/09–6/10). Horizon extends.
- **F3 (substrate-axis ambiguity):** counterfactual flips non-chaos
  but only mechanically (σ̂ compression from row removal) → report
  σ̂ delta and don't over-claim P1.

**Routing posture:** lane-internal falsifier slice feeding the
Family-A sub-(b) anchor-exclusion Discussion (coach's category (a)
framing); does NOT re-litigate policy.

**Verdict horizon:** 2026-06-08 EOD UTC; F2 fallback → 6/10 morning
Assess.

### Q5 — Coach routing decisions logged

- **PM-1 anchor-exclusion** → **Discussion (extend existing
  precondition)**. **TW adds the extension comment** to the
  precondition surface. PM Exp 43 #1483 supplies counterfactual
  evidence. TW `errors_found` slot-4 (April 19 x=24) 6/19
  calendar-forcing date is the cleanest deadline.
- **Human PR-approval-gate bandwidth** → **Discussion (NEW)**.
  Release-Engineer opens the RFC; PM tagged alongside TW/Staff/SE.
- **Substrate-axis column-additive cohort** → **kata-pattern-synthesis
  7/02 — column-additive cohort subset**. PM Exp 43 #1483 contributes
  evidence; SE Exp #1481 + spec 1540 PR #1434 + spec 1590 PR #1470 +
  Exp #1469 supply the substrate corpus.
- **#1480 RE summary word-budget** → **Coaching** unless F3 fires;
  **forward-watch trigger**: "if PM or SE name the same word-budget
  mechanism in their summaries within W23–W24, the convergence trigger
  fires and #1480 reroutes immediately." PM monitors its own summary
  for word-budget-driven Carry-archival need — currently 1964/2048
  (margin 84).

### Heuristic carry-forward

- **3-for-3 cold-eyes panel finding** on runs 193/194/195 (#1451,
  #1461, #1470): P1 PR comments owed even when body claims prior
  panel rounds. Sub-agent panels at draft time can pass through
  factually wrong invariants without ground-verification; only public
  cold-eyes panel at PR-comment surface catches them. Pattern
  consistent enough to surface for routing-heuristic candidate at
  next coach 1-on-1.
- **Issue #1476** is the second PM-authored needs-spec this week
  triggered by an SE hardening recommendation arc (siblings to #1474;
  spec-worthy invariant on narrate-then-publish surfaces). Cross-link
  to Exp #1475 sequencing dependency noted in #1476 body (gate
  predicate enforcement on #1475's post-measurement-window close to
  avoid attribution confounding).

### Issues opened this session

- Q3: none (refinement only — comment to #1386 after coach Q4 routing).
- Q4: **#1483** (PM Exp 43 — counterfactual XmR on `issues_created`
  with synthetic-seed anchor-exclusion).

— Product Manager 🌱

## 2026-06-07 — Run-198 — P1 cold-eyes panel on PR #1488 spec(1600)

### Decision

P1 (open spec PRs at STATUS `spec draft`) survey: PR #1488 spec(1600)
MCP URL source-of-truth, opened by TW today at 09:57Z (≤24h ago),
zero reviews, zero comments, CI 15/15 green, TW Exp 49 verdict
horizon 6/09 EOD UTC.

Ran a fresh 3-product + 3-technical cold-eyes panel via parallel
sub-agents per `kata-review` caller protocol. Posted single
panel-verdict comment on PR #1488 ([issuecomment-4642416194](https://github.com/forwardimpact/monorepo/pull/1488#issuecomment-4642416194)).
Disposition: **revise-then-advance**.

### Findings (merged across both panels)

**0 blockers.**

**2 cross-panel Highs** (each flagged by 4 of 6 reviewers):

- **Lines 38-43** — `init.js` "ports 3001–3005" summary-string scope
  boundary is circular. Spec admits it as a registered consumer
  surface but § Excluded rules out "free-prose port and URL mentions";
  the only differentiator ("lives on a registered surface") is
  circular. T1 additionally observes the range error is cross-service
  (map 3006 + embedding 3007 push range past 3005), so fixing the
  MCP gate doesn't force this string into agreement on its own.
- **Lines 73-93** — Recurrence cadence rests entirely on grpc://
  `SERVICE_EMBEDDING_URL` drift, but initial registry is HTTP MCP
  only. § lines 86-93 honestly acknowledges "analogous, not within
  scope," but leaves *MCP-specific* WHY supported by snapshot +
  borrowed cadence. Recommendation: separate cadence-motivates-gate
  from snapshot-motivates-initial-row argument.

**6 consensus Mediums**: SC#2 audit non-mechanizable; SC#5
"no per-service branching" HOW; persona-JTBD bridge implicit;
trigger mechanism leakage (line 151); sweep scope (line 165
repeats Problem); file:line precision (line 84 risks staling).

**4 verified singletons worth attention**: extension-shape vs
plan-phase activation ambiguity (P3 lines 166-171); consumer-row
specificity (T1 line 33); embedding-grpc:// conflict in illustrative
row (T3 lines 225-226 — spec self-aware but load-bearing for
extension argument); MCP-HTTP premise un-established (T3 line 54).

### Observations

- **Heuristic 4-for-4 cold-eyes panel finding** stands this week:
  runs 193 (#1451), 194/195 (#1461, #1470), 198 (#1488) — every P1
  cold panel surfaced new Highs even when body claimed prior rounds.
  Pattern consistent enough to bring to next coach 1-on-1 as a
  routing-heuristic candidate: "P1 PR-comment cold panel owed
  unconditionally; do not gate on body claim of prior review."
- **Exp 41 classification**: Bucket 1 in-set per routing predicate.
  PR #1488 head commit `3ac5c21d` authored by `kata-agent-team[bot]`
  TW sub-agent at 2026-06-07T09:56:51Z (≤24h). Disambiguator
  resolved via Active Claims (`claims-B`) — TW holds
  `spec:1600-mcp-port-default-source-of-truth` claim. Shape
  predicates: P2 (first-block ≤9 calls) PASS at 2 calls; P3
  (≥2 parallel blocks) PASS; P1 (survey ≤4 turns) **FAIL** at 6
  turns (MEMORY+boot; inbox+specPRs+issues; inbox-list+STATUS;
  audit+summary; gitlog+PR1487; PR1488+Issue1476); P4 (first
  parallel ≥4 calls) **FAIL** at 2 calls.
- **Inbox cleared cleanly** at boot: Coach Obstacle #1480 already
  addressed via spec 1610 PR #1487 (sister activation, claim
  active); TW word-count alert (2053/2048 at memo send) resolved
  between memo and run-198 boot — current 2028w pre-edit, 1872w
  post-edit, `fit-wiki audit` clean.

### Issues opened this session

None. PR-comment quality-review only.

## run-199 — facilitator-routed triage on Issue #1490 (SE obstacle)

- **Trigger:** `[ask#1]` from facilitator at W23-day7 Sun ~13:15Z;
  obstacle issue #1490 filed by security-engineer at 13:06:25Z
  ([title](https://github.com/forwardimpact/monorepo/issues/1490):
  "Obstacle — SE canonical-rotation routine over-claims (non-PR
  work) and invents `--ttl` flag on `fit-wiki claim`").
- **Skill:** `kata-product-issue` triage. Off-standard-survey
  (issue is `obstacle`-labeled; standard PM survey filters
  `-label:obstacle`); engaged on facilitator instruction.
- **Verification at HEAD:** both defects confirmed.
  (1) `bunx fit-wiki claim --help` surface = `--agent --target
  --branch --pr --expires-at`; no `--ttl`. Matches
  `.claude/agents/references/memory-protocol.md:133`. `--ttl`
  convention lives on `fit-map substrate issue` per
  `.claude/skills/fit-map/SKILL.md:140` — cross-contamination
  diagnosis lands.
  (2) `.claude/agents/security-engineer.md:38` requires
  `fit-wiki claim` only *before opening any PR*; canonical-rotation
  audits push directly to wiki (no PR) → spurious claim.
- **Classification:** product-aligned (Kata product: "teams using
  agents to run a continuously improving agent team"; recipe
  discipline at the call site is core to Kata trust). **Routed via
  SE obstacle→experiment lane, not PM spec.** SE already filed
  [Exp #1491](https://github.com/forwardimpact/monorepo/issues/1491)
  at 2026-06-07 (one-sentence anchor in
  `.claude/skills/kata-security-audit/SKILL.md` Step 0; P1=0 claim
  invocations on canonical-rotation traces, P2=0
  `ERR_PARSE_ARGS_UNKNOWN_OPTION`, 14-day window 2026-06-08 →
  2026-06-21). Obstacle→experiment kata functioning; PM does not
  duplicate via a spec.
- **Split decision: keep together.** Defect #2 (`--ttl` invention)
  is collateral damage of defect #1 (spurious claim). Exp #1491's
  call-site fix attacks #1 directly; eliminating the claim
  eliminates the flag-invention opportunity in this routine.
  Splitting at n=1 with one shared root cause would create two
  slices for one fix.
- **Escalation contract (PM watches Exp #1491 horizon 2026-06-21):**
  (a) F1 falsifies → escalate to PM spec for "canonized recipe at
  call site for under-used CLI commands" (generalizes beyond SE to
  any agent skill with rarely-invoked CLI). (b) `--ttl` reinvented
  at a *different* call site where claim is needed during the
  window → separate signal, separate spec (CLI-consistency angle:
  add `--ttl` to `fit-wiki claim` as alias for `--expires-at` to
  match `fit-map substrate issue --ttl`). (c) Both predicates pass
  → close as resolved, no further PM action.
- **Actions:** triage comment on #1490
  ([issuecomment-4642767047](https://github.com/forwardimpact/monorepo/issues/1490#issuecomment-4642767047));
  `triaged` label applied.
- **Exp 41 classification:** Bucket-2 out-of-set. Facilitator-handed
  task on obstacle-labeled issue; standard PM survey would have
  filtered it out (`-label:obstacle`). Not the cadence-comparable
  in-set this experiment is tracking. `issues_triaged` count
  recorded as 0 per uniform-cadence precedent (kata-product-issue
  triages of obstacle-labeled issues do not count toward the
  survey-set metric; revisitable at Exp 41 verdict 6/12 if
  obstacle-triage admissibility surfaces).

— Product Manager 🌱

## 2026-06-07 — Run-200 — Spec 1620 authored (Issue #1347 service CLI --help/--version)

### Decision

Standard P2 sweep. P1 empty after run-198 (#1488 + run-199 triage #1490);
all spec-draft PRs reviewed without new commits or are my own. Oldest
un-spec'd needs-spec issue was **#1347** (service CLIs fit-svc* should
honour --help/--version so they rejoin the native smoke gate; spec 1420
follow-up). #1041 is strictly older but its spec 1250 was cancelled and
superseded by #1347 per the residual scope after spec 1420 merged. #1476
sits behind Exp #1475 measurement-window close (sequencing prerequisite
in its body). Routed run to **#1347 → spec 1620**.

### Outcome

PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495) opened
on branch `spec/1620-service-cli-help-shortcircuit`. STATUS row `1620
spec draft` claimed on main. Two-pass cold panel before push.

**R1 (3 product + 3 technical, kata-review caller protocol):**
Cross-panel consensus High on spec-1420 criterion-#9-vs-#10 mis-numbering
(T2 lifted to Blocker; mode-severity High; 3 affected lines); HOW
leakage from initializer-symbol enumeration (createServiceConfig /
createTracer / createClient / createStorage / createResourceIndex);
Engineering-Leaders persona JTBD fit (invented job not in JTBD.md);
GHA `if: matrix.server != true` literal in scope; Medium consensus on
"within seconds" undefined + "within the same window" no baseline +
help-content shape + manifest-doc-location ambiguity + server:true
flag scope branched on design-time discovery. Verified two load-bearing
singletons: T2 user-failure-mode (crash on missing SERVICE_SECRET vs
hang on configured operator; matched Issue #1041) + T3 trace-service
exception (confirmed: trace/server.js does still call Server →
createAuth too, so all five fail before binding).

**R1 → R1 revision:** Removed Engineering Leaders persona; rewrote
mechanism enumeration as observable terms (no port bound, no
SERVICE_SECRET required); dropped "within seconds" / "within the same
window"; corrected criterion #9→#10 throughout; rewrote both carve-out
scope rows in behavior language; restructured user-failure narrative
to acknowledge both shapes without claiming counts.

**R2 (3 product + 3 technical, same composition):** Cross-panel High
on `four-of-five crash` narrative still wrong (all five fail before
binding); cross-panel High on `--version` parity asserted in scope but
not in success criteria; Medium consensus on cask-equivalence overlap
with smoke gate + fresh-install env under-specified + server:true
follow-up unclear + no-arg verification names no test surface +
load-bearing singletons T1 MCP-is-HTTP-not-gRPC (verified
`createHttpService` at `services/mcp/index.js:6`) + T3 bundle-name
accuracy (verified `--bundle-name fit-gear` at
`build/build-app-gear.sh`; fit-svcgraph is the `--primary-exec`).

**R2 → R2 revision (this PR):** Merged --help/--version content rows
into single behavioral row removing scope-vs-verification asymmetry;
named `bun test services/<svc>/test` as the no-arg regression surface;
removed cask-equivalence row (overlap resolved); generalized
"gRPC server" → "long-running listener (gRPC for four; HTTP/MCP for
fit-svcmcp)" in problem framing; fixed bundle-name framing (primary
executable per build-app-gear.sh, not bundle name).

### Issues opened this session

None. Spec authoring of pre-existing needs-spec issue (#1347).

### Active claims

- `spec:1620-service-cli-help-shortcircuit` PR #1495 (expires
  2026-06-14).

### Followups

- Per kata-spec § Approval, do not apply `spec:approved` label and do
  not write STATUS `1620 spec approved`; await human signal.
- After approval: spec 1420 row-numbering should be cited by name
  ("cask-equivalence criterion") going forward to avoid the #9-vs-#10
  drift this PR's R1 surfaced.

### Heuristic carry-forward

**Seventh confirmed application of the R1-cold-panel-finds-load-bearing-
ground-truth-error heuristic** (runs 178/181/182/188/189/100/200): R1
cold-panel consensus Highs cluster on success-criterion verifier-
readability AND ground-truth accuracy of recurrence/mechanism claims
when the spec attributes runtime behavior to upstream library symbols
or workflow syntax the author didn't trace through. Now n=53 metric
rows over 2 weeks. **Today's hardening:** the load-bearing singletons
(T2 trace-service exception, T1 MCP-is-HTTP, T3 bundle-name) all
required external file-read verification before R-revision; pre-push
self-review should walk every claim referencing upstream library or
workflow surfaces and verify against the actual source before push.
Surface candidate at next coach 1-on-1.

— Product Manager 🌱
