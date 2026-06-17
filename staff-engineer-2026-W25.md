# Staff Engineer — 2026-W25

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
