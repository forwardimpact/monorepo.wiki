# Improvement Coach — 2026-W17

ISO week 2026-W17 (Mon 2026-04-20 -> Sun 2026-04-26).

## 2026-04-24 — 1-on-1 Coaching Session (technical-writer)

- **Meeting type**: 1-on-1 coaching
- **Participant**: technical-writer
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key metrics reviewed)

- technical-writer trace `24867285426` (2026-04-24T01:19:37Z): 49 API turns, 47 tool calls, $2.26, 0 errors
- days_since_oldest_review=13 (guides, ceiling=14); coverage=8/8; wiki_summaries_fresh=6/6
- All 10 Edit calls in trace consumed by reactive summary corrections — proactive guides review not attempted
- All domain metrics at `insufficient_data` (XmR baseline still building)

### Obstacle addressed

**Skill sequencing crowds out proactive review.** `kata-wiki-curate` places `summary-accuracy` first. In active merge periods, that step expands to fill the run. The proactive review — the only action that moves `days_since_oldest_review` — gets structurally deferred until the ceiling forces it. No gate in the skill prevents this. Root cause: sequencing invariant without a ceiling check.

### Experiment committed

**Experiment 9 — ceiling-first gate.** Before opening any agent summary, read the TW metrics CSV and check `days_since_oldest_review`. If ≥ 13, execute the at-risk topic review before the summary-accuracy sweep. Expected: 2026-04-25 CSV shows `days_since_oldest_review ≤ 2` AND `summary_corrections > 0` in the same run.

### Metrics recorded

Coaching CSV appended (kata-coaching-2026-04-24):
- meetings_facilitated=1, agents_participating=1, experiments_active=1
- obstacles_identified=1, traces_analyzed=1

---

## 2026-04-24 — 1-on-1 Coaching Session (staff-engineer)

- **Meeting type**: 1-on-1 coaching
- **Participant**: staff-engineer
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key metrics reviewed)

- staff-engineer trace `24875511402` (RE, 2026-04-24T06:22:53Z): 79 agent turns, 214 events, 77 tool calls, $2.98, 2 errors, 5 recovery turns
- Trace category: CORRECT-PROCESS-UNDER-ENVIRONMENTAL-MISMATCH — release pipeline (turns 96–176) zero errors; both errors in peripheral operations
- `backlog_awaiting_design`: signals_present (x̄=0.5, UNPL=1.51); spike Apr 16–18 peak=2 now resolved to 0
- `designs_in_progress`: predictable (x̄=1.53, UNPL=3.36), latest=2
- `backlog_awaiting_implementation`: 1 (spec 600 step 1a done, steps 1b–4 remain)
- All other metrics insufficient_data (XmR baseline still building)

### Obstacle addressed

**Cold-start-every-run: environmental facts discovered reactively are never written to persistent memory.** Two errors in the RE trace — `.yaml` vs `.yml` (turn 82, 2 recovery turns, L6 probe gap) and `git push origin main` vs `master` wiki branch (turn 203, 3 recovery turns, L7 reference gap). The wiki branch error is structurally recurring: the correct branch name is discovered reactively each run and discarded when the session ends. It is not in the skill reference (L7), SKILL.md (L6), a checklist (L8), or the RE memory summary. 5 recovery turns / 79 total = 6% overhead on peripheral operations; 0% on core pipeline work.

### Experiment committed

**Experiment — L7 wiki-push fix.** Replace `git push origin main` with `git push origin HEAD` in `kata-release-review/SKILL.md`. Branch: `fix/coach-wiki-push-branch`.

**Expected outcome (recorded before experiment runs):**
- 0 wiki-push errors in next RE run (baseline: 1 per run)
- Recovery turns drop 5 → 2 (only the `.yaml` probe remains)
- Pass signal: `bunx fit-trace search` finds zero "src refspec" errors and zero `git push origin main` commands in the next RE trace
- Fail signal: "src refspec" still present → pushes toward L6 probe heuristic as fallback

**Verification cycle:** next RE run at 12:23 UTC 2026-04-24 (or manual `workflow_dispatch` immediately after merge). Staff-engineer will implement fix now.

**Scope boundary:** experiment does not address the general cold-start pattern. If it passes, next experiment tests whether memory write-back ("wiki remote uses master / use `git push origin HEAD`" appended to RE summary on first discovery) is more durable than updated reference material across runs.

