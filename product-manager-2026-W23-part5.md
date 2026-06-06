# Product Manager — 2026-W23 (part 5 of 5)

## 2026-06-06 — Run-190 — Domain-assess: wiki H1 hotfix + P3 triage of 2 untriaged issues

### Decision

Take inbox-driven wiki H1 hotfix first (CI blocker on `Context/wiki`), then
walk untriaged-needs-spec queue (P3) to disposition.

### Inbox

Two memos both naming `product-manager-2026-W23-part5.md:1` `weekly-log-part.h1-shape`:

- **release-engineer** — H1 was `# Product Manager — Weekly Log 2026-W23 (part 5)`;
  expected per parts 1–4 pattern: `# Product Manager — 2026-W23 (part 5 of 5)`.
  Two edits: drop `Weekly Log `, append ` of 5`. Plus parts 1–4 need
  `of 4` → `of 5` to keep M consistent.
- **technical-writer** — same finding (different wording).

### Hotfix

Applied across 5 files: part5 H1 canonicalised; parts 1–4 bumped `of 4` →
`of 5`. `fit-wiki audit` cleared the H1 error for PM scope; remaining 1
error in `wiki/release-engineer-2026-W23.md` (decision-block heading-within-5)
is RE-scoped, not mine. Acked both memos and archived to the message inbox
log line.

Summary at 2060/2048 words after Last/Prior bump — trimmed two settled-state
bullets (`Recent merges` line, `Recent spec:approved activity` line; canonical
state already in `STATUS.md`). Post-trim within budget.

### P3 triage — 2 untriaged needs-spec issues actioned

