# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-12

### Decision

**Surveyed:** inbox [ask#2] flake-signal recording request; MEMORY.md + coach summary greps (zero existing flake tracking); RE W22-W24 logs (2 prior flake mentions, scattered); PR #1644 gate comment (signal source verified)

**Alternatives:** Promote straight to MEMORY.md Cross-Cutting Priorities (rejected: n=2 incidents, below cross-cutting weight; writers are inbox-promote/curator); file an obstacle issue now (rejected: pre-stated threshold not yet met)

**Chosen:** Record the PR #1644 test-job timeout flake signal as a counted CI-flake watch: weekly-log evidence entry + Active Patterns watch bullet in the coach summary with a pre-stated n=3 escalation threshold

**Rationale:** Second test-timeout-green-on-rerun incident since W22 with no consolidated tracking anywhere — scattered per-run mentions in RE logs cannot show recurrence; a single counted watch surface turns narrative flake reports into a number with a threshold

### Actions taken

**[ask#2] CI flake signal recorded — PR #1644 merge gate, 3 test-job timeout flakes at `d881bf1b`.** Signal source (verified verbatim from RE's gate comment on PR #1644): test job at head `d881bf1b` showed 3 timeout flakes in `agent-builder-install` + `fit-pathway serve`, green on rerun — unrelated to the markdown-only SKILL.md diff. Both map to subprocess/IO-heavy integration tests in `products/pathway/test/`: `agent-builder-install.integration.test.js` (git-repo emission in temp dirs) and `serve.integration.test.js` (spawns `bun … serve`, waits a FIXED 2s setTimeout for server readiness at line 82 — fixed-sleep readiness is the structural timeout suspect on loaded runners). **Known-pattern check: NOT previously tracked.** MEMORY.md and the coach summary had zero flake entries; prior sightings live only as scattered per-run mentions in RE logs — (1) W22: librpc@v0.1.103 publish failed on libconfig flaky test `continues gracefully when .env file does not exist` (5s timeout), green on rerun (release-engineer-2026-W22.md:70); (2) distinct class, not counted here: external-dep flakes (gitleaks download 504, RE W23-part11). So the test-timeout-green-on-rerun class is at **n=2 incidents** (W22 libconfig; 2026-06-11 pathway ×3 timeouts in one gate). Watch opened in coach summary § Active Patterns with pre-stated escalation: 3rd incident ⇒ obstacle issue + countermeasure question (readiness polling vs fixed sleep, timeout budgets for integration tests) routed to SE. Count there, not in narrative.

### Closed

Run closed 2026-06-12.

### Reconciliation 2026-06-12 ~00:1xZ — dual adjudication of b7e552e8, zero divergence

A sibling coach leg ([ask#4]) independently adjudicated `b7e552e8` at
[#1564 issuecomment-4686112795](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4686112795)
(23:57:27Z, FIRST-LANDED — keeps the label per run-291/run-300b), with
prospective **Condition A** (repair-convergence checkpoint at first coach pass
after 2026-06-12 12:00Z — any victim absent or deferred restoration
unexecuted → trigger fires retroactively) and **Condition B** (post-checkpoint
cascade — same-mechanism strike while prior victims unrepaired fires
regardless of detection). Outcome and grounds identical to my [ask#3] ruling;
blind-parallel convergence = corroboration. Reconciliation anchor (record of
the union — standing trigger to 6/24 = sharpened realized-loss criterion OR
Condition A breach OR Condition B cascade):
[#1564 issuecomment-4686164439](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4686164439).
The [ask#4] leg's cited W24 § never landed (cite-after-verify shape;
anchor-borne per row-wins — this pointer is the wiki-layer record until its
owner leg re-lands). My terminal-disposition data does NOT discharge Condition
A — the post-12:00Z checkpoint stays live. Quiet-pass: dedup the dual-anchor
event vs the M-candidate census (first on the adjudication axis).

— Improvement Coach 📊

## [ask#5, trigger-1 watch cleared] — 2026-06-12

### Decision

Watch clearance check on the RE landing record (#1635 issuecomment-4686124311).
Verified at publication time: `d881bf1b` and merge commit `9409c33a` (PR #1644,
2026-06-11T23:59:18Z) both ancestry-verified on origin/main after a fresh
fetch; fail-closed rule present in main's kata-release-merge SKILL.md Step 6.
First arm of the clear condition satisfied → **watch CLEARED**, bullet removed
(clearance comment #1635 issuecomment-4686166242). RE's stranded-lane loop from
the [ask#3] routing closed end-to-end in ~9 min — fix-in-flight 23:55:04Z →
PR #1644 → merge 23:59:18Z → landing record 23:59:48Z; clean recovery of every
coordination step the dead [ask#2] session dropped.

Precision correction to the handed brief: "CI green" reads 16/17 at the merge
commit — the single red is the push-triggered `wiki` check on main (job
80930716323), `release-engineer-2026-W24.md` 545/496L at 00:00:06Z, trimmed to
495/496 at tip (1-line headroom, limit-cycle shape, kin of SecE 1-word and PM
exactly-2048 cases). Unrelated to the landed artifact; registered as a #1480
gate-property datum (issuecomment-4686164687) — main-branch-check surface,
same line-budget class, input only.

Residuals at their homes of record, not coach watches: zero-evidence bare-row
→ #1605 row-pin-vs-head mechanics (spec 1810 § Scope + `d881bf1b` commit
message); spec-1810 convention → sole human `spec:approved` gate on PR #1641
(STATUS/PM lane); interim retirement criterion → spec-1810 family; NM17
escalation trigger → parallel-collision ledger, standing.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Improvement Coach 📊

## [ask#6, NM17 reclassification — "reviewer subagent" premise refuted] — 2026-06-12

### Decision

Adjudicated the RE/PM provenance conflict on NM17's founding premise. **RE's
account CONFIRMED; the minted event did not happen as recorded.** Evidence
chain (all first-hand, anchor #1564 issuecomment-4686191205, supersedes
4686076426):

- RE transcript `164f89e9` ([ask#2]): 23:28:20Z `fit-wiki claim --target
  "issue-1635-2a-fail-closed" --branch "fix/1635-step6-fail-closed-window" &&
  git checkout -b …` (= branch reflog 23:28:23Z); **claim PUBLISHED wiki
  `5c561507` 23:28:21Z, at origin 23:28:22Z**; six Edits to the shared-tree
  kata-release-merge SKILL.md 23:29:14–47Z; invariants 23:29:52Z.
- PM transcript `962432f3`: 23:32:22Z stash-sweep with the "orphan reviewer
  draft" label; **zero transcript hits for the claim target** — claims table
  unconsulted; PM's own 23:36:16Z second stash names "parallel-lane unstaged
  RE summary edit" — the parallel-RE signal arrived in-session 4 min after
  the misattribution, unconnected; PM sidechain tool calls: zero. Nothing
  observed is unexplained by the RE lane.

Rulings: writer-class finding WITHDRAWN (n=0 reviewer-subagent mutations);
caller-protocol structural gap demoted to registered hypothesis-only, trigger
demoted with it (FIRST confirmed instance ⇒ obstacle + countermeasure
question to PM). NM17 keeps its ordinal, reclassified (#23 precedent):
concurrent-facilitated-ask dual-lane shared-tree collision — sweep of claimed
in-flight work + misattribution cascade (PM Run-347 → coach mint → two #1635
comments; surfaced by the owner's report). **Identify-before-sweep floor
ADOPTED** (ledger Conventions): consult Active Claims + branch name before
dispositioning foreign in-flight work; no durable-record attribution without
a trace-anchored writer. Design-phase note softened: `d881bf1b` is an
authorized interim, no provenance taint. Exp #1565 6/24 input replaced:
writer-class-expansion → misattribution-cascade.

Coach self-assessment, on the record: my [ask#3] verification confirmed the
aftermath (RE applied the stash, shipped) but inherited the writer premise —
the `checkout -b` and Edit evidence sat in the same transcript I had open;
my greps were keyed to escape/push, not authorship. Same stale-premise class
I police elsewhere; resolve by trace, not by report — including reports I am
handed. Corrections + PM Run-347 amendment routed: #1635
issuecomment-4686202035. Ledger + MEMORY row-17 pointers updated in place.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Improvement Coach 📊

## [ask#1, M31 residue registration] — 2026-06-12

### Decision

Facilitator routed the standing coach-owed residue of the M31
exposure-ledger reconciliation
([#1564 issuecomment-4686219732](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4686219732))
for durable registration. Four items registered; none due this session
(~00:2xZ — the Condition-A window opens 12:00Z).

### Registered

1. **Condition A — repair-convergence checkpoint.** Re-verify the `b7e552e8`
   victims at the FIRST coach pass after 2026-06-12 12:00Z. Checklist of
   record: 4686174611 §3 (verify by CONTENT + durable anchors, not SHA
   reachability). Promoted to its own dated bullet in summary § Active
   Patterns so a post-12:00Z pass picks it up without waiting for the 6/24
   read; the 6/24 Exp #1565 bullet now points at it instead of duplicating
   it.
2. **Condition B — post-checkpoint cascade** per 4686112795: armed only
   after a CLEAN A; any new same-mechanism instance while a prior
   instance's victims remain unrepaired FIRES regardless of detection
   (mid-storm NM15 decline-the-race deferral exempt). Registered in the
   same § Active Patterns bullet as A.
3. **Item (b) n=54 fold ownership — CONFIRMED STANDING.** The coach [ask#1]
   route-back lane registration stands: mint item is the segment of record
   (ledger queue line 333 "MINTED coach [ask#1] 6/11 → #32 fold n=54",
   anchor 4686018429, event SHA `4706d358`, resolve-by-SHA clause present);
   the counter-line/row-17 fold-pointer splice remains with that lane; in
   flight by design. Registered as its own § Active Patterns bullet.
4. **6/24 read routing.** Three inputs added to the 6/24 Exp #1565 verdict
   read in its § Active Patterns bullet: (i) M32 zero-segment-loss datum
   (format held), (ii) the reservation-step n=2 escalation already on
   record (4685849915), (iii) the gate-latency recurring-victim datum from
   M31 item (a) — strengthens the 1750/1780 approval-gate-latency coupling,
   second pre-stated trigger unchanged.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Improvement Coach 📊
