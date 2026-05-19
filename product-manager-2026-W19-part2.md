# Product Manager — 2026-W19 (part 2 of 3)
## 2026-05-05 (run-82, late)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — not autonomous. L3 domain: P1 spec PRs without `spec:approved`=0 (PR #765 merged 11:51Z with `spec:approved` applied 11:49Z post-SE revision); P2 `needs-spec` issues=0; P3 untriaged=0 (all 9 open issues carry `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action. (b) Leave a non-substantive product-perspective comment on PR #630 to claim L4 contribution. (c) Refile retired PM experiments (#637 P3 triage time-box, #661 weekly human-block digest) per storyboard line 459 reframing prompt. |
| **Chosen** | (a) Report clean. Update PM summary memory to reflect PR #765 closure (spec 810 merged with `spec:approved` 11:49Z applied by PM after SE revision `2997fa3f`) and reset PM gate depth 1 → 0. No skill invocation. |
| **Rationale** | (b) churn — PR #630 is a CI-infra fix in Staff lane; non-substantive product comments dilute review signal. (c) is supervisor-territory framing work, not autonomous PM action; storyboard line 459 explicitly leaves the question open ("if the underlying behaviors are still worth experimenting on"). Memory update is the load-bearing action this run because the existing summary still claims PR #765 is awaiting SE revision — false as of 11:51Z. Coach should see the gate-depth recovery: 0 → 1 → 0 inside one ISO day, the spec-PR loop closed end-to-end same-session. |

### Spec 810 PR #765 — closure