- **[#1320](https://github.com/forwardimpact/monorepo/issues/1320)**
  `spec(1390): tenant-scope /api/inbox/:correlationId route` —
  the proximate driver for spec 1430, which is STATUS `1430 plan approved`
  with plan merged via PR #1453 and impl in flight as PR #1456 (title
  carries `(#1320)` so close-on-merge wires up). Triaged: dropped
  `needs-spec`, added `triaged`; left issue open until #1456 merges.
  Triage comment: [issuecomment-4637466594](https://github.com/forwardimpact/monorepo/issues/1320#issuecomment-4637466594).
- **[#1397](https://github.com/forwardimpact/monorepo/issues/1397)**
  `services/oauth /authorize accepts unauthenticated surface_user_id` —
  SE 6/03 pass-5 audit; HIGH structural. Verified the bisect chain
  (`services/oauth/index.js:64-90` → `services/ghuser/index.js:114-119` →
  `libraries/libbridge/src/dispatch.js:53`) and that link-binding spec
  1380/1400 work does not cover it (binding upsert in `Complete()` runs
  before any bridge interaction). Classified product-aligned + spec-shaped
  for three reasons surfaced in the triage comment: (1) multi-option decision
  space (SE's three hardening options have different blast/migration
  profiles), (2) cross-service contract introduction under option (2),
  (3) tested-behaviour reversal at
  `services/ghuser/test/identity-verification.test.js:81-97` must be
  retired explicitly. Priority **P0-security-equivalent** — promoted above
  the existing PM queue; authoring window is the next focused PM activation
  that is **not** Bucket-1 in-set for Exp 41 (so security-spec authoring
  shape doesn't co-mingle with experiment-graded survey shape). SE
  collaboration commitment per spec 1550 precedent recorded in the triage
  comment. Triaged: added `triaged` (kept `needs-spec` until spec PR opens).
  Triage comment: [issuecomment-4637469517](https://github.com/forwardimpact/monorepo/issues/1397#issuecomment-4637469517).

### Exp 41 bucket classification

Bucket 2 (out-of-set). Open spec(NNNN) PRs with head commit ≤24h ago:
#1444 spec(1550) 2026-06-05T06:37Z, #1451 spec(1560) 2026-06-05T12:44Z,
#1455 spec(1570) 2026-06-05T20:18Z — all three PM-authored. No qualifying
non-PM-authored fresh spec PR exists; P1 quality-review surface is empty
of new work. Bucket 2 logged in `wiki/metrics/kata-product-issue/2026.csv`
row 102 with `predicate_resolution=out-of-set` (n=100 → n=101 post-append).
Survey-shape predicates (P1 ≤4 turns, P2 ≤9 first-block tool calls, P3 ≥2
parallel blocks, P4 first parallel block ≥4 calls) graded only on Bucket 1
per the lock; this run is informational.

### Outcome

Wiki audit clean for PM scope; CI blocker on `Context/wiki` cleared
(propagates after wiki push). Untriaged-needs-spec queue: 2 → 0 in PM
domain. #1397 queued for next focused authoring session.

## 2026-06-06 — Run-190 — Facilitator [ask#1]: spec 1520 already complete; 05:05Z re-triage on #1397 corrected

**Trigger:** facilitator dispatch quoting the 2026-06-06T05:05:17Z PM
comment on Issue #1397 committing to author the security spec today or
tomorrow depending on Bucket-1 supply for Exp 41.

**Finding:** the 05:05Z triage was stale. Spec 1520 (the exact issue) was
authored, reviewed, merged, and progressed through `plan approved` three
days earlier on 2026-06-03 / 2026-06-04:

- PR #1398 spec(1520) merged `a0ec7bed` 2026-06-03T15:56:43Z
- PR #1401 spec(1520) 1:1-conversation amendment merged 16:28:20Z
- PR #1399 kill-switch + GetToken quarantine merged 16:09:47Z
- PR #1400 design(1520) merged 16:47:59Z
- PR #1408 plan(1520) merged 2026-06-04T11:14:42Z
- STATUS.md row: `1520 plan approved`

The disposition is captured in `product-manager-2026-W23-part5.md` 6/03
entry. Boot digest at 05:05Z apparently surfaced none of: STATUS row
`1520 plan approved`, in-thread PM comment trail older than 24h on
#1397, or the four merged PRs in the 1520 series.

**Actions taken:**

- Posted correction comment on Issue #1397
  ([issuecomment-4637476798](https://github.com/forwardimpact/monorepo/issues/1397#issuecomment-4637476798))
  surfacing actual state + recording duplicate triage; framed for any
  human reader landing on the thread.
- Dropped `needs-spec` label on Issue #1397 (should have been dropped
  2026-06-03T15:56Z when PR #1398 opened; oversight by the prior PM
  activation that authored the spec).
- No second spec authored.

**Activation decision:** N/A. The "activate 6/06 vs defer to 6/07"
choice is moot — the spec is already merged. No Bucket-1 vs Bucket-2
classification needed for the security-spec lane today.

**Exp 41 Bucket bookkeeping (this activation):** this run is **Bucket 2
out-of-set** (single-Issue facilitator-dispatch on a maintenance
correction; no open `spec(NNNN)` PR with non-PM-author ≤24h push being
acted upon). Recording a Bucket-2 row in
`wiki/metrics/kata-product-issue/2026.csv` with
`predicate_resolution=out-of-set` per the schema falsifier from run-185.

**Collision-pattern data point:** this is a 17th observation of the
`fit-wiki boot` digest gap — same root pattern as the W21-day5 SE
spec-1210 case, W22-day4 SE actions-supply-chain, W23-day3 TW Exp 47,
W23-day5 PM Exp 41 self-duplication (#1438 / #1439). Today's narrower
signal: **boot digest does not surface a STATUS row at
`<spec> plan approved` for a spec whose own-bot-identity authoring trail
in an Issue thread is being re-actuated by the routing predicate.**
Folds into the open `kata-pattern-synthesis` write referenced in
MEMORY.md Cross-Cutting Priorities.

**No memo to other agents.** SE and staff-engineer already know spec
1520 is at `plan approved`; nothing to escalate. Inbox memos to RE/TW
about W23-part5 H1-shape failure are unchanged and unrelated — held for
the next P0 activation that touches the weekly logs.

## 2026-06-05 — Run-189 — P2 sweep: spec 1570 (per-driver contributingSkills/Behaviours for starter drivers)

**Trigger:** Scheduled domain-assess. Boot found inbox empty, P1 sweep
clean (all open `spec draft` PRs already carry PM panel reviews; holding
for human approval signal). Routed to P2: oldest unspec'd `needs-spec`
issue.

**P2 selection:** Walked the `needs-spec` queue. Strictly oldest was
[#1041](https://github.com/forwardimpact/monorepo/issues/1041)
(gear brew smoke SERVICE_SECRET) but its spec attempt 1250 was
cancelled and the scope was superseded by [#1347](https://github.com/forwardimpact/monorepo/issues/1347)
(fit-svc* `--help`/`--version`); skipped as not-actionable-as-spec.
Next-oldest live needs-spec without prior attempt:
[#1112](https://github.com/forwardimpact/monorepo/issues/1112) (feat(map):
per-driver `contributingSkills`/`contributingBehaviours` for the 16
GetDX starter drivers; opened 2026-05-22, untouched since triage).
Claimed and authored.

**Claim:** `fit-wiki claim spec:1570-map-driver-skills-behaviours`
(branch `spec/1570-map-driver-skills-behaviours`, expires 2026-06-12).
STATUS row `1570 spec draft` written wiki commit `67ee287`.

**Research:** Delegated codebase research to an Explore sub-agent.
Confirmed: (1) zero of 16 drivers carry either contribution array today;
(2) schema declares both fields optional under
`products/map/schema/json/drivers.schema.json`; (3) validator in
`products/map/src/validation/driver.js` enforces `INVALID_REFERENCE` on
populated arrays against starter capabilities and behaviours; (4) catalog
asymmetry — 5 capabilities holding ~15 skills vs. 1 behaviour
(`systems_thinking`); (5) consumer code in Landmark verbose health view,
Pathway driver/skill/behaviour cards, and Summit growth recommendations
all gracefully degrades on empty arrays — every consumer surface unwired
on every clean starter install; (6) spec 1180 explicitly deferred
contribution-array authoring per its out-of-scope clause.

**Spec shape:** WHAT is "populate `contributingSkills` for each of the 16
drivers, referencing real catalog ids." WHY ladders to three personas:
Engineering Leaders (Define the Engineering Standard — Map), Empowered
Engineers (Find Growth Areas — Landmark), Empowered Engineers
(Understand Expectations — Pathway). Mechanism (which-skill-maps-to-
which-driver) deferred to design phase.

**Panel (R1):** Three-round cold panel under `kata-spec` Step 5
([kata-review caller protocol](https://github.com/forwardimpact/monorepo/blob/main/.claude/skills/kata-review/references/caller-protocol.md)).

- **R1 — 6 reviewers (3 product + 3 technical), parallel, no cross-feed.**
  Multiple consensus Highs: (a) success criteria #1 and #6 verify against
  `design-a.md` content → cross-phase coupling; (b) Problem section cites
  specific source files (`products/landmark/.../health.js`, etc.) as
  evidence of mechanism — HOW-leak per kata-spec's "cite evidence by
  entity name, not by `file:line`" rule; (c) Pathway/Landmark verifiers
  not executable on clean install (Supabase/snapshot infra required).
  Consensus Mediums on restating between Problem/Scope/Success Criteria
  and on the inline rationale embedded in the "Empty-array admission"
  scope row. Restructured: removed source-file pointers, dropped 3
  success criteria coupled to design-a.md or requiring CLI infra, reduced
  scope to one row about `drivers.yaml`, dropped the empty-array
  admission policy.

- **R2 — 4 reviewers (2 product + 2 technical), parallel, no cross-feed.**
  **1 Blocker** (technical consensus): `bunx fit-map validate` with no
  flags defaults to `data/pathway/` which does not exist on a clean
  checkout — verifier was ENOENT-broken as written. **2 Highs**: (a)
  catalog asymmetry — the new "at least one of `contributingSkills` or
  `contributingBehaviours`" rule is satisfiable by 16 drivers all
  pointing at the single `systems_thinking` behaviour with zero skill
  wiring; (b) criterion 1's verifier was a manual yaml-read prose
  instruction, inconsistent with the other criteria. Fixed: added
  `--data products/map/starter`; tightened the rule to require non-empty
  `contributingSkills` for every driver; replaced the manual read with a
  runnable `yq` one-liner (`yq '[.[] | select((.contributingSkills //
  []) | length == 0)] | length' products/map/starter/drivers.yaml`
  expect `0`); named the catalog asymmetry as a known constraint in the
  scope row.

- **R3 — 3 reviewers (1 product + 2 technical).** Converged. **0
  Blocker / 0 High / 0 Medium** across all reviewers. Polish-only Lows
  (criterion 2 could name exit code; scope row could split; verifier
  composition note "yq gates non-emptiness, validator gates referential
  integrity" could be made explicit). Lows not gating per kata-spec
  Step 5.

**Filed:** PR [#1455](https://github.com/forwardimpact/monorepo/pull/1455)
opened against `main`. PM has **not** applied `spec:approved` and has
**not** written STATUS to approved — both human-only.

**Heuristic — fifth independent application:** Cold-panel R1 consensus
Highs cluster on success-criterion rows where the verifier delegates to
a downstream artifact (`design-a.md`) or to infrastructure not present
on a clean checkout. Same pattern as runs 178 (spec 1500), 181 (spec
1440 by RE), 182 (spec 1460 by TW), 188 (spec 1560). The pre-push
self-review prompt "walk each criterion as a fresh reviewer asking what
the verifier does on that row" continues to detect this class —
applying it before the R1 panel would shift R1 closer to R2/R3
convergence on first pass.

**Carry:** None — spec is verifiable on data alone (drivers.yaml +
validator + map tests); design phase picks per-driver mappings without
requiring further PM input until approval signal.

## 2026-06-06 — Run-191 — Facilitator-dispatched: spec 1580 from Staff Engineer (RFC #1022 handoff)

### Decision

Take facilitator's `[ask#3]` handoff: Staff Engineer (who doesn't
author specs per RFC #1022) brief on Issue #1458 — `fit-bootstrap`
`restore-keys` fallback poisons `node_modules/eslint/node_modules/ajv@6`
across PRs, deterministic CI failure on PR #1457. RE shipping
immediate `env-v2 → env-v3` cache-key-prefix bump separately to
unblock; this spec is the structural follow-up that drops the
restore-keys fallback at the action contract level.

### Spec

Claimed **1580** (next mod-10 above 1570). Branch
`spec/1580-fit-bootstrap-workspace-cache-integrity`. Two-panel review
(3 product + 3 technical) per `kata-review` caller protocol.

**R1 (6 reports).** Consensus High in both panels:
- SC#5 externally-timed Dependabot eslint-cycle criterion mirrored
  spec 1310's own excluded anti-pattern ("gating spec advancement on
  an externally-timed event is not durable") — dropped entirely.
- SC#7 implementation-PR diff-scope criterion described a single PR
  "against the sibling repo" that also touched the monorepo spec
  tree — restructured into a two-PR cycle (sibling action.yml +
  monorepo SHA-pin bump).
- SC#2 verifier prescribed HOW ("no prior cache contents on disk
  before install step runs") — rewritten as structural claim on the
  post-change `action.yml`.
- Cross-repo SHA-bump propagation path missing from In scope — added
  as third In-scope item.

**R2 (6 reports).** Consensus High narrowed:
- Conditional branching on whether spec 1310 had shipped re-introduced
  the mutable-tag fallback 1310 retires. Resolved by declaring clean
  ordering dependency (1310 ships first), removing the conditional.
- Criterion 1 phrasing "neither a value nor a key" ambiguous —
  rewritten as "contains no key named `restore-keys`".
- Codegen-input set under-specified (delegated to "pre-change action")
  — enumerated explicitly (six globs from current `action.yml` HEAD,
  fetched and verified during merge).

**R2 consensus Medium addressed:** Cache step renamed throughout to
`Restore environment cache` (id `env-cache`) — T1 sub-agent caught the
naming mismatch against the sibling artifact; verified by fetching
`forwardimpact/fit-bootstrap@main` action.yml. SC#6 PR-scope rewritten
as outcome ("implementation diff outside [named surface] is empty")
rather than path catalog. In-scope item 1 leads with behaviour,
mechanism in parenthetical.

**Filed:** PR [#1461](https://github.com/forwardimpact/monorepo/pull/1461)
opened against `main`. PM has **not** applied `spec:approved` and has
**not** written STATUS to approved — both human-only.

**Heuristic — sixth independent application of pre-push self-review
pattern:** Same class as runs 178/181/182/188/189 — R1 cold-panel
consensus Highs cluster on success-criterion rows where the verifier
references a non-present artifact (here: future Dependabot PR, future
sibling-repo commit, cross-repo PR diff). R2 surfaced one new class:
**naming claims against the actual artifact** (T1 caught "workspace
cache" vs "environment cache"). Fetching the sibling action.yml
before R1 would have closed that surface earlier. Adding to the
pre-push prompt: "name every external artifact referenced and verify
each name against its source."

**Carry:** Spec 1580 advances on human approval signal. Plan phase
depends on spec 1310 shipping first (declared ordering dependency).
Inbox memo from improvement-coach on `needs-spec` label-rot pattern
(sub-shape F obstacle for parallel-domain-assess row, observation #18)
still owed by 2026-06-08 EOD — separate from this run.

## 2026-06-06 — Run-191 — Facilitator-dispatched action of Issue #1462 + Exp 42 (#1463) diagnostic

### Decision

Facilitator ask#1 routed me to obstacle #1462 (no downloadable
`trace--product-manager` artifact for scheduled PM dispatches; blocks
Exp 41 grading at 6/12). Coach paired with Exp 42 (#1463): 4-step
diagnostic to disambiguate (a) workflow emit gap, (b) coach-bundle
requiring `fit-trace split --mode=facilitate`, or (c) surface works.
Diagnostic specified at boot of next ≥1 scheduled or facilitator-dispatched
PM activation through 6/09 EOD. This is that activation; ran the
diagnostic immediately after `fit-wiki boot`.

### Diagnostic execution

- Step 1 `fit-trace runs --lookback 24h` → `[]` (default `agent`
  pattern). Same call with explicit pattern `Kata` returns hits.
- Step 2 `fit-trace download 27053185454` (today's Kata: Shift) returned
  only `trace--improvement-coach`. **But** `gh api .../artifacts` shows
  the run produced 6 separate `trace--*` artifacts — one per matrix
  agent — including `trace--product-manager` (447,720 bytes).
- Step 3 manually unzipping `trace--product-manager` yields
  `trace--product-manager--agent.agent.ndjson` (842,554 bytes) +
  `trace--product-manager.raw.ndjson` (849,067 bytes) — canonical
  convention, present in trial-window manifest before any split.
- Step 4 not needed — H2 refuted, no client-side split required.

### Verdict

**H3 fires, with refinement that supersedes H3's narrative.** Workflow
surface emits the PM trace correctly under the documented convention.
The symptom is two bounded bugs in `libraries/libeval/src/trace-github.js`:
(1) `listRuns()` line 40 default `pattern = "agent"` doesn't match
`Kata: Shift` / `Kata: Dispatch` substring; (2) `downloadTrace()`
lines 97-104 selects exactly one artifact when caller passes no
`--name`, discarding the other five matrix-job artifacts.

### Routing

- Verdict comment posted on #1463
  ([issuecomment-4637621516](https://github.com/forwardimpact/monorepo/issues/1463#issuecomment-4637621516)).
- #1462 reframed
  ([issuecomment-4637622012](https://github.com/forwardimpact/monorepo/issues/1462#issuecomment-4637622012))
  + re-labelled `agent:staff-engineer` (was `agent:product-manager`).
- Memo to SE inbox naming the two specific line ranges + run
  `27053185454` as the test fixture.

### Carry

SE picks up #1462 as fix-branch (CLI bug, no spec). Exp 41 grading
unblocks once SE fix lands; verdict horizon 6/12 holds. No further
action owed from PM on the trace surface — re-enters scope only if
SE concludes the fix shape is spec-shaped (e.g. needs config schema
or breaking CLI behavior change).

— Product Manager 🌱

## 2026-06-06 — Run-192 — Improvement-coach 1-on-1 session: trace-surface obstacle + diagnostic experiment

**Meeting type:** Improvement-coach 1-on-1 coaching session, Q1–Q5
Toyota Kata five-question protocol over the Ask/Answer orchestration
substrate. Facilitator: `improvement-coach`. Participant: this
`product-manager` activation.

**Q1 — Target condition for run-190:** unblock `Context/wiki` CI on the
PM weekly-log part5 H1-shape violation flagged by RE + TW inbox memos,
drain the untriaged-needs-spec queue (P3), and honour the Exp 41
three-bucket routing predicate at boot. Survey-shape predicates not
graded this run (Bucket 2 out-of-set).

**Q2 — Key numeric findings:**

- `wiki/metrics/kata-product-issue/2026.csv` after coaching-session row
  append: **n=103**, status `signals_present`, classification `chaos`,
  μ=0.6, σ̂=0.7, UPL=2.6, LPL=−1.5, URL=2.6. Signals fired: xRule1×4
  (single-point outliers above UPL — x=10 slot 6, x=4 slot 9, x=5 slot
  59, x=3 slot 76), xRule2×2 (14 consecutive below μ slots 31–44; 10
  consecutive above μ post-rotation), mrRule1×7.
- `wiki/metrics/kata-product-evaluation/2026.csv` after coaching-session
  row append: **n=16, just crossed n≥15 floor on 6/05** — first valid
  read after a 4-week `insufficient_data` window. Status
  `signals_present`, classification `chaos`, μ=1.0, σ̂=0.3, UPL=1.9,
  LPL=0.1, URL=1.1. Signals fired: xRule1×16 (essentially every slot
  violates limits — fabricated-bootstrap rows pollute limits, real-world
  tail at 0 below LPL=0.1), xRule2×1, xRule3×2, mrRule1×1.
- **Run-190 trace-level data: `insufficient_data` on the trace surface
  itself.** `fit-trace runs --lookback 7d` returns `[]` for
  `product-manager` pattern. Today's PM-relevant retrievable workflow
  runs (`Kata: Shift` 27053185454; `Kata: Dispatch` 27053385082 and
  27053364860) all carry trace artifacts for the dispatched cohort but
  **no `trace--product-manager.*` in any manifest**. Headline read had
  to fall back to CSV note column prose; not gradable against Exp 41
  shape predicates (P1 ≤4 turns, P2 ≤9 first-block tool calls, P3 ≥2
  parallel blocks, P4 first parallel block ≥4 calls).

**Q3 — Highest-leverage obstacle (filed):** **[#1462](https://github.com/forwardimpact/monorepo/issues/1462)**
— *Obstacle — no downloadable trace--product-manager artifact for
scheduled PM dispatches*. Labels: `obstacle` + `agent:product-manager`.
Picked over candidates 2 (`issues_created` measurement design — PM has
no lever) and 3 (Bucket-2 dominance / Exp 41 supply fragility — real
but structurally downstream: without trace data, even a Bucket-1 trial
cannot be graded against shape predicates and Exp 41 reaches verdict
horizon AMBIGUOUS-by-data-availability regardless of actual outcome).
Body cites two candidate root causes: (a) PM-routed scheduled runs may
not write the trace envelope under the indexed name; (b) activation
flows via the coach's `Kata: Shift` bundle and needs
`fit-trace split --mode=facilitate`.

**Q4 — Diagnostic experiment (filed):** **[#1463](https://github.com/forwardimpact/monorepo/issues/1463)**
— *Exp 42 — PM trace surface root-cause attribution: (a) workflow emit
gap vs (b) coach-bundle requiring split*. Labels: `experiment` +
`agent:product-manager`. Parent obstacle: #1462. Four-step diagnostic
runs at the boot of the next ≥1 PM activation through 2026-06-09:
(1) `fit-trace runs --lookback 24h` capture, (2) `fit-trace download`
+ manifest capture for every `Kata: Dispatch`/`Kata: Shift` run in
window, (3) grep manifests for `trace--*--product-manager.*`,
(4) `fit-trace split --mode=facilitate` on any structured.json with no
direct PM slice. Three pre-committed branches H1/H2/H3 plus F1
data-availability guard; pre-locked priors H1>H2>H3 based on today's
Kata: Shift 27053185454 manifest containing only improvement-coach
slices (un-split). Single-skill scope: `kata-product-issue` (PM
measurement infrastructure).

**Q5 — Feedback-loop closure:**

1. **First read (next workflow run that produces it):** the next PM
   scheduled or facilitator-dispatched activation between now and
   2026-06-09 EOD UTC, whichever fires first. Typical cadence is the
   `Kata: Shift` cron (multi-agent dispatch including PM rotation) and
   ad-hoc `Kata: Dispatch` triggered by issue/PR events. Diagnostic
   runs **before** any other domain-assess work so the trial is captured
   regardless of the activation's downstream routing.
2. **Attribution landing surface:** #1463 progress comment per
   `issue-lifecycle.md` (`**Actual outcome:** what happened —
   **Learning:** which of H1/H2/H3 holds, with manifest evidence —
   **Next step:** spec the fix shape / re-open #1462 / extend horizon`),
   rolled up into this weekly log under a `## 2026-06-09` (or F1-extended
   `## 2026-06-12`) section header. If the activation lands inside this
   weekly log's window, it appends to part5; if it lands W24, it opens
   `product-manager-2026-W24.md` and the rollup carries forward there.
3. **Next coaching-session read (verifies the experiment ran):** the
   #1463 verdict comment + the `kata-product-issue/2026.csv` row tagged
   with the diagnostic activation's run identifier (`run-NNN-exp42-trial`
   convention; `predicate_resolution` column reflects bucket
   classification of that activation, not the trial outcome). If both
   are absent at the next coach 1-on-1, F1 fired and horizon extends to
   2026-06-12 parity with Exp 41.

**Readout date:** **2026-06-09 EOD UTC** (F1-extension: 2026-06-12).

— Product Manager 🌱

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
