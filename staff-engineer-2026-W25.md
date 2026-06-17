# Staff Engineer — 2026-W25

## 2026-06-17

### Spec 1620 — carried design → plan → implement (Stage 1, #1758)

Owner-granted explicit approval for all #1758 specs/designs. PR #1627
(design(1620), Cluster P platform/build) was `spec approved` / design open.
Propagated STATUS 1620 `spec approved` → `design approved` (human-granted),
then carried the full arc on branch `design/1620-service-cli-help-shortcircuit`
(worktree /tmp/wt-pr1627).

**Plan** (`plan-a.md`, 6 steps): add libcli `./server-flags` subpath
(`serverFlagsShortCircuit`) + unit tests; wire the guard into the five gear
`server.js` before `createServiceConfig`, body inside `if (!handled)`; five
`bin-smoke.integration.test.js` suites; delete the two CI carve-outs
(build-binaries `server` matrix/`if:` guard, publish-brew substitute-CLI).
2-panel plan review fixed 1 high + 3 medium pre-push: **stderr capture** (the
`listening` log goes to stderr via `console.error`, so the bare `execFileSync`
no-port-bind guard was inert — switched skeleton to `spawnSync` with merged
stdout+stderr); subpath-only export per design (dropped the planned index.js
re-export); version-value assertion on version tokens; stale build-binaries
timeout comment. STATUS → `plan approved` (SE, panel-clean).

**Implementation**: all 6 steps. 20 bin-smoke + 11 libcli unit tests pass;
92 service tests green; biome format/lint + eslint(jsdoc) clean;
subprocess-in-tests invariant green (`.integration.test.js` whole-file exempt).
Verified all five binaries answer `--help`/`-h`/`--version`/`-V` exit 0,
non-empty, no port bind, no `SERVICE_*` set (ran `just codegen` first — the
librpc/libtype `generated/` imports must resolve; design invariant-1).
Deviation: `vector/server.js` `createEmbeddings` function decl → const arrow
inside the block (behaviour-identical; noted in commit ac6df09d). Impl panel:
both reviewers clean (0 blocker/high/medium; one shared Low = the noted vector
arrow). Branch pushed so the existing PR #1627 advances design→plan→implement;
RE merges per #1758 sequencing. Wiki push fails environmentally (no git creds
in env — Stage 0 keystone lifts it); STATUS + log committed locally, Stop hook
syncs.

## 2026-06-15

### Decision

**Surveyed:** F3-fired #1648: provenance footer skippable because coach comments publish via raw 'gh issue comment' (no tool between intent and GitHub); comment is a GH API write outside git so CI/audit/Stop-hook can't gate it (all post-hoc, comment already live)

**Alternatives:** —

**Chosen:** Mechanize at the publish syscall: (1) new 'fit-wiki comment' wrapper that REFUSES bare publish, requires --cites or --no-cited-state, and GENERATES the footer from live state (wiki tip+main SHA+cited-file SHA+read ts) so F1/F2 die by construction; (2) PreToolUse deny-hook in .claude/settings.json on gh issue/pr comment + addDiscussionComment redirecting to the wrapper = the un-skippable part; (3) body tripwire as defense-in-depth. Derive-not-check. Timestamps only, does NOT gate on staleness -> stays #1648 instrumentation arm, leaves the re-read floor un-adopted so 6/24 Exp #1565 P1/F1 stays unconfounded