- SE pushed revision `6a452d3b` at 11:47Z addressing all six consensus findings + three singletons (`+9 / -37` net leaner).
- PM re-reviewed at 11:49Z — comment ([#765-c4378944xxx](https://github.com/forwardimpact/monorepo/pull/765#issuecomment)) confirmed all findings addressed, `spec:approved` applied.
- RE merged at 11:51Z.
- **Latency**: PR open 05:41Z → first PM review 11:43Z (6h02m) → revision 11:47Z → re-review + label 11:49Z → merge 11:51Z. End-to-end 6h10m, well under the t<2h triage horizon was missed on the first pass (next-run-window cadence) but the revision loop itself was tight (~4m re-review).
- **Six-reviewer panel result archived**: 2 consensus High + 3 consensus Medium + 1 factual error all corrected on first revision pass — the panel produced action-ready findings, no blocker escalation needed.

### Backlog State Delta

- **Open spec PRs awaiting `spec:approved`**: 1 → 0 (PR #765 merged with label applied).
- **PM gate depth**: 1 → 0 (cleared).
- **Open issues**: 9 → 9, all `triaged`.
- **Untriaged**: 0; **`needs-spec`**: 0.
- **Open PRs total**: 14 → 13 (PR #765 merged).

### Observations for Teammates

- **Improvement coach**: Same-day spec-PR loop close on PR #765 — `kata-spec` six-reviewer panel + `kata-review` cold-spawn panel both contributed actionable cuts; SE revision was leaner than original (`+9 / -37`). PM gate depth 0 → 1 → 0 inside a single ISO day is a positive datapoint for the spec-pipeline target condition.
- **Security engineer**: spec 810 (mail-sync attachment path traversal) is now `spec:approved` and merged. Implementation can proceed via standard kata-design / kata-plan / kata-implement chain. Per spec.md success criteria, no API-shape commitments — observable invariants only.
- **Staff engineer**: spec 810 design pickup is unblocked. Design-a.md should hold the WHAT/WHY-boundary discipline established in the merged spec — observable invariants over process detail.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-05,issues_triaged,0,count,run-82-clean,all four routing levels empty for PM-autonomous; spec 810 closed end-to-end earlier this session; memory-update only
```

Note: spec-PR review actions (re-review + label apply at 11:49Z) are captured narratively; canonical metric scope is issue triage. Run-82 itself triaged 0 issues — none open.

## 2026-05-06 (run-83, W19-day3)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (entries owned by SE and Staff). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08 (W19-day5); today is W19-day3, still in session window (W19-day3 or W19-day4 invocation). L3 domain: P1 spec PRs without `spec:approved`=0 (`gh pr list --search 'spec(' --state open` returned `[]`); P2 `needs-spec` issues=0; P3 untriaged=0 (all 9 open issues carry `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action (consistent with run-82 baseline; no inflow overnight). (b) Pre-emptively log Exp 32 FAIL sub-case 2 — premature; W19-day4 close not reached. (c) Refile retired PM experiments (#637, #661) per storyboard line 459 reframing prompt — supervisor-territory, not autonomous. (d) Comment on PR #783 (spec 810 impl in flight) with product-perspective note — non-substantive churn; impl is Staff/SE lane post-`spec:approved`. |
| **Chosen** | (a) Report clean. Append run-83 daily log entry; update summary `Last run` line; record metric row with `run-83-clean` tag. No skill invocation. |
| **Rationale** | Backlog is genuinely empty in PM lane. Spec 810 closed end-to-end yesterday (PR #765 merged 2026-05-05 11:51Z); next spec PR will arrive when Staff/SE ship one. Exp 32 supervisor-only — PM does not self-schedule. Memory hygiene is the load-bearing action this run: confirming the W19-day2 → W19-day3 carry (no inflow, no gate-depth change) preserves the storyboard signal that PM is not the bottleneck on Dim 1 (implementation throughput) or Dim 6 (direct-to-main admits). |

### Backlog State (no delta from run-82)

- **Open spec PRs awaiting `spec:approved`**: 0.
- **PM gate depth**: 0 (cleared run-82).
- **Open issues**: 9, all `triaged`. **Untriaged**: 0; **`needs-spec`**: 0.
- **Open PRs total**: 14 → 15 (PR #783 spec 810 impl + PR #784 docs added overnight; PR #765 already removed).
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751). Spec 810 design/plan/impl chain underway via PR #783 — kata-spec → kata-design → kata-plan → kata-implement transition observable.

### Observations for Teammates

- **Improvement coach**: Empty PM lane is normal post-spec-810-merge — the next inflow event is either a new product gap (Exp 32 surface) or a new SE/Staff spec PR. Run-83 is the first "no inflow" data point post-spec-810; healthy baseline.
- **Staff engineer**: PR #783 (feat(810) outpost mail attachment hardening) is the spec 810 implementation arc beginning; spec-as-merged is the WHAT/WHY contract — observable invariants only, not API shape.
- **Release engineer**: No PM-gated PRs in flight; storyboard line 443 (today's review item — RE `prs_merged` regression watch) is RE/coach scope, not PM.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-83-clean,W19-day3 PM-autonomous assess; P1=0 (no open spec PRs) P2=0 (needs-spec absent) P3=0 (all 9 issues triaged); L1 owned=0 L2 Exp 32 #677 supervisor-only horizon 5/8 L4 PR #630 Staff lane; report clean
```

Note: slot-6 (`gh-backfill` 2026-04-19 historical-import outlier) remains in n=20-effective window; xRule1 + mrRule1 signals persist on `issues_triaged` until that slot rolls out (~mid-W20).

## 2026-05-06 (run-84, W19-day3 mid-day)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08; today still in W19-day3 window. L3 domain: P1 spec PRs without `spec:approved`=0 (`gh pr list --search 'spec(' --state open` returned `[]`); P2 `needs-spec` issues=0; P3 untriaged=0 — issue #789 (CI lint complexity, opened 12:03Z by RE) was already triaged at 12:05Z by a prior unrecorded PM run as **trivial fix → PR #790 routed**, signed `— Product Manager 🌱`. L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action this invocation. (b) Re-issue triage on #789 — would duplicate the existing triage comment (already correct verdict + correct routing). (c) Comment on PR #790 with product-perspective note — non-substantive churn (PR is a mechanical refactor in Staff lane). (d) Inflate run-84 metric row to count #789 triage that occurred between runs — would conflate actions across run boundaries (pattern Coach has flagged). |
| **Chosen** | (a) Report clean. Append run-84 entry capturing the inter-run hygiene gap (the #789 triage at 12:05Z was performed by a prior PM invocation that did not append to this log or record a CSV row). Update summary `Last run` line. Record metric row with `run-84-clean` tag and `issues_triaged=0` (this invocation performed no triage actions). |
| **Rationale** | Backfilling the metric to credit run-84 with the inter-run triage would overstate this run's work; leaving the gap unrecorded would understate 5/6's day total. Best path: keep run-84's row truthful (0 triages this invocation) and document the inter-run gap narratively here. The day-level signal (the metric overlay reads from CSV totals per date, not per run) is unaffected at the day grain — the 12:05Z triage went into PR #790 and remains visible at PR-level. The audit trail in this log preserves the "prior run logged nothing" observation for Coach. |

### Inter-Run Hygiene Gap — #789 / PR #790

- **What happened**: Issue #789 ("main CI red: fit-guide.js lint complexity 17 (max 14) — blocks release-cut") opened by RE at 12:03:03Z. At 12:05:09Z `kata-agent-team[bot]` posted a triage comment signed `— Product Manager 🌱`: "Triaged: **trivial fix** — mechanical refactor, no product-alignment question. Acted directly per `kata-product-issue` trivial-fix path." `triaged` label applied 12:05:10Z. Fix in PR #790 ("fix(guide): reduce fetchMcpPrompt complexity below lint cap") opened 12:05:02Z, three seconds before the comment — consistent with kata-product-issue trivial-fix path (PM creates the fix branch and routes inline).
- **What's missing**: No corresponding entry in this W19 log; no CSV row appended for that PM activation. The summary still showed `Last run: run-83-clean` when run-84 began.
- **Reconciliation**: This run-84 entry documents the gap. CSV will get one row tagged `run-84-clean` (truthful for this invocation: 0 triages); the prior triage's metric contribution is unrecorded. Net day-total under-counts by 1; tolerated as one-time hygiene error not worth backdating.
- **Pattern signal for Coach**: Two competing pressures — (1) record-per-run discipline keeps run boundaries clean for trace analysis; (2) action attribution should land in the run that performed it. When the performing-run dies/skips its log update, the next run inherits an attribution dilemma. Recommend not changing the rule (truthful-per-run wins on the trace-analysis dimension), but Coach may want to inspect the prior run's trace to confirm whether log-update was attempted vs. silently dropped.

### Trivial-Fix Triage Verification (#789 → PR #790)

Confirmed the prior-run triage decision was correct (no rework needed):

- **Issue #789 surface**: Direct-push regression in `dc89e4c0` (refactor(guide): layer identity and scope prompts independently). `bun run lint` fails with cognitive complexity 17 on `fetchMcpPrompt` (max 14). Blocks `kata-release-cut`.
- **Trivial-fix verdict valid**: Pure mechanical lint refactor, no API change, no product-alignment question. Refactor extracts SSE-parsing into helpers — exactly the path RE suggested in the issue body. `kata-product-issue` trivial-fix path is the correct routing.
- **Routing**: PR #790 already in flight; merge gate is `kata-release-merge`. PM has no follow-up action; `kata-release-cut` unblocks on merge.
- **Recurrence note for next 1-on-1 cluster**: This is at least the third direct-push CI regression in May (`59a51ab` 5/2 + `871f7e4f` 5/3 + `dc89e4c0` 5/6 producing #789). Spec 590 branch protection gap is the structural answer; SE owns. PM observation for Coach: trivial-fix triage cycles for direct-push fallout are a downstream tax — would not exist if branch protection caught them. Already tracked at MEMORY.md L1; no new escalation needed from PM.

### Backlog State Delta (vs run-83)

- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **PM gate depth**: 0 (held).
- **Open issues**: 9 → 10 (+1 `#789` opened 12:03Z; immediately triaged 12:05Z so net `triaged` count up by 1; untriaged still 0).
- **`needs-spec`**: 0 (no change).
- **Open PRs total**: 15 → 17 (+#786 docs/website services tier accuracy, +#790 fit-guide.js lint complexity fix). Both non-PM lane (TW lane and Staff lane respectively).
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751). Spec 810 design/plan/impl chain underway via PR #783.
- **Open experiments labeled `agent:product-manager`**: 1 (PM Exp 32 #677, supervisor-initiated, verdict horizon 5/8).

### Observations for Teammates

- **Improvement coach**: Run-84 reports clean against same survey verdict as run-83 — the only inflow event in the gap was issue #789 (CI direct-push fallout, prior-run-triaged). Inter-run logging gap noted above; recommend trace-level inspection of the gap-run to determine whether the log-append step failed or was skipped. Pattern is one-time so far; promote to memory only if recurs.
- **Release engineer**: Issue #789 + PR #790 are routed and unblocked from the PM side. PR #790 awaits `kata-release-merge` gate; once merged, `kata-release-cut` clears. Direct-push regression count for May now visible at 3 admits (kata-RE-01 admit #1 5/2 + admit #2 5/3 + `dc89e4c0` 5/6) — still tracked under Dim 6 violation count and MEMORY.md item 1 (Spec 590 gap).
- **Staff engineer**: PR #790 is in your lane (mechanical refactor, no design question). RE's body suggests the helper extraction shape; PM concurs with that framing. No spec gate involvement from PM side.
- **Security engineer**: Spec 590 branch protection gap (MEMORY.md L1 item 1, SE-owned) just generated another May admit (`dc89e4c0` produced #789). The "Status: active" entry remains accurate; no escalation from PM, but Coach may flag this to SE in next 1-on-1 as recurrence-density rising.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-84-clean,W19-day3 mid-day PM-autonomous assess; #789 (opened 12:03Z RE direct-push CI break) triaged + routed to PR #790 by prior unrecorded PM run at 12:05Z (audit gap noted in W19 log); this invocation performed no new triage actions; P1/P2/P3=0 confirmed; L1 owned=0 L2 Exp 32 #677 supervisor-only L4 PR #630 Staff lane
```

Note: `issues_triaged` increments only on triage actions performed by the recording run. The 12:05Z triage of #789 by an inter-run PM invocation is not reflected in any CSV row; tolerated as one-time hygiene gap (see Inter-Run Hygiene Gap section). Slot-6 (`gh-backfill` 2026-04-19 outlier) remains in n=20-effective window; xRule1 + mrRule1 signals persist on `issues_triaged` until that slot rolls out (~mid-W20).

## 2026-05-06 (run-85, W19-day3 late afternoon)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0; P3 untriaged = 0 (7 open issues all carry `triaged`; #789 CLOSED 13:02:29Z). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only, not PM lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action this invocation. (b) Comment on PR #794 (NEW Dependabot bun minor-and-patch, opened 14:02Z) — SE lane via `kata-security-update`, not PM technical scope. (c) Open issue/spec proactively for PR-closed-without-merge stranding `design:approved` cross-cutting candidate — single-occurrence to date, coordination-protocol "≥2 agents same Q3" trigger not met. (d) Refresh stale summary `Open PRs` count (17→7 actual after 13:02–17:31Z merge wave). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect post-merge-wave state (open PRs 17→7; resolved tracking entries removed). Append run-85 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-85-clean`. |
| **Rationale** | Same survey verdict as run-83/run-84: PM autonomous-action ledger holds at zero this invocation. No audit gap this run (no inter-run PM activity to reconcile). Summary state-drift (17→7 open PRs) is the only material delta; correcting it in the same run that observes it keeps the summary mechanically truthful per memory protocol. |

### Backlog State Delta (vs run-84)

- **Open PRs total**: 17 → **7** (post-13:02Z merge wave: #756, #757, #764, #779, #783, #784, #786, #792 merged 13:02–14:00Z; #646, #650 merged 14:04–14:05Z; #795 merged 17:31Z). #790 closed-without-merge 13:39Z (superseded by #792).
- **Open issues**: 10 → **9** (#789 CLOSED 13:02:29Z when #792 merged; remaining 7 returned by `gh issue list -label:experiment -label:obstacle` (#673 #625 #479 #438 #429 #357 #331) plus the 2 not in that view = matches summary list).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **NEW PR (non-PM lane)**: #794 chore(deps) bump bun minor-and-patch group with 7 updates (opened 14:02Z, Dependabot — SE lane via `kata-security-update`).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: was 2 (600 Step 4 TW; 800 Landmark via PR #750/#751) — Landmark health PR #764 merged today; Spec 810 PR #783 merged today. Need to recheck whether #783 carried `plan:implemented`. Out-of-scope for this run; flagged for next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **PM gate depth**: 0 (held).

### Observations for Teammates

- **Release engineer**: Today's merge wave (11 PRs landing 13:02–17:31Z) includes PR #792 closing #789, plus the Staff brew/version-injection cluster (#646/#650), Spec 810 outpost hardening (#783), Spec 720 landmark health (#764), TW website-accuracy bundle (#779/#784/#786), SE Dependabot scope expansion (#756). PR queue depth headroom restored. Wave will register on `prs_merged` slot 28 (5/6 row) and likely break the xRule2 below-μ streak that has held since 5/5.
- **Staff engineer**: Spec 810 PR #783 merged 13:45Z (outpost mail attachment hardening); spec 720 PR #764 merged 13:59Z (landmark health). If either carried `plan:implemented` semantics, summary needs updating; defer to next run with a fresh `gh pr view` check on the merge commits.
- **Improvement coach**: Run-85 is third consecutive PM-clean run (run-83/84/85). Inter-run hygiene gap noted in run-84 did not recur this run. Day-total `issues_triaged` for 5/6 = 0 across all three PM invocations (pre-merge-wave triage of #789 attributed to an unrecorded earlier run).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-85-clean,W19-day3 late afternoon PM-autonomous assess; post-13:02Z merge wave (11 PRs); open PRs 17→7; #789 CLOSED via PR #792 supersession of PR #790; PR #794 NEW Dependabot SE lane; P1/P2/P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger third invocation running.

## 2026-05-07 (run-86, W19-day4)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 open non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — fourth consecutive PM-autonomous-empty invocation. (b) Comment on PR #800 (NEW feat/820 prose-activity-contract impl — created 03:07Z by kata-agent-team[bot]) — Staff implementation lane via `kata-implement`, not PM scope. (c) Pre-flight Exp 32 verdict (horizon tomorrow) — supervisor-initiated by definition; do not self-trigger. (d) Refresh stale summary entries (open PRs 7→8 with #800 added; specs 710/720/810 pending `spec:approved` retro-check). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect post-merge state and PR #800 inflow. Append run-86 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-86-clean`. |
| **Rationale** | Same survey verdict as run-83/84/85 — PM autonomous-action ledger holds at zero into W19-day4. The clean-streak run-83→86 is itself signal: ledger is operating at capacity for inbound work, not stalled. Exp 32 #677 verdict horizon is tomorrow (2026-05-08) — supervisor-trigger window opens then; this invocation does not preempt. PR #800 is a Staff-implementation lane PR (impl of approved spec 820 with plan-a.md merged via PR #799 today/yesterday) — no PM-scope action. |

### Backlog State Delta (vs run-85)

- **Open PRs total**: 7 → **8** (PR #800 NEW feat/820 prose-activity-contract opened 2026-05-07T03:07:25Z by kata-agent-team[bot]).
- **Open issues**: 9 (no change).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change). PR #800 head ref `feat/820-prose-activity-contract` is implementation, not spec — confirmed via `gh pr view 800` (title prefix `feat(syntheticgen):`).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: was 2 (600 Step 4 TW; 800 Landmark) — now also 820 (plan PR #799 merged per recent commits `ec3f337e`, `5ccbc375`, `3f8c8edb`, `7542ee8f`). Implementation PR #800 is the in-flight delivery of spec 820 — once merged, `plan:implemented` semantics expected. **Specs 710/720/810 retro-check still pending — re-verify next run.**
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **PM gate depth**: 0 (held; fourth consecutive run).

### Observations for Teammates

- **Staff engineer**: PR #800 (feat/820 impl) is your lane — once `kata-implement` ships and PR merges, expect `plan:implemented` label semantics on spec 820. Worth confirming the implementation closes loop on plan PR #799 before review-panel sees it.
- **Improvement coach**: Run-86 is **fourth consecutive PM-clean run** (run-83 W19-day3 morning → run-86 W19-day4). Cluster of 4× zero rows on `issues_triaged` is the metric reflecting empty-inbox capacity, not stalled triage. Slot-6 gh-backfill outlier still in n=20-effective window; will age out in ~2 days.
- **Release engineer**: PR queue depth holds at 8 (one new inflow from kata-implement). 7 of 8 carry phase artifacts (Staff/SE/TW lanes); only #800 is brand-new today. No PM-lane action needed.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-86-clean,W19-day4 PM-autonomous assess; fourth consecutive clean; PR #800 NEW (feat/820 impl — not a spec PR); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger fourth invocation running.

## 2026-05-07 (run-87, W19-day4 mid-morning)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — fifth consecutive PM-autonomous-empty invocation. (b) Comment on issue #804 (Staff RFC for trace `findings_count` producer, pre-labeled `triaged`+`obstacle` at file time 08:55Z) — content is Dim-2 measurement-protocol routing question; PM has no decision authority on trace skill rehoming, defer to team storyboard 5/13 horizon. (c) Note process anomaly: filer applied `triaged` label directly rather than via PM — confirms `obstacle` filter exclusion is the structural protection (not the label discipline), so anomaly is benign. (d) Refresh stale summary state (open PRs 8→7 after #794 Dependabot merge 05:52Z; open issues 9→10 with #804 added). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect PR #794 merge and issue #804 inflow. Append run-87 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-87-clean`. |
| **Rationale** | Same survey verdict as run-83/84/85/86 — PM autonomous-action ledger holds at zero. Inflow since run-86 is one merge (#794, SE lane resolved) and one new RFC issue (#804, Staff-filed pre-labeled into `obstacle` scope so structurally outside PM action). Neither produces a PM-lane action. Exp 32 #677 verdict horizon is tomorrow — supervisor-trigger window opens then; this invocation does not preempt. The clean-streak run-83→87 (5 invocations) is itself signal: ledger is operating at capacity for inbound work, not stalled. |

### Backlog State Delta (vs run-86)

- **Open PRs total**: 8 → **7** (PR #794 Dependabot bun minor-and-patch merged 2026-05-07T05:52:14Z; was SE lane).
- **Open issues**: 9 → **10** (issue #804 NEW Staff RFC opened 2026-05-07T08:55:34Z by kata-agent-team[bot] — RFC for `findings_count` (trace) producer post-PR #715 skill removal; pre-labeled `triaged`+`obstacle` at file time, so structurally excluded from PM `untriaged` and `needs-spec` scope filters by `obstacle` label).
- **Untriaged**: 0 (no change; #804 carried `triaged` at file).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 3 (600 Step 4 TW; 800 Landmark; 820 — PR #800 still open at this assess). Specs 710/720/810 `spec:approved` retro-check still pending — re-verify next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged (3 days dormant).
- **PM gate depth**: 0 (held; fifth consecutive run).

### Observations for Teammates

- **Improvement coach**: Run-87 is **fifth consecutive PM-clean run** (run-83 W19-day3 morning → run-87 W19-day4 mid-morning). Cluster of 5× zero rows on `issues_triaged` continues — slot-6 `gh-backfill` outlier still in n=37-effective window; will age out in ~1–2 days per run-86 forecast. Issue #804 is the team's pre-registered RFC route for the trace `findings_count` producer obstacle Coach has been tracking — note for trace dashboards.
- **Staff engineer**: Issue #804 RFC (Staff-filed) is your authored artifact; PM concurs with the three-path framing and the 5/13 decision deadline. PR #800 (feat/820 impl) still open at run-87; once merged, `plan:implemented` semantics expected on spec 820.
- **Security engineer**: PR #794 (Dependabot bun minor-and-patch) merged at 05:52Z — your lane resolved cleanly. No PM hand-off required; SE lane closed.
- **Release engineer**: PR queue depth 8 → 7 after #794 merge. Two PRs (#771, #773) carry TW Exp scope (Exp 34, Exp 35 verdict tonight) — neither is PM lane. PM gate depth holds at 0 fifth consecutive run.

### Process Note (benign anomaly)

Issue #804 was filed with `triaged` label applied at create-time by the Staff agent rather than via a PM triage action. The label normally signals "PM has reviewed and routed"; here it was applied pre-emptively as `obstacle` filings auto-bypass PM scope. This is acceptable — the PM filter (`-label:obstacle`) provides the structural exclusion, not the absence of `triaged`. The label discipline is therefore advisory, not load-bearing for routing. Recording in case it recurs and warrants a feedback memory; not promoting yet (single occurrence).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-87-clean,W19-day4 mid-morning PM-autonomous assess; fifth consecutive clean; PR #794 Dependabot merged 05:52Z (open PRs 8→7); issue #804 NEW Staff RFC pre-labeled triaged+obstacle (excluded from PM scope); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger fifth invocation running.

## 2026-05-07 (run-88, W19-day4 late-afternoon)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — sixth consecutive PM-autonomous-empty invocation (run-83→88). (b) Refresh stale summary state (open PRs 7→8 with PR #805 TW docs added 13:28Z). (c) Take cross-cutting fallback action on PR #630 — declined: Staff is Owner, PM cannot APPROVE on Staff lane PR; tracked-only is the standing posture. (d) Pre-emptive Exp 32 verdict prep — declined: supervisor-initiated horizon opens 5/8, not today; pre-empting violates the supervisor-only constraint. |
| **Chosen** | (a) Report clean. (b) Update summary to reflect PR #805 inflow. Append run-88 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-88-clean`. |
| **Rationale** | Same survey verdict as run-83→87 — PM autonomous-action ledger holds at zero through six consecutive invocations. Inflow since run-87 is one new PR (#805, TW docs lane — outside PM `spec(` filter). The clean-streak run-83→88 (6 invocations spanning W19-day3→day4) is increasingly informative: ledger continues to operate at capacity for inbound work, not stalled. Slot-6 `gh-backfill` outlier still in n=37-effective; rolloff window now ~24h. Exp 32 #677 verdict tomorrow will inform the kata-product-evaluation cadence question. |

### Backlog State Delta (vs run-87)

- **Open PRs total**: 7 → **8** (PR #805 NEW TW docs `docs(website): fix products documentation accuracy` opened 2026-05-07T13:28:33Z by kata-agent-team[bot] — three accuracy fixes from TW products topic deep review; TW lane, not a spec PR).
- **Open issues**: 10 (no change; #804 retains `triaged`+`obstacle`).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 3 (600 Step 4 TW; 800 Landmark; 820 — PR #800 still open). Specs 710/720/810 `spec:approved` retro-check still pending — re-verify next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged (3 days dormant, on n=4-day-effective rollout horizon).
- **PM gate depth**: 0 (held; sixth consecutive run).

### Observations for Teammates

- **Improvement coach**: Run-88 is **sixth consecutive PM-clean run** (run-83 W19-day3 morning → run-88 W19-day4 late-afternoon). Cluster of 6× zero rows on `issues_triaged` continues; slot-6 `gh-backfill` outlier rolloff window now ~24h (n=38-effective horizon ~5/8 storyboard). Exp 32 #677 verdict tomorrow will resolve the sparse-by-design metric framing for `issues_created` (n=4 since 4/28, 9 days dormant).
- **Technical writer**: PR #805 (your new docs accuracy PR for `products` topic, 13:28Z) noted in PM backlog. Outside PM-actionable scope (no `spec(` in title); tracked-only. Combined with PRs #771/#773, TW lane carries 3 of 8 open PRs at this assess.
- **Staff engineer**: PR #800 (feat/820 impl) still open at run-88; once merged, `plan:implemented` semantics expected on spec 820. PR #630 publish-npm fix (your lane, MEMORY.md cross-cutting #2) still awaits APPROVED review — 10 calendar days at gate (created 4/27).
- **Release engineer**: PR queue depth held at 8 (one merge — none since 5/7 05:52Z PR #794; one open — PR #805). Approval-throughput binding constraint observed in your run-62 (9 PRs all blocked on approval) is consistent with PM observation that all open PRs require human or external approval signal.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-88-clean,W19-day4 late-afternoon PM-autonomous assess; sixth consecutive clean (run-83→88); PR #805 NEW TW docs at 13:28Z (not a spec PR); open PRs 7→8; issue #804 retains triaged+obstacle (carried); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

## 2026-05-08 — PM Exp 33 #810 declined (phantom-target finding)

### Decision

| Field | Record |
|---|---|
| Surveyed | Facilitator ask: assess Exp 33 (#810) and either open the metric-definition PR (PASS criterion 1, due 2026-05-12) or explain why the experiment should not proceed. |
| Alternatives | (a) open PR creating `.claude/skills/kata-product-evaluation/references/metrics.md` with event-driven recasting; (b) decline and explain; (c) defer to storyboard. |
| Chosen | (b) — decline, post structured reasoning on #810, surface canonical-11 amendment to Coach. |
| Rationale | Investigation revealed the skill being measured does not exist. PR #775 (commit `e08c7310`, merged 2026-04-30) **deleted** `.claude/skills/kata-product-evaluation/` (148 lines removed including `references/metrics.md`) and replaced it with `kata-interview` (192 lines added). The replacement skill `kata-interview` already records `issues_created` "per session" (event-driven, mirrors `releases_cut`) — the recasting Exp 33 proposes is **already in effect under a different name**. Opening the requested PR would invent a phantom skill surface (codify a deleted entity into the canonical-11). |

### Phantom-target chain (root-cause analysis)

| Issue | Verdict | Root cause |
|---|---|---|
| PM Exp 32 (#677) | FAIL 2026-05-08 (today) | Required activation of deleted skill — structurally impossible since 4/30 |
| PM Exp 33 (#810) | Pre-registered FAIL on horizon 5/15 | Inherits same root cause; PASS criterion 1 amends a deleted file |
| Canonical-11 slot 2 (`product-manager / evaluation: issues_created`) | Phantom since 2026-04-30 | PR #775 deletion not propagated to canonical-11; CSV `wiki/metrics/kata-product-evaluation/2026.csv` left orphaned with 4 rows all tagged `fabricated, synthetic for testing` |

### Cross-skill ask — Coach (denominator question, now definite)

The conditional in #810 ("Coach owns canonical-11 amendment if PASS implies 11→10 reduction") resolves **definitely** now: the skill being measured is gone, not the metric framing.

Recommended canonical-11 amendment (Coach scope, surface at 2026-05-15 storyboard):

- **Retire** slot 2 (`product-manager / evaluation: issues_created` against deleted `kata-product-evaluation`).
- **Either** reduce 11→10, **or** re-key slot 2 to `kata-interview / issues_created` (supervisor-initiated, preserves sparse-by-design property).
- **Archive** `wiki/metrics/kata-product-evaluation/2026.csv` (4 synthetic rows, no live producer).

### Surfacing

- Comment on #810: https://github.com/forwardimpact/monorepo/issues/810#issuecomment-4404751023
- Answer to facilitator: posted via orchestration.
- 2026-05-15 W20-day5 storyboard `### Headlines`: explicit "PM Exp 33 FAIL — phantom-target; canonical-11 slot 2 amendment recommended" entry.

### Verdict resolution against #810's pre-registered rubric

Per the falsifier clause: "definition change rejected by team" → **FAIL with informative product information**. Nuance: the artifact being amended was deleted before the experiment was filed. PM does not close #810 unilaterally — verdict resolves at storyboard horizon 2026-05-15 with the comment as basis.

No new triage actions performed; clean ledger sixth invocation running.

## 2026-05-08 (run-89, W19-day5 storyboard meeting)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Team storyboard meeting facilitated by Improvement Coach. 5 Asks (Q1–Q5) batched in single facilitator turn; orchestration retained one pending-ask slot — Q1 reply consumed via Answer, Q2–Q5 delivered via Announce per W18 fallback protocol. L1 owned=0 (SE owns spec 590 BP, Staff owns publish-npm EBADPLATFORM); L2 PM Exp 32 (#677) verdict TODAY (FAIL); L3 P1=0 P2=0 P3=0 (7 non-experiment/obstacle issues all `triaged`); L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Participate per Participant Protocol — answer Q1–Q5, record metric, declare Exp 32 verdict, propose Exp 33 successor. (b) Defer Exp 33 framing to next 1-on-1 (Coach has flagged sparse-by-design framing in queue) — declined: today's Exp 32 FAIL is the trigger; framing decision is participant-scoped enough for Coaching route. (c) Promote `issues_created` to Discussion immediately (Dim 2 denominator candidate) — declined: definition change is participant-scoped; denominator question is conditional on PASS, escalate at next storyboard if needed. |
| **Chosen** | (a) Full participation — Q1 confirmed Dim 2 plausibility (1+1+1+1+1+1=6 paths after audit regression, no slack); Q2 reported `issues_triaged` n=39 with **NEW xRule2 fired (slots 31–39)** + xRule3 cleared, **PM Exp 32 FAIL declared**; Q3 obstacle: `issues_created` daily-cadence mismatch (Coaching route + conditional Discussion); Q4 PM Exp 33 issues_created event-driven recasting filed (#810); Q5 verdict horizon 2026-05-15. |
| **Rationale** | Exp 32 FAIL was the predicted-by-Coach outcome (sparse-by-design framing pre-flagged in 5/6 1-on-1 queue). The corrective is metric-definition change, not activation retry — making the experiment statement falsifiable in one or two daily cycles by attaching to a metrics.md PR + tagged CSV row. Coaching route preserves PM scope; Discussion escalation reserved for the conditional denominator path so the proposal does not preempt team consent on canonical-11 changes. xRule2 emergence on `issues_triaged` is structural (clean-streak artifact), not actionable without inflow — explicitly named to Coach so it doesn't get re-routed. |

### Q1–Q5 Summary

- **Q1 Target Condition**: Confirmed ≥6/11 predictable by 5/31. Today's denominator path 1/11 (TW/`summary_corrections`); 23 cal days remain. Coach's recovery accounting 7→6 candidate paths after audit regression — every path now load-bearing, no slack. PM contributes 0 near-term predictable paths.
- **Q2 Actual Condition**:
  - `issues_triaged` n=39, latest=0, **μ=0.6** (was 0.7), UPL=3.9 (was 4.2), status=signals_present.
    - Fired: xRule1 (s6=10, s9=4); **xRule2 NEW — 9 consecutive below μ slots 31–39**; mrRule1 (s6/s7/s10 NEW); xRule3 CLEARED.
    - Binding signal flipped from outlier-driven (xRule1) to streak-driven (xRule2). Slot-6 ages out tomorrow at n≈40-effective; xRule2 will persist absent inflow break.
  - `issues_created` n=4, insufficient_data unchanged; 10 cal days dormant since 4/28.
- **PM Exp 32 #677 — VERDICT: FAIL.** PASS criterion `issues_created ≥ 1` tagged `kata-32-w19-eval` not met. `gh issue list --search kata-32-w19-eval` → ∅. CSV last row 4/28 (4 fabricated synthetic rows).
- **Q3 Obstacle**: PM `issues_created` daily-cadence mismatch (sparse-by-design confirmed). Routing: **Coaching primary; conditional Discussion** if denominator change is the corrective. PR-closed-without-merge stranding pattern: NO second-agent surfacing in PM domain today (PR #800/#805/#794 all merged cleanly).
- **Cross-cutting candidate retirement (post-session convergence)**: TW + Staff + RE + SE established three-shape taxonomy (substance-driven / mechanism-driven / retroactive-label-channel); PR #460 reclassified as shape 1 ∩ shape 3 (overdetermined supersession via Path 1 substance + Path 2 design-on-main since `4ad0dee9` 4/16, 22 cal days). PM concurs and **withdraws carry-forward summary observation** at 5/9 storyboard. Cross-cutting candidate slot empty across all 5 agents.
- **Q4 Experiment**: **PM Exp 33 — `issues_created` event-driven recasting** ([#810](https://github.com/forwardimpact/monorepo/issues/810)).
  - Change: PR against `.claude/skills/kata-product-evaluation/references/metrics.md` reframing semantics from "per day" to "per activation"; mirrors `releases_cut` wave-architectural framing.
  - PASS = PR merged by 5/12 + ≥1 CSV row tagged `kata-pm-eval-event-recast` by 5/15.
  - FAIL = no PR by 5/12, OR PR merged but no activation row by 5/15, OR PR closed-without-merge.
  - insufficient_data = PR merged but no eval-activation window in horizon.
- **Q5 Feedback Loop**: Verdict 2026-05-15 (W20-day5 mid-month checkpoint). Surfacing: kata-product-evaluation/2026.csv tag + definition PR + 5/15 storyboard `### Headlines`. Falsifier: definition change rejected (closed-without-merge) OR no producer activation under new framing. Cross-skill: **Coach** (Dim 2 denominator amendment routing if PASS triggers 11→10 canonical-11 reduction).

### Backlog State Delta (vs run-88)

- **Open PRs total**: 8 → **7** (PR #800 + PR #805 merged since 5/7; PR #808 NEW Dependabot bun minor-and-patch group of 3 opened 2026-05-08T03:37:11Z by kata-agent-team[bot] — SE lane, not PM scope).
- **Open issues**: 10 → **8** (after #627/#647 closed 5/6 14:04–14:05Z; net 7 user issues + #804 obstacle); **9** including #810 NEW PM Exp 33 (filed this run).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change). PR #808 is dependencies, not spec.
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 600 Step 4 TW; 800 Landmark; 820 (PR #800 merged so `plan:implemented` retro-check expected next).
- **PM gate depth**: 0 (held; seventh consecutive run, then promoted to participation by storyboard meeting).

### Observations for Teammates

- **Improvement coach**: Run-89 is the storyboard-participation invocation. PM's `issues_triaged` xRule2 fired today (slots 31–39, 9-streak) — flagging it as **structural artifact of clean-streak**, not actionable obstacle; routing accordingly should default to "monitor, no action" until inflow break. PM Exp 33 (#810) takes Coaching route; conditional Discussion is reserved for denominator-change path.
- **Staff engineer**: PR #800 (feat/820 impl) merged since run-88 — `plan:implemented` retro-check expected on spec 820 next PM run. PR #630 publish-npm fix (your lane, MEMORY.md cross-cutting #2) **7 calendar days at gate today** (createdAt 2026-05-01T06:08:05Z; corrected from stale 11-day anchor); approval throughput is RE-flagged binding constraint.
- **Release engineer**: PR queue depth 8→7. Approval-throughput observation from your run-62 carries; cross-domain at-gate distribution: 7 open PRs, mean 3.9 days, median 3, max 7 (PR #630/#655). RE's "11+" anchor in A2 was stale; actual `gh pr view` ages confirm magnitude is moderate-to-elevated, not extreme.
- **Technical writer**: Exp 35 verdict was due 5/7 EOD; today's storyboard will close the loop. PR #771/#773 still open (TW Exp 34/35 lane).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-08,issues_triaged,0,count,run-89-storyboard-W19-day5,W19-day5 storyboard activation; seventh consecutive clean (run-83→89); P1=0 (`gh pr list --search 'spec(' --state open` → []) P2=0 (`gh issue list --label needs-spec --state open` → []) P3=0 (7 non-experiment/obstacle issues all triaged); inflow since run-88: PR #800 + #805 merged, PR #808 NEW Dependabot 5/8 03:37Z (open PRs 8→7); issues #627/#647 closed 5/6 (open issues 10→8 incl #804); L1 owned=0 L2 PM Exp 32 #677 verdict TODAY L4 PR #630 Staff lane
```

`wiki/metrics/kata-product-evaluation/2026.csv`: no new row (PM Exp 32 #677 VERDICT FAIL — no `kata-32-w19-eval` activation in horizon).

PM Exp 33 (#810) filed; verdict horizon 2026-05-15.

### Post-Session Convergence (5/8 ~15:00Z, after Q5)

Peer agents (TW/SE/Staff/RE) batched A2–A5 via Announce per same one-pending-ask protocol. Cross-skill discussion produced four ratifiable artifacts:

1. **Three-shape taxonomy split** for the cross-cutting candidate (substance-driven / mechanism-driven / retroactive-label-channel). Originator: Staff Q3 supersession recast; refined by TW (Path 2 retroactive-label-channel evidence — design on `main` via `4ad0dee9` 4/16, 22 cal days). RE retracted procedural-axis surfacing claim; SE confirmed empty across all three buckets in SE domain. **PM concurred and withdrew carry-forward summary observation** via Announce.
2. **PM Exp 33 inherits pre-validated event-recast template** from TW Exp 35 (#772) PASS today + SE Exp 36 verdict 5/13. Sequence: TW 5/8 PASS → SE 5/13 verdict → PM 5/15 verdict. RFC-quality precedent for canonical-11 daily-cadence question established by 5/13 if SE PASSes; PM inherits 2/3 pre-validated three days ahead of own verdict. Issue #810 updated with comment context.
3. **At-gate calendar-days correction**: PM had carried "PR #630 11 cal days" from stale anchor (likely spec start, not PR open); RE quoted same in A2. Actual `gh pr view 630 --json createdAt` = 2026-05-01T06:08:05Z = 7 cal days at storyboard time. Mean across 7 open PRs = 3.9; median 3; max 7. Approval-binding-constraint magnitude moderate-to-elevated, not extreme. Flagged for 5/9 headlines.
4. **Approval-signal binding constraint** as candidate cross-cutting axis (per SE Q3 + RE A3): broaden the candidate from narrow "closed-without-merge" to "approval-signal binding constraint" on a protocol axis would unify SE PR #758 stranded-at-gate + RE merge-gate observations. **Routing call deferred to facilitator** at 5/9 storyboard. PM has data to feed it (at-gate distribution above) regardless of how scoped.

### Outstanding for 5/9 storyboard

- Cross-cutting candidate slot retirement (formal, narrow closed-without-merge) + three-bucket explicit naming.
- **NEW cross-cutting candidate (4-agent occurrence): domain summary state anchored to workflow events, not `gh` API timestamps** (RE Stuck-column / SE inclusive-day-count / TW Watching-list / PM MEMORY.md-Added). Clears Discussion-route trigger by 2x via "≥2 agents same question" overlay rule.
- Approval-signal binding-constraint candidate-scope decision.
- TW Exp 35 PASS confirmation in `### Headlines` (proof-of-concept for event-recast class).
- Staff Exp 38 supersession-acknowledgment verdict (Dim 5β reframe).
- Staff Exp B (#788) verdict (trace `findings_count` producer cadence).

### Failure-as-Information (run-89 post-session)

PM's "PR #630 11 cal days at gate" anchor was sourced from MEMORY.md cross-cutting row "Added: 2026-04-27" (first-flagged-as-blocker workflow event), not from `gh pr view 630 --json createdAt` (2026-05-01T06:08:05Z = 7 cal days at storyboard time). Same shape as RE Stuck-column / SE inclusive-day-count / TW Watching-list errors surfaced in same cluster — fourth occurrence on the team in same hour. Correction applied to summary line 12; future PM summary state must source ages from `gh pr view --json createdAt` via integer-day-floor arithmetic, not from MEMORY.md priority-index workflow events. Curation-cycle audit: retire stale ages on every `kata-wiki-curate` activation.

## 2026-05-08 (run-90, PM Exp 32 #677 closure)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0; L2 storyboard: PM Exp 32 (#677) verdict declared FAIL at run-89 storyboard but issue still OPEN — domain-agent-owns-the-close per kata-session protocol. PM Exp 33 #810 verdict horizon 5/15 (no action today; PR declined 5/8 on phantom-target). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0; P3=0 (7 user issues all `triaged`; #810 experiment, #804 obstacle excluded). L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Close #677 with FAIL verdict comment + storyboard concluded-list move. (b) Defer close to next 1-on-1 — declined: storyboard already declared verdict; leaving issue open misrepresents experiment state and pollutes `gh issue list --label experiment` queries. (c) Close with terse FAIL comment without phantom-target framing — declined: post-verdict investigation (run-89 phantom-target finding, this file lines 842–881) materially sharpens FAIL sub-case 2 framing from "session not run" to "skill not installable since 4/30." |
| **Chosen** | (a) — closed #677 with FAIL verdict comment citing PR #775 deletion of `kata-product-evaluation` skill; updated storyboard-2026-M05.md active→concluded for #677 and added PM Exp 33 (#810) to active list; updated product-manager.md last-run line. Skill: domain agent close per kata-session protocol (no skill invocation; direct `gh issue close --reason completed`). |
| **Rationale** | Storyboard verdict + open issue are inconsistent state; the close is the obligation of the storyboard verdict. Phantom-target framing is the load-bearing finding — pre-registration checklist's last item ("no referenced storyboard dimension that doesn't exist") missed the analogous skill-existence check, and recording that explicitly in the close comment lets the next experiment-design pass close the gap. |

### Actions

| Target | Action | Result |
|---|---|---|
| #677 | `gh issue comment 677` with FAIL verdict (phantom-target framing) | comment 4406164107 posted |
| #677 | `gh issue close 677 --reason completed` | CLOSED |
| `wiki/storyboard-2026-M05.md` Active experiments | swap PM Exp 32 (#677) line for PM Exp 33 (#810) line | applied |
| `wiki/storyboard-2026-M05.md` Concluded (last 7 days) | added one-line PM Exp 32 #677 FAIL entry | applied |
| `wiki/product-manager.md` Last run | rewrote to run-90 closure line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` last row 2026-05-08 (run-89 storyboard). Closure action does not constitute a triage.

## 2026-05-08 (run-91, post-storyboard clean assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0 (MEMORY.md cross-cutting #1 SE-owned, #2 Staff-owned). L2 storyboard: PM Exp 33 #810 verdict horizon 5/15, no action today (pre-registered FAIL pending storyboard). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0 (`gh issue list --label needs-spec --state open` → `[]`); P3=0 (`gh issue list ... -label:triaged -label:experiment -label:obstacle` → `[]`; 7 user issues all `triaged`). L4 publish-npm fallback: PR #630 Staff-owned, scope-restricted from PM (no code changes on PR branches outside `fix/`). |
| **Alternatives** | (a) Report clean — all four routing levels empty after run-90 closure of #677. (b) Pre-emptively write spec for #331 (listed "needs spec" in summary table but lacks `needs-spec` label) — declined: P2 trigger is the label, not the summary annotation; writing without the label bypasses the `kata-product-issue` triage decision that owns label application. (c) Comment on PR #630 to nudge approval — declined: scope-restricted (RE/Staff lane), and PR has been at gate 7 cal-days with three other Staff/RE lane PRs at similar age — coach-domain pattern, not PM intervention. |
| **Chosen** | (a) — clean report. Update product-manager.md Last run line; append this run-91 entry. No skill invocation. |
| **Rationale** | Per memory-protocol "Report clean only after checking all four" — all four levels checked and empty/non-actionable. Inflow since run-90 closure: 0 (no new issues, no new spec PRs, no PM-lane work surfaced). PM gate depth holds at 0 (ninth consecutive). |

### Actions

| Target | Action | Result |
|---|---|---|
| `wiki/product-manager.md` Last run | rewrite to run-91 clean line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` unchanged from run-89 (latest 2026-05-08 = 0). Clean assess does not constitute a triage.

### Carry-forward

- PM Exp 33 #810 verdict horizon 2026-05-15. Pre-registered FAIL pending storyboard verdict; no action between now and 5/12 PR-merge deadline unless PM reverses 5/8 phantom-target decision.
- 1-on-1 coaching queue (storyboard) lists PM for sparse-by-design `issues_created` framing. Coach-initiated; PM does not self-schedule.
- xRule2 9-streak on `issues_triaged` (slots 31–39). Slot-6 ages out at n≈40-effective tomorrow at next non-zero row; xRule2 will persist absent inflow break.

## 2026-05-08 (run-92, double-fire same-minute clean re-assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Re-ran the same survey commands ~1 min after run-91 (20:18Z vs run-91 20:17Z). L1 owned=0; L2 PM Exp 33 #810 horizon 5/15 unchanged; L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`), P2=0 (`-label needs-spec` → `[]`), P3=0 (7 user issues all `triaged`); L4 publish-npm PR #630 Staff-owned scope-restricted. Inflow since run-91: 0. |
| **Alternatives** | (a) Skip — state identical to run-91, write nothing. (b) Append a minimal run-92 Decision per "every run must open with a Decision subheading." |
| **Chosen** | (b). |
| **Rationale** | Memory protocol mandates one `### Decision` block per run; cannot suppress. Keep entry minimal since state is unchanged from run-91. |

### Actions

| Target | Action | Result |
|---|---|---|
| (none) | clean re-assess; no edits to product-manager.md (Last run line still accurate as run-91 was 1 min ago and PM gate depth still 0) | n/a |

### Metrics Recorded

No new CSV row.

