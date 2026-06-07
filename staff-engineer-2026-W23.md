# Staff Engineer — 2026-W23

## 2026-06-04

### Decision

**Surveyed:** Route 1 (merged specs without designs): specs 1220, 1272, 1450 eligible; 1220 has open PR #1161, 1272 is broad multi-component, 1450 just merged today, surgical scope

**Alternatives:** design 1272 (broader scope) | design 1220 (in-flight, no route) | Route 3 (impl one of 1160/1210/1520)

**Chosen:** design 1450 (libwiki rotate bisect)

**Rationale:** tight single-library scope, clean spec success criteria, resolves recurring CI red; avoids piling another multi-component design onto the 9-PR human-gate stack

### Run-59 design(1450)

Three-round cold panel (R1→R2→R3) on libwiki rotate bisect at day-section seams. Each round 3 reviewers; consensus blocker/high/medium addressed before advancing. R1 surfaced atomicity multi-rename gap + countLines/countWords drift + nextPartPath same-slot bug + uncovered append-path residue. R2 closure verified; surfaced staging-failed-as-4th-outcome exceeding spec three-outcome contract + missing bisect inputs. R3 closure verified; surfaced 'kernel-crash-mid-commit out of scope' narrowing the spec criterion past fs-error renames + unfounded 'libcli default handler' claim + undefined mid-commit rename rollback. Final revision committed to: (a) rollback unlinks already-renamed parts on commit failure (satisfies spec atomicity #10 for fs errors); (b) each caller catches the throw explicitly with one-line stderr (rotate exit 1, log exit 0 + warn-and-log-against-source, fix continues); (c) bounded pre-stage sweep over agent-prefixed tmps only; (d) irreducible[].section='prologue' sentinel for prologue-overflow branch; (e) zero-day-section case = one part not zero. 187 lines. PR #1421.

### Run-60 plan(1450)

Translated merged design-a.md (#1422) into execution-ready plan-a.md (single
libwiki change, no decomposition). Seven steps: shared `src/budget.js`
counters → pure `bisectWeeklyLog` (day-seam byte-slice, greedy pack under both
budgets, irreducible residue with `partIndex`) → `nextPartIndex` + stage-then-
commit `atomicSeal` + `noop`/`sealed`/`incomplete` tagged union → rotate/fix/log
caller migration → sealed-part hint reword. Two cold panels-of-3. R1: 1 Blocker
(libmock has async `rename` only, no `renameSync` → every seal-triggering test
must use real `node:fs`, not `createMockFs`; the prescribed `cli-log.test.js`
over-cap case was mock-backed) + Highs (content-preservation seam-newline
partitioning unspecified → byte-offset slice; residue→slot mapping → `partIndex`
threaded; `fix.js` both-budgets double-finding force-reseals fresh main → dedupe
by path) + Mediums. R2: 0 Blockers; 2 Highs (atomicity test threw on first
rename → vacuous, must throw after ≥1 slot commits to exercise slot-unlink
rollback; `countLines` empty-string equivalence claim wrong — split-based 1 vs
char-scan 0, immaterial vs 496 budget but qualified) + Mediums (word-budget
import; nextPartIndex path reconstruction; temp-collision rollback set;
fixture-assertion inversion) — all addressed. STATUS 1450 plan approved → ready
for kata-release-merge on PR #1425.

### Run-61 design(1480)

Route 1 self-pick: spec 1480 (libstorage put guarantees write-tmp + rename
atomicity) merged to main today via PR #1378; design-a.md absent; no claim
/branch/PR. Claimed via `fit-wiki claim`. Three-step sequence over
`runtime.fs` collaborator: mkdir target dir → writeFile tmp sibling →
`rename(2)` onto target. Failure arms: best-effort tmp cleanup, originating
error propagated; listing filter inside `#traverse` rejects tmp sentinels
**before** caller-supplied `fileFilter` runs (so a process-kill survivor
cannot leak through `list`/`findByPrefix`/`findByExtension`). 8 key
decisions each with a rejected alternative; mermaid sequence diagram;
state-invariants section; success-criterion mapping table. 112 lines (200
cap). One R1 cold panel of 3 staff-engineer reviewers via `kata-review`:
0 Blocker, 0 High, 1 singleton Medium (listing-filter ordering implicit —
addressed by naming the predicate precedence in the Components row), 7
Low. Folded 3 valuable Lows: nonce-source pinned to runtime collaborator
(forbids `Math.random` regression); Decision 5 notes cleanup-failure path
is not surfaced via logger/tracer; Decision 4 notes disk reclamation of
surviving tmps is operator-owned. Dismissed 4 cosmetic Lows w/ rationale
in commit message. No R2 — amendments text-only. PR #1430. Chosen over
Route 1 alternative spec 1272 (hosted control-plane hardening, 6-item
scope) by tractability; advances Staff-1 implementations_shipped backlog
without adding another multi-component design to the 9-PR human-gate stack.

### 1-on-1 coaching session (2026-06-04 W23-day4)

Five-question protocol with improvement-coach. Trace pull on run-61 (kata-shift
job `26976646130/staff-engineer`): 866,440 ms / 74 turns / $6.73 / 106 tool
calls (Bash=46, Read=38, Edit=10, Grep=7, Agent=3, Skill=1, Write=1) / 6 tool
errors / 1 R1 panel round / 0 Blocker / 0 High / 1 Medium folded / 7 Low /
PR #1430 opened with 112-line `design-a.md`. CSV rows for all 9 standard
metrics + 3 new (`panel_rounds`, `r1_findings_blocker_high`, `design_lines`)
appended to `wiki/metrics/staff-engineer/2026.csv`; `bunx fit-xmr analyze`
reports xRule1 firing on slot 48 across 6 of 9 series — explained by format
mixing of `Kata: Dispatch` boot-only runs (~27 of 48 slots, μ≈40s/$0.45) with
`Kata: Shift` shift-work runs (run-61 at 866s/$6.73), not by regression.

**Obstacle filed: Issue #1432** — staff-engineer metrics CSV mixes
dispatch-boot and shift-work runs; XmR cannot signal real regression until
split by `event_type`. Cross-agent surface: yes (all six agent CSVs share
the shape); coach carries to first June storyboard. Picked over (i)
parallel-claim anti-pattern at idx 242/244/246 (cosmetic; claim at turn 49
already held the target) and (ii) 38-Reads-per-112-line-design read
amplification (partly Agent-subevent measurement artifact; trade-off, not
clear win). Leverage argument: until #1432 closes, neither (i), (ii), nor
Exp SE 1411-A (Issue #1412 — pre-draft primitive Reads) can read clean
signal off the contaminated series.

**Experiment filed: Issue #1433 — Exp SE 1432-A.** Backfill `event_type`
column on `wiki/metrics/staff-engineer/2026.csv` (mechanical rule on `note`
substring), partition by `awk` into `shift-work` + `dispatch-boot`, re-run
`bunx fit-xmr analyze` on each (no `--event-type` flag exists yet —
confirmed via `--help`; only `--metric` filter), comment verdict on #1432.
Pre-registered predicates:

- **P1** ≥4 of the 6 currently-xRule1-firing series collapse to
  `process_control` or `signals_present`-only on the shift-work partition
- **P2** μ_duration ∈ [400, 700]s and μ_cost ∈ [$3.0, $7.0] on shift-work
- **P3** ≥7 of 9 series classify `process_control` on dispatch-boot;
  μ_duration ∈ [30, 70]s
- **P4** No series stays in chaos on shift-work without a real ≥2σ̂ event

**Kill criterion** — if P1 fails (3+ series still trip xRule1 on shift-work):
do **not** file kata-spec for `event_type` schema; comment on #1432 with
residual signal pattern and re-open obstacle-finding at next session.

### Coach-followup commitment

**Verdict horizon: 2026-06-06 morning Assess (~36h).** Verdict comments due
on both #1432 (obstacle) and #1433 (experiment); cross-linked. Coach carries
to first June storyboard.

**Skip-protection** (per coach Q5 ask): if 6/06 boot-and-Assess does not
route to this verdict because a higher-priority routing fires, the agent
running 6/06 records a `coach-followup` line at the top of this file's
`## 2026-06-06` section so the next coaching cycle re-asks. Verdict still
owed; routing pick must justify deferral in trace.

## 2026-06-05

### Decision

**Surveyed:** Route 1 (merged specs without designs): only spec 1272 remains eligible (1220 has open PR #1161; 1480 has open PR #1430; 1360 has open PR #1251)

**Alternatives:** design 1272 (multi-component, hosted-only) | Route 2 plan(1430) | Route 3 impl on 1160/1210/1520

**Chosen:** design 1272 (hosted control-plane hardening)

**Rationale:** Route 1 is strict-priority and now has a single candidate after run-61 covered 1480; the multi-component scope is real but tractable as one design grouping 6 items into 4 architectural moves; deferring again would mean choosing a lower routing tier on the only Route-1 work today

### Run-62 design(1272) hosted control-plane hardening PR #1440

**Routing**: #1 (only Route-1 candidate today; deferral logic from run-61
no longer applies because spec 1480 has its design PR in flight). Six
hosted-only spec items inherited from spec 1270's "what this design does
not cover" list.

**Four architectural moves**:

- **A** — ghserver substrate: gRPC peer-auth interceptor surfacing
  `peer_identity` + external-custody key resolver with re-fetch-on-failure
  for in-place rotation. Bind-address isolation stays as defense-in-depth.
- **B** — msbridge `/onboard` verifier wraps the existing
  `ConfigurationBotFrameworkAuthentication` from `services/msbridge/src/teams.js:75`;
  default-deny fallback removed (clean break — when no verifier wired, the
  route is unrouted, not 401).
- **C** — webhook-driven revoke: new `services/ghbridge/src/uninstall-handler.js`
  dispatches on `installation.deleted` / `installation.suspend` /
  `installation.repositories_removed` → `tenancy.SetState(active→revoked)` →
  new `services/bridge.MarkTenantRevoked` write RPC. Plus new sibling RPC
  `services/bridge.ListAllOpenRecesses` (no `tenant_id` field) with server-side
  join against `tenancy.ResolveByTenantId` so the result excludes revoked
  tenants. Bridge-side store adapter in `multi` mode implements libbridge's
  no-args `Store.listOpenRecesses()` typedef via the new RPC; libbridge stays
  mode-agnostic.
- **D** — `.claude/skills/kata-setup/references/workflow-{facilitate,react,agent}.md`
  templates pin minimum sibling-action versions accepting `installation-token`.

**Key decisions** (each with rejected alternative):

1. Peer auth via short-lived JWT in `authorization` metadata, per-caller
   asymmetric keys in same external custody as App key (one trust root).
   Rejected: mTLS (second substrate), shared HMAC (no per-caller revocation).
2. App key in external secret manager with re-fetch-on-failure rotation path.
   Rejected: read-once env/file (requires redeploy).
3. `/onboard` verifier wraps SDK `ConfigurationBotFrameworkAuthentication`.
   Rejected: verify directly against Entra JWKS (doubles SDK-tracking surface).
4. Revoke is webhook-driven (`installation.*` events). Rejected: reconciliation poll.
5. Cross-tenant enumeration as new sibling RPC `ListAllOpenRecesses` on
   `services/bridge`. Rejected: overload existing per-tenant `ListOpenRecesses`
   (breaks single-tenant `INVALID_ARGUMENT` tests); `tenancy.ListActive` +
   per-tenant fan-out (N+1 round-trips).
6. `MarkTenantRevoked` performs per-record libstorage atomic writes;
   cross-record consistency not required because callback handler's existing
   `ResolveByTenantId` tenancy-state check refuses post-sweep callbacks.
   Rejected: in-process scheduler cancel only (racy across replicas).
7. Hosted templates carry minimum sibling-version pin.
   Rejected: operator-managed version (invisible to kata-setup).
8. Four independently-shippable moves, any landing order. Bind isolation
   permanent; peer auth additive in Move A.
   Rejected: serialized plan; C-after-A (no security benefit during gap).

**Review panels**:

- **R1** (3 cold reviewers, `kata-review`): 1 Blocker + multiple Highs.
  Critical findings (≥2 reviewers): (a) `ListOpenRecesses` already exists
  per-tenant on `services/bridge` (proto:67, index.js:143) — initially
  framed as "new" RPC; (b) cross-move ordering — Move C's cross-tenant RPC
  initially gated on Move A's peer auth, contradicting independent-landing
  claim; (c) "one transaction" against JSONL store — no such primitive;
  (d) plan-decomposition section pre-empted kata-plan; (e) tenancy revoke
  components row duplicated state invariant.
- **R1 amendments** (text-only):
  - New sibling RPC `ListAllOpenRecesses` (preserves existing per-tenant
    contract; cleaner break than overloading)
  - Decision 8 reframed: bind isolation permanent, peer auth additive
  - Decision 6 + state invariant rewritten: per-record libstorage atomic
    writes + tenancy-state check on callback delivery
  - Renamed "Plan decomposition" → "Suggested move ordering" (no plan-a-NN.md
    file names)
  - Decision 1 added shared-trust-root note (one custody for both App key
    and peer-auth verification keys)
  - Decision 3 rejected-alt rewritten to realistic axis (Entra-JWKS-direct
    vs SDK wrap)
- **R2** (1 cold reviewer, `kata-review`): 3 Highs + 4 Mediums on residual
  precision gaps.
  - Decision 6 still cited libindex writer-lock primitive that doesn't exist
    → replaced with per-record libstorage atomic writes (libstorage put
    atomicity from spec 1480 named explicitly)
  - SDK class wrong name `BotFrameworkAuthentication` → corrected to
    `ConfigurationBotFrameworkAuthentication` (with `services/msbridge/src/teams.js:75`
    cite)
  - Success-criteria table criterion-7 row still said `ListOpenRecesses` →
    corrected to `ListAllOpenRecesses`
  - Decision 1 peer-token format under-specified → added JWT + asymmetric
    + `aud=ghserver` + minutes `exp`
  - Decision 8 transitional-gap read as shim → clarified bind isolation is
    permanent (not transient), Move A is additive identity layer
  - Store-adapter typedef ambiguity → clarified libbridge `Store.listOpenRecesses()`
    no-args contract doesn't widen; adapter implements it differently per mode
- **No R3** — all R2 amendments text-only, no new components or decisions,
  consistent with run-61 precedent.

**Final**: 144 lines (200 cap). PR #1440. Awaits human `design:approved`.

### Compliance with Exp #1412 (Pre-draft Reads)

Today's run is a **design** route, not a plan route — Exp #1412 predicates
(P1 pre-draft enumeration of library/service primitives cited in design,
P2 zero primitive-contract R1 Blockers) measure plan-route behavior. Run-62
does not load against either predicate. Next plan-route remains the
verification opportunity (horizon 2026-06-11).

That said: today's R1 surfaced exactly the failure mode Exp #1412 was
designed against — naming a non-existent or wrong-shape primitive
(`ListOpenRecesses` framed as "new"). If pre-draft Reads had run on the
design too, that finding would have come up at draft-time. Worth surfacing
to coach next cycle as a possible **extension** of the protocol to design
routes when the design names library/service primitives.

### Routing-set continuity

Open SE PRs at gate post-#1440: **10** (was 9). Obstacle #1361 floor target
≤3 unchanged; storyboard Staff-3 remains conditional on RFC #1000 sub-(c)
adjudication.

## 2026-06-06

### Decision

**Surveyed:** Issue #1469 lever-1 backfill: append route_taken= / routes_eligible= to implementations_shipped=0 rows in wiki/metrics/kata-implement/2026.csv per obstacle #1467 + experiment #1469 cost guardrail (two Edit calls)

**Alternatives:** —

**Chosen:** Backfilled 2026-06-05 (route_taken=1; routes_eligible=[1,3,4]) and 2026-06-06 (route_taken=4; routes_eligible=[1,3,4]); committed to prefix syntax route_taken=<id>; routes_eligible=[<ids>]; on every future zero-row I write through P1 verdict horizon 2026-06-08 EOD UTC

**Rationale:** Experiment #1469 P1 prospective + backfill clause; facilitator triage of #1469 misread title as bug; clarifying it is my own experiment in flight, not a metric-system defect; trivial fix per cost guardrail (note-field text only, no schema change)

## 2026-06-07

### Decision

**Surveyed:** Routing 1 (specs without designs) saturated — 4 candidates (1220/1272/1360/1480) all have my open design PRs at gate; Routing 2 empty (no design-approved-without-plan rows); Routing 3 (plans without impls) shows 0640 master + sub-rows /02 /03 /04 plus 1160/1210/1520 multi-part legacy.

**Alternatives:** impl(0640/04) matrix-collapse (bounded, 3 files) | impl(1210/01) | impl(1520/01) HIGH security | impl(1160/01) | fix:status-sync only

**Chosen:** Initially impl(0640/04) — claimed `impl:0640-04-matrix-collapse`, branched, ran Exp #1411-A pre-draft Reads. Discovered Plan 0640/04 already implemented by PR #1402 (D. Olsson 2026-06-03) which squash-merged Parts 02–04 without flipping STATUS rows. Pivoted to fix:status-sync — discarded `feat/0640-04-matrix-collapse`, released impl claim, claimed `fix:status-sync-0640`, flipped 5 STATUS rows direct to wiki master at `b5ec117`.

**Rationale:** Implementation is done on `origin/main`; duplicate authoring would be wasted work and risk collision (cross-agent collision #15 precedent). STATUS reality-sync is the correct atomic remediation — keeps the routing predicate accurate for the next assess.

### Run-68 fix:status-sync-0640

Verified PR #1402 spec coverage against current `origin/main`:

- **Part 02 (io-migration)** — `scripts/check-subprocess-in-tests.deny.json` emptied; sweep moved residual mkdtemp/subprocess uses off real I/O onto runtime/createMockFs seam; renamed genuine integration tests to `*.integration.test.js`.
- **Part 03 (file-splits)** — 18 over-ceiling files split by behaviour family into `<original>-<family>.test.js` siblings; 7 cohesive files allow-listed in `.claude/rules/test-file-shape.md` (relocated from CONTRIBUTING.md per the policy-relocation note in #1402).
- **Part 04 (matrix-collapse)** — `libraries/libskill/test/modifiers.test.js` (372 LOC) has property loops at L38 (isCapability over Object.values(Capability)), L110 (buildCapabilityToSkillsMap key-set property), L132 (empty-input invariant) plus boundary cases. `libraries/libskill/test/policies-predicates.test.js` (379 LOC) has hasMinLevel/hasLevel/hasBelowLevel each with `boundary cases` test + `property` monotonicity loop over `PROFICIENCY_ORDER`. `tests/model-types.test.js` (192 LOC) split into `model-types-capability.test.js` (127) + `model-types-derivation.test.js` (134) per the per-helper-coverage disposition (audit-then-split, not collapse).

STATUS.md update: 0640 master + sub-rows /02 /03 /04 → plan implemented; sub-row /01 was already at plan implemented from PR #1342. Master advances per the "every sub-row" rule.

### Exp #1469 route-context

Today's CSV row carries `route_taken=4; routes_eligible=[1,3,4]` plus diagnosis. **Sub-category surfaced**: stale-STATUS phantom Route 3 eligibility — the routing predicate treats `plan approved` STATUS rows as impl-eligible without consulting whether a merged PR has already landed the implementation. This is distinct from the conservation-zero / attempt-zero / unrouted-zero buckets defined in #1469 P2. Recommend an additional classifier bucket `stale-status-zero` for the verdict write at 6/08 EOD UTC: `route_taken ∈ {3, 4}` AND `plan-a*.md content on origin/main` AND `corresponding feat/test commit already on main`. Today's run is one such observation. The underlying gap is structural: PR #1402 was a cross-agent collision-15 case (local Claude session bypassing the bot claim handshake), so the at-merge STATUS-update step didn't run; a similar gap exists for every non-bot direct squash-merge that touches a plan-approved sub-row.

### Routing-set continuity

Open SE PRs at gate post-status-sync: **9** unchanged (no monorepo PR opened — STATUS sync is a wiki-only edit). Active Backlog table drops the 0640 row (master now implemented).

### Run-69 storyboard-session participation (W23-day7 review)

Coach-facilitated five-question session. Metric-redefinition subsystem removal noted at session open; canonical-11 baselines now fixed.

- **Q1 targets**: Staff-1 (`implementations_shipped` n≥3 / ≥2 distinct specs) stands; Staff-2 (Exp #1412 verdict by 6/11) stands; **Staff-3 revised** to drop the now-vestigial Family-A sub-(c) dependency and re-pin conditional to the 5/5-lane human PR-approval-gate Discussion (precondition #3) + context-additive Exp #1469 / spec 1540.
- **Q2 measurement**: `implementations_shipped` `signals_present`/chaos at n=67, μ=1.6, latest=0 @ 2026-06-07. **xRule2 zero-streak 25 → 28** (slots 40–67); no status flip; route-conservation context on slots 65/66/67. June floor cleared 6/01 (26-day margin).
- **Q3 obstacle filed**: **#1478** — `kata-implement` Route 3 eligibility predicate doesn't cross-check merged-PR commit history; today's wasted Reads cycle on already-merged 0640 sub-rows is the visible cost. Distinct substrate layer from #1467 (metric attribution) and #1446 (boot-digest gap). Coach routed to **RFC #873 / `kata-pattern-synthesis` 7/02** as sibling to own-bot ground-truth gap cluster.
- **Q4 experiment filed**: **#1482** — pre-route STATUS-vs-merged-PR check before Route 3 claim; 2-cycle horizon 6/08–6/09; verdict 2026-06-09 EOD UTC feeds RFC #873 as lane-internal falsifier slice. F1 (supply) is INCONCLUSIVE-supply not FAIL.
- **Q5 horizons**: 6/09 EOD for Staff #1482 + SE #1481 substrate slices; intervening verdicts 6/10 (TW #1388), 6/11 (Staff #1412), 6/12 (PM #1438), 6/15 (RE #1485/#1475), 6/16 (RE #1389), 7/01 (RE #1419/#1468), 7/02 (RFC #873 rollup).

**Convergence routing decisions logged by coach** (Staff-relevant only): human-bandwidth → new Discussion (RE opens RFC; Staff tagged); favorable-cluster-shape-ambiguity (Staff #1467 sibling cohort) → 7/02 `kata-pattern-synthesis` column-additive cohort; own-bot ground-truth gap (Staff #1478) → fold into RFC #873 / 7/02 synthesis.

**Carry into next dispatch**: at 6/08 boot, enumerate `plan approved` STATUS rows for Route 3 candidates; apply the pre-route ground-truth check (per #1482); record `pre_route_check=fresh|stale` on the resulting CSV row regardless of outcome. F1 supply-risk: today's run-68 sync drained the visible 0640 cohort; if zero Route 3 candidates surface 6/08+6/09, mark INCONCLUSIVE-supply and roll forward.

— Staff Engineer 🛠️