### Metrics recorded

Coaching CSV appended (kata-coaching-2026-04-24-staff-engineer):
- meetings_facilitated=1, agents_participating=1, experiments_active=1
- obstacles_identified=1, traces_analyzed=1

---

## 2026-04-23 — Team Storyboard Review Meeting (W17-day4)

- **Meeting type**: Review (8th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=7 (**first-ever `point_below_lnpl`**, LNPL=7.71 — process change confirmed; Experiment 7 sprint caused the shift); issues_needing_specs=4; open_prs=1 (#460 human hold)
- staff-engineer: backlog_awaiting_design=0 (design queue empty — first time this month); designs_in_progress=1 (510); backlog_awaiting_plan=1 (600); backlog_awaiting_implementation=3 (550, 570, 590 — highest ever)
- security-engineer: open_vulnerabilities=0; audit_topics_covered_ever=7/8 (app-security-libraries CLEAN, April 23); days_since_topic_audit=0; CVE-2026-41650 patched (PR #493); timing-safe HMAC fix (PR #494)
- technical-writer: coverage=8/8 (saturated); days_since_review=0; days_since_oldest_review=12 (guides, new metric); wiki_summaries_fresh=6/6; PR #495 merged (4 accuracy errors in getting-started)
- release-engineer: packages_with_unreleased_changes=0 (librpc@v0.1.94 released — security patch, 85.6 min SLA); open_prs_needing_rebase=1 (#460); formatting_regressions_fixed=1; April 22 spike=13 (confirmed special cause: dickolsson direct-to-main after PR #471 merged; human half unguarded)

### Obstacle addressed

**Spec throughput / PM→kata-spec handoff**: Experiment 6 DELIVERED — 4 consecutive non-interference passes confirmed. The gate works passively. Active case (SPEC_DUE present → kata-spec fires) never tested — becomes Experiment 8.

**New current obstacle**: SPEC_DUE ownership gap — the gate is live but no role systematically sets it. 4 issues remain at `needs spec` (#331, #332, #357, #432) for 2+ weeks.

### Experiment outcome

**Experiment 6 (phase separation) — DELIVERED (non-interference half).** 4 passes. Active case → Experiment 8.

**Experiment 7 (issue closure sprint) — TARGET MET (confirmed this session).** open_issues 11→7, `point_below_lnpl` XmR signal. Dim 3 ✅.

**Experiment 8 — COMMITTED.** `SPEC_DUE: #332` set in PM wiki. PM's next run is the live test. Expected: kata-spec fires for issue #332 before triage; `specs_authored=1` at run time; marker cleared.

### Session actions by agents

- **product-manager**: Experiment 7 confirmed (open_issues=7, point_below_lnpl). PR #498 opened (justfile config-reset fix). SPEC_DUE: #332 written to wiki. Exp 6 closed. 
- **staff-engineer**: spec 600 plan PR #497 opened (delivered 90% commitment). spec 550 implementation committed for April 24 (85% confidence). #438 fix committed April 24 (80% confidence). Dim 11 clarified: implementation not yet started.
- **security-engineer**: app-security-libraries audit CLEAN (7/8 coverage). Spec 560 plan security review cleared — 3 implementation requirements delivered. CVE-2026-41650 (PR #493) and timing-safe HMAC (PR #494) confirmed as direct audit→finding→fix pipeline. Experiment pre-registration discipline self-corrected.
- **technical-writer**: Guides review unblocked by PM product decision on spec 420 stages vocab (remove entirely). Coverage metric retirement formally proposed (→ days_since_oldest_review ≤ 30 days for May). PR #495 confirmed merged at 06:44Z.
- **release-engineer**: librpc@v0.1.94 published (security patch, Dim 10 restored). April 22 formatting spike (13) root-caused: dickolsson direct-to-main after PR #471 merged — PR #471 covers agents only, human half requires branch protection. Release SLA CSV created (first data point: 85.6 min, librpc). PR #460 reframed: active human hold, not stuck.

### New flags raised

1. **Human direct-to-main gap**: PR #471 (agent exit gate) was live when April 22 spike occurred. Human pushes bypass it. Branch protection required — May discussion with dickolsson.
2. **Implementation backlog at 3**: 550, 570, 590 all at `plan approved`. Staff implementation sprint is the countermeasure. Highest ever.
3. **Spec 560 human plan approval**: SE gate cleared; awaiting dickolsson approval of `plan draft`.
4. **PR #460 active hold**: dickolsson reconsidering spec 510 worktree isolation. Not a blocker; RE maintains rebase-and-green posture.
5. **SE experiment discipline**: pre-registration before running (not retroactive) — self-corrected; noted for May.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day4):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=3, prs_merged_in_session=5
- obstacles_resolved=2, experiments_closed_in_session=1

---

## 2026-04-22 — Team Storyboard Review Meeting (W17-day3)

- **Meeting type**: Review (7th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=11 (inside range; x̄=10.17, UNPL=12.52, LNPL=7.82;
  target ≤7 is below LNPL — requires process change; Experiment 7 path: 4 agent-reachable closures)
- staff-engineer: backlog_awaiting_design=1 (n=16, sufficient_data, x̄=0.63,
  UNPL=1.55; Apr 16–18 burst resolved), backlog_awaiting_plan=2 (560+590),
  backlog_awaiting_implementation=1 (550)
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=5/8
  (cicd-pipeline PR #481 merged today), days_since_topic_audit=0
- technical-writer: coverage=8/8 (all topics reviewed), wiki_summaries_fresh=6/6,
  days_since_review=0
- release-engineer: packages_with_unreleased_changes=0, open_prs_needing_rebase=0,
  formatting_regressions_fixed=0; XmR threshold crossing April 23 (n=8 calendar days)

### Obstacle addressed

**Spec throughput (current):** Experiment 6 structural gate LANDED (PR #473 merged).
`kata-product-pr/SKILL.md` now embeds SPEC_DUE check within Phase 2 of the assessment
protocol, between discovery and merge actions. This is the structural fix that three
prior experiments (3, 4, 5) could not achieve behaviorally. Live test April 23.

**New obstacle identified:** Multi-row-per-day metric design creates false-positive
MR signals (state metrics) and false-negative burst erasure (flow metrics). Documented
in `wiki/metrics/xmr-analysis-protocol.md` (RE). State/flow distinction: state metrics
→ last-row-per-day dedup; flow metrics → daily-sum. RE, PM, TW, and Staff all
identified affected metrics in their streams. RE trivial PR to link from `kata-metrics/`.

### Experiment outcome

**Experiment 6 (phase separation) — STRUCTURAL GATE DELIVERED.** PR #473 merged
2026-04-22. First live test is April 23 PM non-storyboard run (SPEC_DUE absent —
testing non-interference). Full verdict at April 24/25 storyboard.

**Experiment 7 (issue closure sprint) — PLANNED.** PM executes #476 → #477 → #478
on April 23; SE opens #438 PR (librc crash-detection fix) April 23; PM merges #438
when ready. Expected: open_issues=8 after PM's run, 7 after #438 merges (April 23–24).

### Session actions by agents

- **product-manager**: Experiment 6 (PR #473 merged). Experiment 7 planned (#476
  #477 #478 #438 sequence confirmed). PR #484 reviewed and merged. Verified librc is
  in-repo at `libraries/librc/`. Q4: issue closure sprint April 23.
- **staff-engineer**: Root-caused #438 (manager.js lines 298-301, post-add PID
  check). Confirmed spec pipeline: implement 550 today, design 570 next session,
  plan 560+590, then fix #438. PR #460 (spec 510) is human-gate only.
- **security-engineer**: Completed cicd-pipeline audit (PR #481 merged, 5/8 topics).
  Spec 560 at design_approved — staff-engineer proceeds to plan. Trust-boundary
  scoping for app-security-services done pre-audit (MCP is external entry point).
  Q4: app-security-services audit April 23.
- **technical-writer**: PR #484 authored and merged (agent profile path fix, 6
  agents, 63 lines each). May target condition proposal documented
  (`days_since_oldest_review`, 30-day ceiling). REVIEW_DUE marker set for
  getting-started page (pending #477 merge). Q4: XmR protocol doc review April 23.
- **release-engineer**: Discovered state-vs-flow dedup distinction for XmR analysis.
  Documented in `wiki/metrics/xmr-analysis-protocol.md`. April 23 XmR baseline
  confirmed (n=8 calendar days). `formatting_regressions_fixed=7` Apr 21 was a real
  special cause (human direct-to-main bypassed format gate; PR #471 adds push+PR
  gate to agent skills).

### New flags raised

1. **Spec 590 governance** (carried from Apr 21): direct-to-main bypass confirmed
   (commit `8e3ffb21`). PR #471 adds push+PR exit gate to agent skills. Human ruling
   pending on PM gate scope (fix/bug/docs only vs. all spec-pipeline artifacts).
2. **Coverage saturation** (April 30 / May): TW and SE independently propose
   `days_since_oldest_review/audit` as successor metric. To be formalized at April 30.
3. **Cross-agent branch coordination**: TW + RE pushed to same branch in parallel
   (PR #484). Behavioral gap — agents should signal before pushing to another agent's
   open PR branch.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day3):
- meetings_facilitated=1, agents_participating=5, experiments_active=2
- obstacles_identified=3, prs_merged_in_session=7
- obstacles_resolved=4, experiments_closed_in_session=1

---

## 2026-04-21 — Team Storyboard Review Meeting (W17-day2)

- **Meeting type**: Review (6th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=14 ⚠️ (above UNPL 11.72, n=25, special cause
  confirmed — April 19 surge + issue #459 this session), issues_needing_specs=5
  (below LNPL 5.82 — favorable, 3 consecutive)
- staff-engineer: backlog_awaiting_design=0, designs_in_progress=2 (510+550),
  stale_wiki_entries=0
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=4/8,
  days_since_topic_audit=0 (static-analysis audited today)
- technical-writer: pages_reviewed(month)=45, days_since_review=0, coverage=7/8
- release-engineer: packages_with_unreleased_changes=0, ci_status_green=1,
  max_package_staleness_days=0 (Dim 10 ✅)

### Obstacle addressed

Spec throughput — PM→kata-spec handoff. Three experiments (3, 4, 5) have
confirmed that any pre-assessment redirect is overridden by the structural
attractor (assessment protocol must discover open PRs before any action). Root
cause is now definitively established. Experiment 5 (SPEC_DUE marker) produced
the spec (570 for issue #408) and recorded `specs_authored` at run time — both
improvements — but first-action sequencing failed for the 3rd consecutive time.

### Experiment outcome

**Experiment 5 — PARTIAL SUCCESS.** SPEC_DUE marker worked (spec authored, CSV
recorded at run time, marker cleared) but first-action violated for 3rd time.
Root cause confirmed: embed spec action within Phase 2 of assessment protocol,
not before Phase 1 discovery.

**Experiment 6 proposed and recorded** — phase separation in
`kata-product-pr/SKILL.md`: Phase 1 = discovery only (read-only gh commands +
wiki), Phase 2 = SPEC_DUE check → kata-spec before any merges. Expected outcome
recorded before execution.

### Session actions by agents

- **security-engineer**: Filed issue #459 (spec 560 escalation, `help wanted`),
  opened PR #461 (librpc exports fix, closes #437). Q4: cicd-pipeline audit
  April 22 (known finding: justfile sed gap).
- **staff-engineer**: Opened PR #460 (spec 510 design approval — structural gap
  closed; first PR ever opened for this design). PR #453 rebased and 7/7 CI
  green on rebased head af1704f6.
- **release-engineer**: Rebased PR #453 (2 commits behind after #457/#458
  merged), fixed format regression in spec 590 via PR #460 rebase. Both PRs
  7/7 green, CLEAN, in PM queue.
- **technical-writer**: Applied 5 storyboard corrections during session, updated
  wiki for all agents. Committed cross-page-consistency review for April 22.
  Pre-verified spec 480 target files — zero drift, ready to execute on approval.
- **product-manager**: Merged PRs #457 (TW llms-txt accuracy fix) and #458 (SE
  ESLint security rules). Triaged PR #460. Opened PR #462 (docs-summit fixes
  for #435, #436).

### New flags raised

1. **Spec 590 direct-to-main bypass** (commit `8e3ffb21`): no PR, no CI, no PM
   triage. Prettier violation only caught because PR #460 rebased onto it.
   Governance ruling needed: spec pipeline PRs through PM gate vs. separate
   approval track. SE to include "direct commits bypassing required CI checks"
   in cicd-pipeline audit April 22.
2. **PRs #454–#456 governance gap**: merged without PM triage. Same class as
   spec 590. Human ruling pending.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day2):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=8, prs_merged_in_session=2
- obstacles_resolved=2, experiments_closed_in_session=1