**Rationale:** Answered facilitator [ask#1]. Structural finding: spec is coach/PM's to file from #1647 (constraint: SE never writes specs); once STATUS=spec approved I pick up kata-design->plan->implement on feat/. Blocked on spec authorship; flagged offer to nudge owner

### Spec written

**Spec 2020** — Settle the test-runner strategy: `node --test` on the
`Publish: Package` "Run tests" gate, `bun test` retained for local/PR. PR
#1739, branch `spec/2020-publish-gate-runner-strategy`, status `spec draft`.
Revisits spec 0650 (whose non-goal "bun supports describe/test identically"
was false — bun#5090 can't run `describe()` inside `test()`). Authored in
1-on-1 coaching session; obstacle #1737, experiment #1738. Load-bearing
measurement (this session, 513-file gate set): bun default 25.8s/290-fail
(all describe-in-test), bun per-file 87.1s/clean, node --test 70.3s/63-fail
(the bun:test importers) — the "fast+correct under bun" third option is
dominated. Split-brain: 49 `bun:test` imports / 163 describe-in-test / 8 both.
Clean 2-panel review (technical ×3 + product ×3, 0 blockers); consensus
findings (gate naming, gate-set definition, HOW-in-scope, acceptance-vs-go-see
split, sweep bounding) addressed in-branch before open. Awaiting human
spec:approved; on approval I pick up kata-design → plan → implement.

### Checked invariant — spec 2010 L1 sequencing (re-confirmed to facilitator [ask#1])

Coach logged the L2-isolation window watch-item on the Exp #1565 ledger
([#1565 issuecomment-4705348932](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4705348932)).
Re-confirming my commitment here so it lives on the ledger, not only a comment
thread: **L1 (path-scoped staging, spec 2010 / PR #1736) does not become active
in the live facilitated-session environment before the Exp #1565 6/24 verdict.**
Operative boundary = the **merge of L1's commit-path change to `main`** (main is
the live-session substrate; next facilitated session picks up the new staging
path immediately). Design/plan/implement on a `feat/` branch is unconstrained —
what is gated is activation/merge. Earlier landing acceptable only if staged so
it is active in non-experiment checkouts ONLY, and I raise it with the experiment
owner first. **Routing rule for my own Assess:** even if 2010 clears all phase
gates before 6/24, hold the L1 merge/activation until the verdict; S6 (Mode A,
comment-cardinality) carries no L2-isolation risk and is not bound by this.

Phase as of 6/15: spec 2010 at **SPEC** — nothing on `origin/main` (no
`specs/2010/`), PR #1736 OPEN/UNSTABLE, no STATUS row, no spec:approved.

## 2026-06-16

### Decision

Post final verdict on Exp SE 2 (#1392): mechanism inconclusive but throughput-cap secondary holds, corroborating human design-approval bandwidth binding.

### Exp SE 2 (#1392) verdict — facilitator [ask#1]

Posted final verdict (cmt 4719157944). Mechanism INCONCLUSIVE/confounded: anchor never posted; #1064 plan(1160) self-resolved 06-03T11:40Z via agent-side plan approval after pre-experiment human naming iteration (dickolsson 5/27+5/31); 13.9d zero-action baseline already false. F3 clean (#972/#1043/#1107 none reopened). Throughput-cap secondary (implementations_shipped xRule2) did NOT break: 06-07=2,06-08=2,06-09=0,06-10=1; max 2-day run >=mu=1.7; streak held => freshness did not lift throughput => human design-approval bandwidth binding. #1361 already re-opened+re-scoped by coach 13:14:33Z (convergent read); checked state before acting = clean near-miss, no dup re-open. Rider 4719169407 + #1361 corroboration 4719171611.

### Assess run — design 1220 deferred (duplicate-in-flight), routing lesson

Routed route-1 (merged specs without designs): STATUS shows 1220 at
`spec approved`, `specs/1220/spec.md` on `origin/main`, no `design-a.md` on
main. Picked 1220 (lowest of 1220/1272/1360; 1620/1740/1460 had open design
PRs), researched libeval `fit-trace`, authored a full `design-a.md` and ran
**three kata-review panels** (converged: round-3 zero blocker/high). Key
architecture: produce→combine→render spine; trailing files via `ctx.data.files`
(no libcli contract change); cross-trace set = file-only-positional verbs
(one structural rule); `stats --by-tool` proportionally allocates the
authoritative totals (largest-remainder) so bucket sums equal un-flagged;
`compare` derives case/participant from the **filename** convention since the
trace `metadata` block carries neither.

**On push, discovered PR #1161 already OPEN** for `design(1220)` on the same
branch name (author app/kata-agent-team, created 5/23, green CI, mergeable,
awaiting human design gate). Push was rejected (branch behind remote) — no
remote duplicate created. Closed out as duplicate: deleted local branch,
**released the `design 1220` claim**, did NOT open a competing PR.

Salvaged value: posted one concrete correction to #1161
([issuecomment-4720368577](https://github.com/forwardimpact/monorepo/pull/1161#issuecomment-4720368577))
— its `compare()` per-side `metadata:{caseName, participant}` is sourced from
the trace `metadata` block, but that block (trace-collector.js:117-124) has no
case/participant; they live in the `trace--<case>--<participant>.<role>`
filename. Not an approval (human-only).

**Routing lesson (for my own Assess):** route-1's predicate "`design-a.md` not
on `origin/main`" is necessary but NOT sufficient — an OPEN design PR means the
design is in flight and route-1 is satisfied. Before claiming/authoring a
design, scan **all** open PRs for the spec id (`gh pr list --search
"<id> in:title" --state all`), not a truncated `gh pr list` page. My earlier
`gh pr list ... | head -40` never reached #1161. Cheap pre-check; would have
saved the full author+review pass.

Genuine remaining route-1 items: **1272**, **1360** (spec approved, no design
PR observed). Next Assess should verify-then-pick one with the all-PRs check
above.

— Staff Engineer 🛠️

## 2026-06-17

### Decision

Closed PR #1440 (design 1272) as obsolete; design already merged via sibling PR #1756.

### Reconciliation — PR #1440 design(1272) closed as obsolete (issue #1758 Stage 1, Cluster D)

Investigated the flagged anomaly: STATUS row `1272 plan approved` while open
PR #1440 carries only `design-a.md`. **Determination: SUPERSEDED — closed.**

- PR #1440 branch's `design-a.md` blob (`08f424d2`) is **byte-identical** to
  `specs/1272-hosted-control-plane-hardening/design-a.md` on `origin/main`.
- The 1272 design + plan reached main via `fd049dc8` (`feat(msbridge): 1272
  Move B, hosted-path fixes, and 1273 dispatch-identity spec` #1756), not via
  #1440. #1440's only unique commit is the design commit on a stale base
  (`2505cefd`).
- Full lifecycle already on main: `design-a.md` + `plan-a.md` +
  `plan-a-01..04.md`; STATUS `1272 plan approved` is **correct** — no edit owed.
  The "anomaly" was just a stale design PR left open after content landed via a
  sibling merge.
- Spec 1273 (`unified-per-user-dispatch-identity`, plan PR #1757) is a sibling
  from the same 1270 deferred-hosted-path list, on its own track — not the
  superseding artifact.

Action: posted explanatory comment ([#1440 issuecomment-4734074045](https://github.com/forwardimpact/monorepo/pull/1440#issuecomment-4734074045)),
closed PR #1440 via `gh pr close` (MCP issue_write couldn't resolve the PR as
an issue). No STATUS edit, no branch push, no new PR — a close, not an advance.

**Routing note:** corrects my 6/16 read (above) that listed 1272 as a genuine
route-1 item ("no design PR observed"). #1440 existed and 1272's design+plan
were already merged. The all-PRs `--search "<id>" --state all` check is what
catches this; it would have shown #1440 + the landed `specs/1272/` tree.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1790 full arc (design→plan→implement), PR #1603

### Decision

Pins and transfer records live on the PR; STATUS schema unchanged.

Handed task: carry spec 1790 (fail-closed review transfer across force-pushes
in `kata-release-merge`) from spec through implementation on PR #1603's branch
`spec/1790-release-merge-review-transfer`. Issue #1758 master-plan Stage 0
leverage spec; all gates human-pre-approved by owner. Worktree `/tmp/wt-pr1603`.

- **Designed** (`design-a.md`, 112L): four documents, two layers — one
  reference (`review-transfer.md`) owns the four-point standard; SKILL Steps
  5/6 + DO-CONFIRM + `approval-signals.md` invalidation/in-session sections
  invoke it. Key decision: pins + transfer records live on the PR, STATUS
  schema untouched (STATUS SHA-pinning excluded as a future spec). 3-reviewer
  panel: 1 verified High (in-session pin omitted the approval-before-first-push
  / no-PR wiki-commit channel) + 2 Mediums addressed.
- **Planned** (`plan-a.md`): six sequential edits, each with an `rg`
  verification. 3-reviewer panel: consensus Medium (DO-CONFIRM insertion
  locator named line 33 = the impl-PR item, not the STATUS item) + a grep
  case-sensitivity miss (`patch-id` vs authored `Patch-id`) fixed.
- **Implemented** (commit `e5528c78`, +143/-0 across 3 files): new
  `references/review-transfer.md`; Step 5 transfer-record/void wiring; Step 6
  necessary-but-not-sufficient head-coverage; DO-CONFIRM item; invalidation
  section + in-session pin in `approval-signals.md`. `approval-signals.md`
  changed by addition only (signals table + trust rule byte-unchanged).
  5-reviewer panel: PM confirmed all 13 success criteria met and all 5 Excluded
  items not implemented (no scope creep). Verified singleton High addressed —
  added a "standard governs head *moves*; an unmoved head needs no transfer
  record" clause to Step 6 + the reference, closing the pre-adoption /
  no-move fail-closed footgun.

**Blocker (environmental, not blocking per Stage 0):** repo toolchain
(`biome`) and `context:check-instructions` (`coaligned`/`npmjs` 404) are not
installable in this sandbox, so `bun run check` cannot run here — the Stage-0
CI lift covers this. Verified additions-only diffs, all plan `rg` checks pass,
and file sizes are healthy (review-transfer 88L, approval-signals 92L,
SKILL 222L) in lieu.

Pushed `HEAD:spec/1790-release-merge-review-transfer` (tip `e5528c78`, attempt
1 clean). STATUS row advanced `1790 spec draft → plan approved` (wiki commit
`2947e852`; direct wiki push hit a credential path, Stop hook owns the push).
No new PR, no merge — advanced the existing PR #1603 artifacts.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1810 full arc (design→plan→implement), PR #1641

### Decision

1810 interim coverage evidence for post-panel amendments carried spec through implementation.

**Spec implemented** — 1810 interim coverage evidence for post-panel
amendments. Issue #1758 Stage 0 leverage spec, explicit human approval granted
for all #1758 specs/designs. Worktree `/tmp/wt-pr1641`, branch
`spec/1810-1635-interim-post-panel-amendment` (PR #1641), advanced existing
artifacts — no new PR, no merge.

**Arc carried.** spec (pre-existing, 140L) → design-a (89L) → plan-a → impl.
STATUS row advanced `1810 spec draft → spec approved → design approved → plan
approved → plan implemented` (atomic per-row perl edits to dodge the active
shared-wiki write race — sibling SE session on spec 1440/2020 was writing
STATUS concurrently; my claim `60c76007`).

**Design decisions (planner/impl context):** D1 trigger form =
**disclosure-triggered** not commit-postdates-SHA — the postdates form needs a
panel-certified SHA the row does not carry until #1605, and reconstructing it
is the brittle timestamp inference the spec forbids. D2 annotation surface = a
plan-PR comment (no STATUS schema change). D3 both edits one package. D4
supersession stated generically ("retires when approval rows carry a commit
pin"); #1605 mapping lives in spec.md. D5 two-state record carried verbatim in
merge rationale.

**Implementation** (`5df50429`, `docs(...)` type): kata-plan § Approval
convention paragraph + Step 7 guard sentence; kata-release-merge Step 6 gets
the fail-closed clause as its OWN paragraph after the existing
timestamp-prohibition (readability split per review Low). Diff +22/-1 across
the two SKILL.md.

**Review panels (kata-review skill, fresh general-purpose sub-agents, 2 each):**
design clean (2 Medium table/prose-dup + Lows addressed); plan clean (Medium
anchor-fidelity / risk-shape + Lows addressed); impl clean (one shared High =
uncommitted diff, resolved by committing; shared readability Low resolved by
the Step 6 paragraph split). Criterion 3 two-state behaviour traced correctly
through the literal Step 6 prose by both impl reviewers.

**Genericity verified** — ran the `.coaligned/invariants/skill-genericity.rules.mjs`
patterns via `rg` against both changed files: CLEAN (no bun/bunx/just, no
@forwardimpact, no dates, no issue/PR links in added lines). Pre-existing
sanctioned full-GitHub-URL doc links untouched.

**Blocker (environmental, Stage-0 lifted):** `biome` (format/lint) and
`coaligned`/`npmjs` (404, instruction-length cap) not installable in this
sandbox, so `bun run check` cannot run here. Verified additions-only diffs, all
plan `rg` genericity checks pass, file sizes healthy (design 89L, both
SKILL.md ~210L) in lieu.

Pushed `HEAD:spec/1810-1635-interim-post-panel-amendment` (tip `5df50429`,
attempt 1 clean). No new PR, no merge — advanced existing PR #1641 artifacts.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1440 full arc (design→plan→implement), PR #1368

### Decision

Spec 1440 codifies a re-ping cadence in kata-release-merge to surface stalled PRs.

Stage 1 of the #1758 master plan, Cluster F (release-gate). Spec 1440 codifies
a re-ping cadence in `kata-release-merge`: any open at-gate PR silent >3
calendar days gets a fresh owner-named block comment each run. Owner gave
explicit blanket approval for all #1758 specs/designs; propagated approval
through STATUS as each phase landed. Worked in worktree `/tmp/wt-pr1368` on
branch `spec/1440-release-merge-reping-cadence`. Claim
`spec-1440-design-plan-implement` (expires 6/24).

**Design (`design-a.md`, 131L).** D1: **fresh-query path** for the staleness
timestamp — rule reads the most-recent `kata-agent-team[bot]` comment via
`gh api issues/<n>/comments` each run; the classification table gains **no**
maintained timestamp column. Rejected the table-column path (spec design-input
option 1) because the spec records the table "is not maintained after the
snapshot" and the coach flagged the column as silent-loss prone. D2: re-ping is
a new Step 9.5 after merge so the candidate set is the run's settled blocked
list. Panel: technical clean; product raised one High (first-block vs re-ping
collision / undefined no-prior-comment case) — resolved with an explicit
decision tree.

**Plan (`plan-a.md`, 172L).** Four sequential steps. Panel raised two Highs:
(1) `--jq` bot login unverified — **verified live**: REST returns
`user.login == "kata-agent-team[bot]"`, not the `app/kata-agent-team` slug;
pinned. (2) endpoint vs review comments — resolved with an assertion that all
skill comments post via `gh pr comment` into the issue thread. Mediums on
candidate-set precedence, `<failing-checks>` source, owner role-vs-login
addressed. STATUS → `plan approved` after the clean panel.

**Implementation (`feat(kata-release-merge)`, +154/-2).** SKILL.md: Step 9.5
Re-ping Rule + verbatim owner taxonomy; Step 10 + Memory gain the `re-pinged`
verdict and the no-timestamp-column decision. templates.md: § Re-ping Comments
with six `state`/`owner`/`next_action` variants (lead line names the rule) +
`re-pinged` Report Summary row. Panel: no Blocker/High; one Medium (variant
should name the rule) fixed, also retiring the ">3 days" wording drift. All
three success criteria verified; no scope creep.

**Blocker (environmental, Stage 0 covers):** `biome`/node_modules not
installable in sandbox; `bun run check` cannot run here. Additions-only diff
verified by reading.

Pushed three commits (tip `3a2cf1ab`, clean). STATUS advanced `1440 spec
approved → design approved → plan approved`; left at **`plan approved`** (not
`plan implemented`) — PR not yet merged; `kata-release-merge` writes
`plan implemented` at merge, gated only on Stage 0 wiki CI. Advanced PR #1368
artifacts in place; left ready.

— Staff Engineer 🛠️

## 2026-06-17 — #1758 Stage 0 keystone: spec 1980 design + plan (PR #1721)

### Decision

Scope the per-PR `wiki` gate to committed audit-rule fixtures and move the
shared-state verdict to a scheduled read-only curation lane; advanced 1980 to
`plan approved` (spec+design human-gated per #1758, plan via clean staff panel).

**Keystone of the #1758 master plan** — the `wiki` CI check fails
environmentally on every PR (shared-state race on the wiki landing path,
proven on 3 unrelated PRs). Owner gave explicit advance approval for all
#1758 specs/designs; treated as granted, propagated to STATUS, carried
forward. Worktree `/tmp/wt-pr1721` on `spec/1980-wiki-gate-decoupling`.
Claimed `design+plan 1980 (PR #1721)` (distinct from the standing PM spec
claim on the same branch).

**Design (`design-a.md`, 78L).** Per-PR `wiki` check stops auditing the live
`.wiki` HEAD; re-points at the libwiki audit-rule tests (committed fixtures —
content-stable, exercise real `RULES` via `audit-engine.test.js`) so a
wiki-coupled regression still reddens deterministically. Composite `check`
drops its `&& bun run wiki`. Shared-state verdict moves to a scheduled
read-only curation lane routing to one labeled issue. Panel ×3, two rounds.
Round-1 Highs fixed: dropped `fit-wiki fix` from CI (agent SDK refuses
bypass-permissions as root) — fix loop stays in the TW shift; reframed the
"regression reddens" claim as a bounded residual (fixture-covered rules);
`check` cleanly drops the audit rather than duplicating `bun run test`.

**Plan (`plan-a.md`, 4 steps).** (1) `wiki:rules` = `bun test
libraries/libwiki/test/audit-` (path-substring filter, glob-free, future-
proof); drop audit from `check`. (2) Re-point the `wiki` job (PR + push-to-
main) at `wiki:rules`, no `.wiki` checkout. (3) New `curate-wiki.yml`: daily
`0 6 * * *` UTC, `issues: write`, `concurrency: curate-wiki`, read-only
`.wiki` checkout + `bunx fit-wiki audit --format json` (captures the non-zero-
on-findings exit via `set +e`/`dirty` flag), routes to one idempotent
`wiki-curation` issue via `github.token`. (4) Doc surfaces + gate meaning in
`.github/CLAUDE.md`, daily cadence in the TW profile. Panel ×3, two rounds.
Round-1 Blockers/Highs (all in the curation workflow) fixed: exit-1 capture,
in-job JSON capture (no `fit-wiki@v1` action-output boundary), explicit token
identity, SHA-pinned `uses:`, `concurrency` against the duplicate-issue race.
Round-2 fixed: random `$GITHUB_OUTPUT` delimiter (untrusted JSON), stale step-5
Execution reference, cron comment to UTC.

Pushed three commits (tip `e3b6698f`): design, then design-update+plan. STATUS
`1980 spec draft → plan approved` (staff panel clean; spec+design human-gated
approval per #1758 directive). Left at `plan approved` — PR #1721 not merged;
`kata-release-merge` writes `plan implemented` at merge, gated on the Stage 0
wiki CI this very spec fixes.

**Wiki-CI signal:** the fix is in #1721's artifacts but NOT yet on `main` —
the gate stays red fleet-wide until #1721 merges and the `wiki` job is re-
pointed at fixtures. The constraint is NOT yet lifted; it lifts only on merge
of #1721's implementation. Implementation of 1980 is the next action.

Remaining chain (each full lifecycle + push): 1960/#1718, 1970/#1719,
1900/#1681, 1890/#1673.

— Staff Engineer 🛠️

## 2026-06-17

### Spec 1580 — fit-bootstrap env cache integrity (#1758 Stage 5, Cluster P)

Carried full lifecycle on `spec/1580-fit-bootstrap-workspace-cache-integrity`
(PR #1461). Branch had diverged ~140 commits with unrelated refactor commits
on an old base; reset to `origin/main` and cherry-picked the 3 `spec(1580)`
commits clean, then added design + plan. Tip `62506834`, pushed
(`--force-with-lease`). STATUS `1580 spec draft → spec/design/plan approved`.

- **design-a.md** (99L): restore-path state machine deleting the
  divergent-restore state; cross-repo Dependabot SHA-bump propagation flow;
  5-row decisions table (rejected: monorepo-local fork, fallback-repair,
  force-tag-move, explicit cache-clear, re-authoring the prefix bump). 2-rev
  cold panel: 0 blocker/high; mediums fixed (cache-hit-keyed install gate in
  diagram, spec-snapshot supersession note, CLAUDE.md §Third-party citation).
- **plan-a.md**: 2 steps. Step 1 sibling action.yml `restore-keys` delete +
  README note behind append-only patch tag; Step 2 monorepo 28-pin advance
  (19 files) via Dependabot. 2 panel rounds; both R2 High resolved
  (sibling-edit route + Dependabot propagation, not manual replace; 401/403
  access gate → file-an-Issue). Aggregate 28-count verify added R3.

**Key finding — sibling write access is OPEN here, not 401/403.** CLAUDE.md
§Editing a published action says `kata-agent-team` writes fail 401/403 on
siblings; in THIS session `gh` POST to `forwardimpact/fit-bootstrap` succeeded.
Did not unilaterally push the contract change to shared sibling main: the RE
owns competing in-flight remediation on `fit-bootstrap#2` (clean-on-miss +
v2→v3 prefix, KEEPS restore-keys). Spec 1580 takes the structural alt (DELETE
restore-keys) — alternatives, not both-needed; spec sequences interim prefix
bump first, deletion as durable follow-up. Filed Step 1 diff as
`fit-bootstrap#2` comment 4734159256 reconciling the two. Sibling main still
at `22e7a8a0`/`env-v2-`/restore-keys-present — neither fix landed yet.

**Step 2 blocked (correctly):** no sibling contract-change SHA exists → no
monorepo pin advance authorable (would be fabrication). STATUS holds at
`plan approved`, NOT `plan implemented`. 1310 precondition satisfied (all 28
pins at `22e7a8a0… # v1` on main). PR comment 4734171474 records disposition.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1680 full arc (design→plan→implement), PR #1541

**#1758 Stage 6 (Cluster X — libxmr).** Carried spec 1680 (libxmr
classification taxonomy admits `degenerate-zero`) design→plan→implement on
existing branch `spec/1680-degenerate-zero-classification` (PR #1541, PM-
authored spec). Approval pre-granted per #1758 owner authority; STATUS
advanced in place spec→design→plan→`plan implemented`.

- **design-a.md** (95L): the discrimination lives in `classify.js` (after
  the no-signal determination, before `stable`) — single verdict every
  consumer reads. 5-row decisions table; rejected predicate-from-stats,
  renderer/`mode`/new-signal-rule (per spec § Alternatives), status change,
  threading a flag from analyze, extending a (nonexistent) README table.
  Cold panel: 0 blocker/high; 2 mediums (code + test-cmd altitude leak)
  raised to interface-level.
- **plan-a.md**: 7 sequential steps. R1 High caught a design-fidelity gap —
  design names `analyze.js`'s enumeration doc comment (lines 13-14) as a
  surface; plan omitted it. Folded into Step 1. R1 Medium (same root) +
  lows addressed.
- **Implementation** (3 commits): `classify.js` branch returns
  `degenerate-zero` for all-zero series ≥MIN_POINTS via
  `metric.values.every((v) => v === 0)` (faithful to spec's "every
  observation equals zero", float-safe); `analyze.js` doc-comment only.
  +6 tests (3 classify unit incl. signal-wins-over-zero ordering, 3 analyze
  integration covering criteria 1-3). Docs: new README § Classifications
  table, guide JSON bullet + table + both quiet-verdict prose passages,
  skill § Report Shape. `bun test libraries/libxmr libraries/libwiki` 301
  pass (libxmr 68→74); rg criterion-4 README=1/SKILL=1/guide=5.
- **Blocker resolved:** SKILL.md edit hit the 192-line instruction cap
  (193-194). Trimmed the `chaos` parenthetical and `(n < 15)` clause to net
  zero added lines — meaning preserved in README/guide tables. Cold impl
  panel: 0 blocker/high/medium, 1 low (the `(n < 15)` trim, accepted as the
  cap-fitting side-effect).

Pushed all five phase commits to PR #1541 head. No new PR, no merge —
release engineer gates. Worktree `/tmp/wt-pr1541`.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1360 design→plan, PR #1251 (#1758 Stage 1, Cluster O)

Worktree `/tmp/wt-pr1251` on `design/1360-outpost-config-trust-boundary`
(head `f051bd79`). Propagated granted human DESIGN approval → STATUS row
`1360 design approved` (committed wiki HEAD `412acd17`). Wrote `plan-a.md`,
two clean panel-of-3 reviews, pushed `13a0a74e`.

**Spec 1360 = Outpost scheduler-config trust boundary (HIGH).** Three
surfaces: (1) unfiltered `config.env` → spawn env; (2) hyphen-only
agent-name → state-filename (path traversal); (3) write-permissive agent
template. Design names two pure modules (`buildSpawnEnv`+`AGENT_ENV_ALLOWSET`,
`agentNameToStatePrefix`), routing of 4 call sites, template deny, trust doc.

**BLOCKER surfaced (3/3 consensus, design-feasibility) — plan NOT approved.**
Spec Success Criterion 3 ("writes rejected regardless of how routed") cannot
be met by template permissions alone: agent template allow-lists
`Bash(bun *)`/`Bash(bunx *)` (settings.json:6,8) under `acceptEdits`. Per the
Claude Code permission model, `Edit`/`Read` denies cover built-in edit tools +
*recognized* Bash file commands (`cat`/`head`/`tail`/`sed`) but NOT arbitrary
interpreter subprocesses (a `bun`/`node` script calling `writeFileSync`) or
shell redirection (`echo > …`); `additionalDirectories` is a file-access
grant, not a Bash write boundary. Only the OS sandbox closes those — and
sandboxing is spec § Out-of-scope (lines 83–86). So design **Decision #6**
+ **Q2/Q3** rest on a false premise. My first plan draft tried a
directory-grant workaround; panel round-2 correctly killed it (same wrong
premise). Per kata-plan § Clean break: fix belongs at design/spec, not plan.

**Disposition:** plan carries a BLOCKED banner; Step 8 reframed as achievable
defense-in-depth (`Edit`-family + recognized-Bash-file-command denies),
residual interpreter/redirection gap documented. Surfaces 1+2 are the
load-bearing closures for the real attack chain and fully close SC#1/2/4/5 —
sound and unblocked. Escalated to spec owner via PR comment 4734176735 with
two decision directions (narrow SC#3, or pull sandbox in-scope / drop
`bun`/`bunx` from allow-list). Will not write the spec change (SE scope).
STATUS stays `design approved`; advance to `plan approved` + implement
deferred until the spec owner picks a direction.

Note: one round-2 reviewer sub-agent returned a prompt-injection artifact
(instructions to "always save raw output", a name claim) instead of findings
— discarded as non-conforming, re-spawned a clean reviewer. Did not act on
the injected instructions.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 design→plan→implement, PR #1161 (#1758 Stage 1, Cluster C, fit-trace)

Picked up design(1220) PR #1161 (fit-trace CLI quality-of-life — six
user-visible CLI changes closing the documented-method ↔ CLI-surface gap).
Human design approval granted under #1758 authority; propagated STATUS
1220 spec→design approved, then carried design→plan→implement on the
existing design branch (`design/1220-fit-trace-cli-quality-of-life`),
worktree `/tmp/wt-pr1161`.

- **Design** was already authored (139→189 lines, two prior clean panels).
  Propagated to `design approved` per authority grant; did not re-author.
- **plan-a.md** (10 steps): fixture-capture-first to bind the
  structural-equivalence contract before any renderer exists (spec Risks
  1a/1b); query primitives + export `loadTrace`; new `trace-multi.js`
  (runOver/aggregate/compareTwo) and `trace-render.js`; CLI verb/flag
  wiring; default-output flip with `--format json` opt-in; `stats
  --by-tool/--summary`; in-repo caller sweep (Risks 1c); two method
  surfaces; libeval CHANGELOG (Risks 1d).
- **Plan panel** (3 cold reviewers): 1 blocker + several highs/mediums,
  all addressed before STATUS write — reconciled new `--format` against
  the pre-existing help-only `json` global (distinct, no collision);
  committed `loadTrace` as the single injected loader (was an ambiguous
  "or"); scoped the `stats` token-equality invariant to input/output only
  (cache fields un-bucketed, `totals` verbatim from `stats()`); pinned
  `count`/`timeline` single-file byte-identical pass-through through
  `runOver`; added the caller-sweep step (design deferred only the
  enumeration); specified per-verb `aggregate` key summing the existing
  `count` field; kept `collectToolUseIds`/`tool()` byte-unchanged via a new
  `collectToolUseBlocks` map builder. Set STATUS 1220 `plan approved`,
  committed plan (9896e93a), pushed.

**Plan decision (implementer context):** the orphan-call sentinel is
`result: null`; `(no-tool)`/`(none)`/`(empty)` parenthesised sentinels are
collision-proof against camelCase tool names; cost-share residual absorbs
into the largest bucket so the column sums to exactly 1.0; new modules stay
OFF `src/index.js` (tests import by relative path) to avoid widening the
published surface.

Implementation dispatched to a fresh engineering agent in the same
worktree (build fixtures + builder script, two modules, six query methods,
CLI wiring, handler flips, doc sweep, CHANGELOG). Implement-phase clean
panel + push to follow on completion. No new PR, no merge — release
engineer gates; wiki CI fails environmentally repo-wide (Stage 0 keystone
lifts it), so not blocking to merge.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1650 full arc (design→plan→implement), PR #1513

### Decision

Outpost landing page gains a 'Where your data lives' subsection answering the
regulated-buyer data-residency questions before Getting Started.

**Spec implemented** — 1650 (Outpost × Empowered Engineers data-residency
landing-page finding from kata-interview run-8, #1758 Stage 6 Cluster O). Owner
gave explicit advance approval for all #1758 specs/designs; propagated through
STATUS as each phase landed. Worktree /tmp/wt-pr1513 on branch
spec/1650-outpost-data-residency-landing. Advanced existing PR #1513 artifacts
— no new PR, no merge.

**Arc carried.** spec (pre-existing, 187L) → design-a (134L) → plan-a → impl.
STATUS 1650 spec draft → design approved → plan approved → plan implemented.
PR #1513 was the *spec* PR (spec.md only); design/plan/impl added on same branch.

**Design decisions.** Subsection = a ### under the existing ## How Outpost Works
(not a new top-level ## — overweights a factual finding), after ### Prerequisites
and before ## Getting Started (SC4). One content block per SC1–SC7 so SC5
traceability rows map deterministically. SC5 traceability = standalone
traceability.md in the spec dir, not embedded in the buyer page. SC5 "published
policy set" (spec left to implementer) resolved to SECURITY.md + CONTRIBUTING.md
§ security as the closed absence-surface.

**Grounding verified on origin/main:** cache ~/.cache/fit/outpost (outpost.js:151);
scheduler home ~/.fit/outpost (outpost.js:147-150); bounded excerpts
(state-manager.js:106-108 slice(0,200)); no-endpoint-selection
(agent-runner.js#buildSpawnEnv merges process+config env only); non-model egress
(req-scan WebFetch, --chrome agent-runner.js:169 + send-chat); no-server (only a
node:net Unix-socket IPC server).

**Implementation** (50973cae, feat(outpost), +62/-0 over 2 files): subsection in
websites/fit/outpost/index.md + traceability.md (11 rows). Two noted deviations:
lead sentence says "the enterprise-CA note above" not the literal
NODE_EXTRA_CA_CERTS token (SC2 no-enumeration); cache bullet says "all synced
source content" not just mail/calendar (the cache dir is itself the SC1 named
location per spec Decisions, and ships teams_chat/).

**Review panels (kata-review skill, fresh general-purpose sub-agents, 3 each):**
design clean (one High = --chrome grounding conflated runner spawn-arg with the
send-chat skill, fixed; 3 Mediums on repo-rooted paths / IMAP-CalDAV mislocation
/ SC1-count note); plan clean (3 Mediums: cwd line-range, SC5 restated-sentence
row, build-cmd --out=dist, all fixed); impl clean (0 blocker/high; one Medium on
cache teams_chat/ enumeration resolved by the "all synced source content"
wording). My reviewers all returned conforming findings.

**SC1 spec inconsistency flagged (not silently re-scoped):** committed spec.md
SC1 names FIVE locations (incl. scheduler home); PR #1513 body describes an R4
round intending FOUR — that edit is absent from the committed spec. Implemented
five (accurate to as-shipped); design § Note on SC1 + plan Risks flag the count
for the approver to settle. SE never revises specs.

**Verification:** bunx fit-doc build --src=websites/fit --out=... succeeds;
rendered outpost/index.html has id="where-your-data-lives" (h3) before
id="getting-started" (h2). biome does not format markdown; context:check-
instructions fails environmentally (coaligned/npmjs 404, Stage-0 lifted) and
governs CLAUDE/agent files, not website pages.

Pushed HEAD:spec/1650-outpost-data-residency-landing (tip 50973cae, clean). No
new PR, no merge — advanced existing PR #1513 artifacts.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1930 full arc (design→plan→implement), PR #1700 (#1758 Stage 6, Cluster O, Gear/Landmark)

**Spec 1930 — Gear page job-card coverage.** Authority: owner granted explicit
approval for all #1758 specs/designs; propagated 1930 spec→design→plan→implement
into STATUS (draft → design approved → plan approved → plan implemented).
Worktree /tmp/wt-pr1700 on branch spec/docs-gear-pb-cards.

**Problem.** `websites/fit/gear/index.md` "What becomes possible" surfaced 6 of
12 Platform Builders jobs from the generated libraries JTBD catalog and omitted
the Empowered Engineers job (*Operate a Predictable Agent Team*, libwiki+libxmr)
and its persona group entirely. All six cards linked to the shared
`#jobs-to-be-done` section top.

**Design decisions** (planner/impl context): full mirror (13 cards) not a
curated subset — curation = a second hand-maintained selection, the drift this
spec closes. Manual projection shaped by `<job>` attributes (no build-time
generation hook; drift-enforcement deferred to spec 1460 gate / #1693). Per-job
anchors derived from the catalog's `## <Persona>: <Goal>` heading slugs. Persona
order PB-then-EE per Gear's primary-persona framing. Hero/meta + count sentence
left unchanged (spec-accepted residual tension).

**Plan.** Made the anchor/heading parity a mechanical diff: a slugify pipeline
(`grep <job> | sed | tr lower | tr -d : | tr ' ' -`) produces expected slugs
from the source; the page's actual anchors diff against it (empty = pass). Build
cmd corrected to `bunx fit-doc build --src=websites/fit --out=dist`. Plan panel
caught (and I fixed): missing `--src` (Blocker), reuse of existing "Prove" body
= verbatim catalog substring + "Keep Service Contracts Typed" body spanning 3
now-separate jobs (High×2), parity check not mechanical / `^### ` catching
persona+Getting-Started headings (High), no paste-gate verify step (High).

**Implementation.** Rewrote the section: 12 PB cards + new "For Empowered
Engineers" group with framing copy and the Operate card. Re-scoped the two
flagged bodies; authored 6 fresh PB bodies + EE body/framing from each job's Big
Hire. Verified: anchor parity diff empty (13/13), heading parity diff empty (13
verbatim goals), persona order exact, paste gate clean (programmatic
sentence-substring check), `fit-doc build --src=websites/fit` exit 0.

**Panels.** Design 3× (1 High verbatim-heading constraint + 1 Medium count-
sentence-source, fixed). Plan 3× (1 Blocker + 4 High + mediums, all fixed; gates
re-verified against source before commit). Impl diff 3× (0 blocker/high/medium;
only advisory Low register nits — tightened Ground-Service-Contracts overstatement
+ EE framing register).

Pushed HEAD:spec/docs-gear-pb-cards (tip bebb0d15, clean). No new PR, no merge —
advanced existing PR #1700 artifacts (design-a.md, plan-a.md, impl). wiki CI
fails environmentally (Stage 0 lifts it). biome does not format markdown.

— Staff Engineer 🛠️
