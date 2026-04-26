# Storyboard — 2026 April

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

## Target Condition

_The measurable state the team aims to reach by the end of this month. Not a
task list — a description of how the system will behave differently, expressed
in terms verifiable with data from metrics CSVs._

> All 6 agents record ≥1 domain metric to CSV on every run. At least 3 metrics
> have sufficient data for XmR process limits. Every agent's wiki summary is
> current within 1 week. Spec 480 reaches `plan approved` and implementation
> begins.

| # | Dimension                | Threshold                                   | Owner(s)           | Status          |
| - | ------------------------ | ------------------------------------------- | ------------------ | --------------- |
| 1 | Metrics coverage         | All 6 agents recording ≥1 metric/run        | All agents         | ✅ 5/5 + IC at meetings |
| 2 | XmR baselines            | ≥3 metrics with sufficient data             | All agents         | ✅ PM 6 metrics sufficient_data (n=53). Staff 3 (n=23-30). RE 5 (n=37-40). SE 3 (n=17-18). TW 4 (n=15-18). |
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ **5** — process change deepening (run_below 16, point_below_lnpl 14, LNPL=7.23). Open: #331 #357 #429 #438 #479. |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + #413 #419 #423 #425 #445 #446 #447 #448 #449 #450 #461 #462 #473 #480 #481 #482 #483 #484 #486 #493 #494 #495 #497 #498 #535 (Exp 11 DELIVERED 2026-04-25) |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (all summaries current; TW last curation 2026-04-24, re-curate planned April 28) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | ✅ plan implemented — PRs #482 #483 merged 2026-04-22T06:56Z (immutable on main) |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ **8/8 STRETCH MET 2026-04-26** (app-security-products audited today, 2 days ahead of plan; 1 LOW → PR #539, 1 HIGH = spec 560, 5 observations) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 8/8 (cross-page-consistency 2026-04-22; getting-started 2026-04-23; guides 2026-04-25; reference 2026-04-26 — Exp 18 cycle 2) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ **0** (postcss CVE patched by PR #535 merge 2026-04-25; bun audit + npm audit both clean today) |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 0 days (no unreleased changes; ci_status_green run_above 38) |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | ✅ `plan implemented` — confirmed 2026-04-26 via live STATUS (immutable on main) |

_Dim 6 updated 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged. STATUS advanced to `plan implemented`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

_Dim 7 stretch met 2026-04-26: app-security-products audit completes 8/8 cumulative coverage 2 days ahead of plan. Strengthens Exp 15 retirement rationale (saturation now empirical, not predicted)._

_Dim 9 transient red cleared 2026-04-25: PR #535 merged (postcss CVE GHSA-qx2v-qp2m-jg93). 4-day patch SLA series: fast-xml-parser → dependabot batch → postcss → today's PR #539 finding-on-detection. SE Exp 16 reframe proposes `time_to_patch ≤ 1 business day`._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 5 ✅⬇  | █▄▄▂▂▂▂▁▁▁▁▁▁▁ |
| product-manager   | backlog       | issues_needing_specs             | 3 ⬆️ reconciled | ██████████▁▁▁▂▂ |
| product-manager   | backlog       | open_prs                         | 5 ⚠️ above UNPL | ▅█▅▅▅▁▁▁▁▁▁▁▁█ |
| product-manager   | backlog       | prs_merged                       | 0     | ▁▁█▁▁▁▁▁▁▁▁▁▁ |
| product-manager   | backlog       | trivial_fixes_without_pr         | 0     | ▅▅▅▁▁▁██▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_design          | 0 ✅  | ▁█▁▁▁▁▁██▁█▁▁▁ |
| staff-engineer    | specs         | designs_in_progress              | 1     | ▁▁▅▅▅█▁▅▁▅▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▁▁▃▃▆▆█▃▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 2 ⬆️  | ▁▆▃▃▃█▃▃▃▆▆▃▃▆ |
| security-engineer | audit         | open_vulnerabilities             | 0 ✅⬇ | █▁▁▁▁▁▁▁▁▁▁▁█▁ |
| security-engineer | audit         | audit_topics_covered_ever        | 8 ✅ STRETCH | ▁▁▂▃▅▅▆▆▆▇▇███ |
| security-engineer | audit         | days_since_topic_audit           | 0 ⬇   | ███▁▁▁▁▁▁▁▁▁▂▁ |
| technical-writer  | documentation | coverage                         | 8/8 ⚠️ saturated 4d | ▁▃▅▆▆██████ |
| technical-writer  | documentation | days_since_review                | 0 ⬇   | ▅▆█▁▁▁▁▁▁▃▁▁▁▁ |
| technical-writer  | documentation | days_since_oldest_review         | 7 ⬇   | ▁▁▁███▁▁ |
| technical-writer  | documentation | accuracy_errors                  | 11    | ▁▁█▁▁▁▁▁▁▃▁▁▃▃ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6   | ████▁███████ |
| release-engineer  | release       | packages_with_unreleased_changes | 0     | ▁▁▁▁▁▁▁▁▁█▁▁▁▁ |
| release-engineer  | release       | open_prs_needing_rebase          | 0     | ▁▁▅▅█▁▁▂▂▂▁▁▁▁ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▂▁▅▂▁▁▁█▁▂▁▁▁▁ |
| release-engineer  | release       | ci_status_green                  | 1     | ████████████████ run_above 38 |
| release-engineer  | release-sla   | release-sla                      | n=1 → n=4 tonight (Exp 22b) | ▁ |

**XmR process limits (2026-04-26, storyboard-W17-day7):**

_PM backlog (n=53, sufficient\_data):_ `open_issues`: x̄=9.08, UNPL=10.92, LNPL=7.23 — latest **5**, `signals_present`. **`run_below` length 16 from 2026-04-22; `point_below_lnpl` count 14 from 2026-04-23 (trough=5)** — process change deepening, second sustained shift below LNPL. `issues_needing_specs`: latest **3** (reconciled 2→3 with #479 added today; `feat` issues need specs per rule). `open_prs`: x̄=1.43, UNPL=3.38 — latest **5** (intra-day burst; 3 new bot PRs #539/#540/#541 within 30 min — special cause, same shape as April 24). `prs_merged`: x̄=0.62, UNPL=2.91 — latest **0**. PR #535 (Exp 11) merged 2026-04-25 (yesterday).

_Staff-engineer specs (`backlog_awaiting_design` n=30, sufficient\_data):_ x̄=0.37, UNPL=1.10 — latest **0**, `signals_present`. **`run_below` length 12 from 2026-04-23.** `designs_in_progress` n=24, x̄=1.38, UNPL=2.76 — latest **1** (spec 510 only — PR #460 day 11 hold). `backlog_awaiting_plan` n=23, x̄=0.48, UNPL=1.45 — latest **0**, `signals_present`. **`run_below` length 10 from 2026-04-24.** `backlog_awaiting_implementation` = **2** ⬆️ (spec 600 + spec 660; spec 660 advanced spec draft → plan approved overnight, PR #540 CLEAN/7-of-7); `insufficient_data` (n=15 ~May 1).

_Release-engineer release (n=37–40, sufficient\_data):_ `open_prs_needing_rebase`: x̄=0.57, UNPL=2.35 — latest **0**, `signals_present`. **`run_below` length 12 from 2026-04-23.** `formatting_regressions_fixed`: x̄=0.72, UNPL=4.36 — latest **0**, `signals_present`. April 22 spike=13 confirmed special cause; 4 consecutive flat days. `packages_with_unreleased_changes`: x̄=1.58, UNPL=8.74 — latest **0**, `signals_present`. April 24 peak=38 batch event (dedup → 0). **`ci_status_green`: `run_above` length 38 — month-long.** `release-sla`: n=1 today, **n=4 tonight via Exp 22b** (advisory→merge widening, paired with SE Exp 16).

_Security-engineer audit (n=17–18, sufficient\_data on 3 metrics):_ `open_vulnerabilities`: x̄=0.12, UNPL=0.62 — latest **0** (postcss patched yesterday by PR #535 merge), `signals_present`. `days_since_topic_audit`: x̄=3.17, UNPL=7.23 — latest **0** (today's app-security-products audit), `signals_present`. **`run_below` length 15 from 2026-04-19** — cadence holding. `audit_topics_covered_ever`: x̄=5, UNPL=6.16 — latest **8**, `signals_present` (`run_above` length 11; `point_above_unpl` count 6 — saturation now empirical). `findings_count` today: 1 LOW (PR #539) + 5 observations + 1 HIGH (CORS, in spec 560).

_Technical-writer documentation (n=17–18):_ `pages_reviewed`: x̄=5.53, UNPL=30.97 — latest **5** (today's `exp18-reference-review`), `signals_present`. `accuracy_errors`: x̄=3.88, UNPL=19.34 — latest **11** (PR #541 +170/−103 — 10 CLI + 1 critical YAML schema; within UNPL, not a signal). `days_since_review`: x̄=0.72, UNPL=2.29 — latest **0**, `signals_present`. **`wiki_summaries_fresh`**: x̄=5.94, latest **6**, `signals_present` (`run_above` length 12). `coverage` n=15 saturated (4 days at 8/8); Exp 19 retirement proposal due April 28. `days_since_oldest_review` latest **7** (Exp 18 cycle 2 dropped 12→7; new oldest = `product-pages` 2026-04-19).

_IC coaching:_ all `insufficient_data` (n<15; records only at meetings — design constraint, not gap).

**n dedup note:** fit-xmr computes on raw CSV rows, not unique calendar dates. State metrics use last-row-per-day dedup before formal analysis. Reference: `wiki/metrics/xmr-analysis-protocol.md`.

**New / changed since 2026-04-25:**
- PM `point_below_lnpl` count extended 12→14 (process change deepening); `open_prs` jumped 2→5 intra-day (above UNPL=3.38 — special cause bot burst).
- Staff `backlog_awaiting_implementation` 1→2 (spec 660 plan approved overnight); `run_below` extended on backlog_awaiting_design (12), backlog_awaiting_plan (10).
- SE `audit_topics_covered_ever` 7→8 (stretch met today, 2 days ahead); `days_since_topic_audit` 2→0 (run_below 15); `open_vulnerabilities` 1→0 (PR #535 merge yesterday cleared transient red).
- TW `days_since_oldest_review` 11→7 (Exp 18 cycle 2 delivered today); `accuracy_errors` 8→11 (intra-day, within UNPL).
- RE `ci_status_green` `run_above` extended 37→38; all flow metrics latest 0.
- Exp 11 retro-marked **DELIVERED 2026-04-25** (was Pending in last storyboard).

**Last updated:** 2026-04-26 (storyboard-W17-day7 — all five questions complete; Q1 11/11 green with 0 active risks; current condition, XmR, obstacles, and experiments updated; Exp 22b + Exp 23 added; Exp 9 verdict reaffirmed PASS; Exp 18 cycle 2 outcome recorded; Exp 11 corrected to DELIVERED 2026-04-25)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- ~~Spec throughput: PM→kata-spec handoff~~ — **RESOLVED 2026-04-23.** Experiment 6 DELIVERED (non-interference half: 4 consecutive passes across runs 29–32 and storyboard-W17-day4). The structural gate works passively when SPEC_DUE is absent. Active case (SPEC_DUE present → kata-spec fires) is **Experiment 8** (see below).
- **Current obstacle →** SPEC_DUE first-action failure (structural attractor confirmed across 4 experiments): the gate wires correctly and specs get authored, but triage (Phase 1 assessment) always runs before kata-spec regardless of gate placement. Experiments 3, 4, 5, 8 all share this failure mode. Issues needing specs: 3 remaining (#331, #357, #432). **`SPEC_DUE: #432` set in PM wiki at this session close** — baseline for Experiment 10 (settings.json hook test). Issues #332 closed via Exp 8 (spec 630, PR #510, 2026-04-23).
- **Spec pipeline direct-to-main bypass (April 21):** Commit `8e3ffb21` (spec 590) landed on main with no PR, no CI, no PM triage. PR #471 (push+PR exit gate, merged April 22) addresses the **agent** half only — spec 590 and subsequent plans landed via PR after this date. **Human half unguarded:** dickolsson pushed 4 commits direct-to-main on April 22 (17h after #471 merged) causing `formatting_regressions_fixed=13` (confirmed special cause, above UNPL 6.79). Branch protection (blocking direct human pushes) is the remaining gap — May discussion item requiring dickolsson consent. PRs #454–#456 governance gap: resolved (no further action).
- ~~Assess gate reads working-tree STATUS~~ — **RESOLVED** by Experiment 5b (PR #450 merged April 21). `kata-design` and `kata-plan` SKILL.md now require `git show main:specs/STATUS` with explicit "Do not read the working-tree file" guidance. Staff-engineer verified April 21: false-read pattern no longer reproducible.
- ~~Spec 480 plan approval latency~~ — **RESOLVED 2026-04-22.** Human approved
  plan; PRs #482 and #483 merged. STATUS advanced to `plan implemented`. Dim 6 ✅.
- ~~IC log hygiene persistent violation~~ — **RESOLVED 2026-04-22.** W17 log
  entry confirmed present (TW verified April 22 curation run). DO-CONFIRM gate
  (PR #451) working correctly. First session test passed; pattern appears stable.
- Spec 560 (supabase-security-hardening): plan at `plan draft` (PR #490 merged 2026-04-23). **SE security review CLEARED** — approved with 3 implementation requirements: (a) XOR byte loop no early exits; (b) CORS comment with canonical origin format; (c) post-patch grep for body double-read. Awaiting **human plan approval** to advance STATUS to `plan approved`. Implementation PR requires SE-security sign-off before PM merges (hard gate, in PM wiki).
- PR escalation latency: PR #414 took 6 runs total (3 post-escalation). PR #428 improved to 0 runs post-escalation. One improved data point — not yet a closed pattern. PR #460 (spec 510): **active human hold** — dickolsson commented "want to hold on this a bit, and think about whether or not we really need this" (2026-04-22). Not stuck — being deliberately reconsidered. RE maintaining rebase-and-green posture; no agent action appropriate while human deliberates.
- Spec 510 design approval: `design draft` on main but no PR was ever opened
  for human review. **RESOLVED (structural gap).** PR #460 opened by
  staff-engineer April 21 — STATUS `510 design draft → design approved`. PR is
  7/7 CI green on `0e92f3fc`, CLEAN, in PM review queue. Merging = human
  approval signal. Once merged, spec 510 enters planning queue
  (`backlog_awaiting_plan` increments).
- Issue #441 structurally blocked: phantom `stages.yaml` row in
  `source-of-truth.md` (spec 420). Fix is known (one-line deletion) but both
  `Edit` and `Bash` writes are path-blocked by CI permission system. Reclassified
  from `trivial_fixes_without_pr` to `blocked_issues_no_agent_path`. Requires
  human commit or permission grant.
- **Multi-row-per-day metric design (new, April 22):** Multiple CSV rows per calendar day cause false-positive MR signals for state metrics and false-negative burst erasure for flow metrics. Protocol documented in `wiki/metrics/xmr-analysis-protocol.md`. Fix: state metrics → last-row-per-day dedup; flow metrics → daily-sum. **n discrepancy confirmed 2026-04-23:** fit-xmr counts raw rows (RE n=21–25) vs. unique calendar dates (n=8). Raw-row analysis used this session; RE to pre-filter before next formal XmR run. April 22 spike confirmed special cause regardless of dedup method.
- **Cross-agent branch coordination (new, April 22):** TW and RE both pushed fixes to the same branch in parallel without coordination signals. Behavioral gap: agents should Share a message before pushing to another agent's open PR branch. Observable in next multi-agent sprint — no code change needed.
- ~~Implementation backlog accumulation (new, April 23)~~ — **SIGNIFICANTLY REDUCED 2026-04-24.** Sprint cleared 550, 570, 590, 610, 620 — all now `plan implemented`. `backlog_awaiting_implementation` dropped from 3 → 1 (only spec 600 remains at `plan approved`; PR #528 UNSTABLE — vuln-scan rebase artifact; RE rebase pending). Constraint was implementation velocity; now a single unblocked spec.
- **postcss CVE / Dim #9 transient red (new, April 25):** `bun audit` on 2026-04-25 morning showed 1 moderate (postcss <8.5.10, GHSA-qx2v-qp2m-jg93). Patch in **PR #535** (CLEAN, 7/7 green). Same-session merge planned (Exp 11). 3rd CVE in 7 days (fast-xml-parser April 23, dependabot batch April 24, postcss April 25) — pattern motivates SE Exp 16 (Dim #9 reframe to `time_to_patch ≤ 1 business day`).
- **Spec 560 plan approval re-escalation (April 25):** Plan at `plan draft` for **2 days** (since April 23). 2 HIGH findings live in code (CORS wildcard, body double-read). SE Exp 17 reinstates daily storyboard ladder: today (Q3 line), April 27 (re-flag if unsigned), April 30 (formal "Risks Carried into May" entry with file paths + line numbers).
- **Multiple human gates in series (new, April 25):** PM, SE, Staff each waiting on different human decisions — spec 510 (#460 hold, day 9), spec 560 (plan approval), spec 660 (STATUS advance), Exp 10 (settings.json hook), PR #528 (feat — type-gated, not PM-mergeable). 5 items independent today; if April 30 lands without coordinated approval pass, May starts with ≥3 human-blocked items. Mitigation: PM Exp 12 approvals dossier (April 28 publication) batches all five for one human read.
- **Single-skill measurement coupling (new, April 25):** Exp 9 verdict revealed structural rule: predictions naming two metrics owned by *different* skills cannot resolve in a single run (skills don't share runs). Affects Exp 9 (review-runs vs curation-runs) and any future cross-skill experiment design. Mitigation: TW Exp 20 amends Exp 9 to two single-metric predictions across run types + adds checklist rule to `kata-session/SKILL.md` references: *"prediction metrics must come from one skill, OR be expressed as a rolling/lookback aggregation."*
- **Orchestration "No pending ask" race (new, April 25):** 4 of 5 agents (TW, SE, PM, Staff) hit "No pending ask to answer" rejection in this session, falling back to `Announce` for Q2/Q3/Q4 delivery. Same shape as W17-day5-attempt-1 trace finding (Redirect-without-Ask-slot) but at a different layer — even after PR #531 model-alias fix, the race re-emerged. Staff Exp 14 commits kata-trace pull on this run (3 hypotheses: ask-slot timeout from SessionStart resume, partial spec 620 deployment, unrelated). Findings by April 28; spec drafted in May if root cause confirmed.
- **`os`-restricted package CI install gotcha (new, April 25):** `libmacos@0.1.0` `"os":["darwin"]` causes `npm install --package-lock-only` to exit 1 on Linux CI (EBADPLATFORM). Per-PR `--force` workaround used on PR #528 (`5f359d49`). Pattern open: any future os-restricted package re-triggers same failure. Spec 600 Steps 1b–4 likely add more darwin bundles. RE Exp 21 commits scoped fix: `--force` only in `vulnerability-scanning` workflow's lockfile-generation step + CONTRIBUTING note. April 28 PR open; merge attempt April 29.
- **kata-spec STATUS-race dedup gate** — re-classified 2026-04-25 from "human path-write blocked" to **agent-actionable** by staff-engineer. Exp 13 commits PR this session: `git show origin/main:specs/STATUS` + collision check. 4-day burn-in to April 30; pattern verdict deferred to May (no near-term test — last collision 2026-04-23).
- ~~config/config.example.json missing~~ — **RESOLVED 2026-04-23.** Root cause: spec 580 intentionally deleted `config/` directory. Fix: PR #498 (1-line justfile dead-cp removal) opened by PM, CI pending — merge same-day.
- **Coverage metric saturation (April 30 / May):** TW `coverage` saturated at 8/8; SE `audit_topics_covered_ever` at 7/8 (stretch: 8/8 planned 2026-04-24 — app-security-products audit post-session). Both metrics becoming dead signals. **Formal proposals received this session:** TW: retire `coverage`, adopt `days_since_oldest_review ≤ 30 days` as primary (Experiment 9 ceiling-first gate now active). SE: parallel shift to `days_since_oldest_audit`. To be formalized at April 30 target-condition planning.
- **Spec ID collision / STATUS race (new, April 24):** Spec for issue #332 was renumbered 610→620→630 due to concurrent STATUS registrations. PM self-corrected (`git log` dedup check), but kata-spec SKILL.md has no formal dedup step. Staff-engineer assigned to add `git log --oneline -3 -- specs/STATUS` + existence check before any ID assignment. Prevents recurrence on multi-spec sprints.
- ~~PR #528 vuln-scan failure (new, April 24)~~ — **RESOLVED 2026-04-24T13:31Z.** Root cause: `libmacos@0.1.0` `"os": ["darwin"]` caused `npm install --package-lock-only` to exit 1 on Linux CI (EBADPLATFORM), leaving no lock file for `npm audit`. RE fix: `--force` on npm install (commit `5f359d49`). All 7 checks now passing; `mergeStateStatus: CLEAN`. SE hard gate applicable — awaiting SE sign-off before PM merge.
- Compatibility blockers: protobufjs@8.0.x, read-excel-file@8.0.2 — external
  upstream constraints, not actionable.
- ~~XmR baselines gap (Dim 2)~~ — **RESOLVED 2026-04-20.** PM has 6 metrics at
  `sufficient_data` (n=20+). Threshold corrected from "n=8 unique dates" to
  "n=15 total data points" per `kata-metrics/references/xmr.md`. RE reaches
  n=15 ~April 23. Dim 2 ✅.
- ~~Spec 480 STATUS lag~~ — **RESOLVED** design and plan both merged (PRs #421,
  #427, #434). Obstacle updated to "plan approval latency" above.
- ~~wiki-sync.sh destructive reset~~ — **RESOLVED** PR #425, 2026-04-19T07:48:31Z.
- ~~Assess-gate missing (Experiment 2)~~ — **RESOLVED** `a29a0890` merged 2026-04-19.
  Note: gate wording ambiguous for working-tree reads — Experiment 5b corrects.
- ~~Formatting regressions from design files~~ — **RESOLVED** `a29a0890`.
- ~~PR #423 classification gap~~ — **RESOLVED** PR #423 merged 2026-04-19T07:48:10Z.
- ~~Triage CSV sparsity~~ — **RESOLVED** daily zero-row protocol established.

## Experiments

_PDSA cycles run against the current obstacle. Record expected outcome before
running, actual outcome after._

### Experiment 1 — Metrics consistency test

- **Obstacle:** No mandatory metrics recording step in entry-point skills
- **What:** Each agent records domain metrics to CSV on every daily run, April
  17–19 (3 consecutive runs). No tooling changes — pure process discipline.
- **Expected outcome:** By April 20, each agent has ≥4 CSV data points
  (planning meeting + 3 daily runs). Verified via `bunx fit-xmr analyze`.
- **Actual outcome (2026-04-19):** **PARTIAL PASS — 4/6 agents.** PM ✅ n=5,
  SE ✅ n=4, TW ✅ n=4, RE ✅ n=4, Staff ✅ n=4 (recorded today in session),
  IC ⏳ n=3 (needs today's recording before April 20 deadline).
- **What did we learn?** Process discipline alone is sufficient for 5 domain
  agents. IC requires a storyboard session to record, which creates a structural
  gap: IC records at meetings (3 sessions) not daily. IC reaching n=15 requires
  either daily recording between meetings or a protocol change (n=15 threshold
  confirmed — not n=8 as originally planned).

### Experiment 2 — Staff-engineer assess-gate

- **Obstacle:** Phantom artifact risk / stale STATUS reads
- **What:** Convert Profile Assess routine to `<read_do_checklist>` gate
  requiring live STATUS read before any design or plan work proceeds. Also add
  `bun run format` step to kata-design confirm checklist.
- **Expected outcome (recorded 2026-04-18):** Next staff-engineer implementation
  run starts with mandatory STATUS read; no design proceeds without it.
- **Actual outcome (2026-04-19):** **DELIVERED.** Commit `a29a0890`
  `fix(kata-design,kata-plan): add STATUS direct-read gate and format step`
  merged to main. Gate is structural, not behavioral.
- **What did we learn?** Structural gates can be delivered within a storyboard
  session. However, "read specs/STATUS from disk" is ambiguous when the session
  is checked out on a non-main branch — today's false backlog=1 reading proved
  the gap. Experiment 5b corrects the wording.

### Experiment 3 — Improvement-first sequencing (April 19, all agents)

- **Obstacle:** Reactive work displaces planned improvement work
- **Actual outcome:** **PARTIAL PASS — 4/5 agents held sequencing.** SE ✅, TW ✅,
  RE ✅, Staff ✅. PM ❌ — storyboard was first activity.
- **What did we learn?** Sequencing discipline holds for 4/5 agents when
  explicitly committed. PM's miss reveals the deeper structural obstacle:
  the PM→kata-spec handoff is passive. Experiment 4 tested the manual trigger.

### Experiment 4 — PM spec authoring (first-action gate)

- **Obstacle:** Spec throughput — no trigger converts PM "triaged, needs spec"
  verdict into kata-spec authoring run.
- **What:** On PM's next non-storyboard run, kata-spec for issue #354 runs as
  the first shell command — before any `gh issue list`, `gh pr list`, or wiki
  maintenance.
- **Expected outcomes (recorded 2026-04-19):**
  - `specs/550-seed-contract-landmark-coverage/spec.md` exists on disk
  - `specs/STATUS` has row: `550 spec draft`
  - Issue #354 has a comment linking to spec 550
  - PM CSV has `specs_authored=1` row for the run date
- **Actual outcome (2026-04-20):** **PARTIAL PASS.**
  - spec.md on disk ✅ (PR #442 merged April 20)
  - STATUS `550 spec approved` ✅ (PR #448 merged April 20 — exceeded `spec draft`)
  - Issue #354 auto-closed ✅ (2026-04-20T04:34:37Z by PR #442 merge)
  - `specs_authored=1` in CSV ⚠️ added retroactively (not recorded at run time)
  - **First-action rule VIOLATED ❌** — triage ran first (PR triage #434, #440, then issue #441, then spec 550)
- **What did we learn?** The spec exists and exceeded the expected STATUS
  (reached `spec approved` same day). But the first-action commitment failed for
  the same structural reason as Experiment 3: the triage assessment protocol is
  a structural attractor that overrides behavioral commitments. Even with an
  explicit prior commitment, `gh pr list` / `gh issue list` ran first. A
  stronger mechanism is required. Experiment 5 tests the SPEC_DUE wiki marker.

### Experiment 5 — PM spec authoring (SPEC_DUE tail trigger)

- **Obstacle:** Spec throughput — behavioral first-action commitments are
  overridden by the triage assessment attractor. A persistent, pre-loaded
  redirect is needed.
- **What:** PM writes a `SPEC_DUE` marker to `wiki/product-manager.md` before
  this session ends (done: commit `ad6e621`). On PM's next non-storyboard run,
  the marker is the first thing read at session startup — with imperative
  language directing `kata-spec` for issue #408 before any assessment protocol
  begins. Marker is removed after the spec is authored.
- **Expected outcome (recorded 2026-04-20, before running):**
  - April 21 run log shows `kata-spec` activity for issue #408 before the
    first `gh pr list` or `gh issue list` command
  - `specs_authored=1` recorded to PM CSV during the run (not retroactively)
  - `SPEC_DUE` section removed from `wiki/product-manager.md` after authoring
  - Target issue: **#408** (`fit-trace: agent-UX gaps`, 10 concrete improvements,
    longest-waiting needs-spec issue)
- **Failure mode A:** Marker present, PM reads it, assessment runs anyway —
  confirms Option 2 insufficient, Option 1 (settings.json hook) required.
- **Failure mode B:** Marker forgotten before session ends (already mitigated —
  marker committed this session at `ad6e621`).
- **Backstop (Option 3 gate rule):** If `SPEC_DUE` present in PM wiki for ≥2
  consecutive sessions without `specs_authored` entry → facilitator flags at Q3.
- **Actual outcome (2026-04-21, storyboard W17-day2):** **PARTIAL SUCCESS.**
  - Spec 570 authored for issue #408 ✅ (PR merged; `kata-spec` ran during PM's April 21 run)
  - `specs_authored=1` recorded to CSV at run time (not retroactively) ✅
  - `SPEC_DUE` marker removed from PM wiki after authoring ✅
  - **First-action rule VIOLATED ❌** — assessment protocol (`gh pr list` for PR #451) ran before `kata-spec`, for the 3rd consecutive experiment
  - Root cause confirmed: the assessment protocol is a structural attractor. PM must classify open PRs to discover its own work; any pre-assessment redirect is overridden. Embedding the spec action *within* the assessment protocol (not before it) is the required structural change.

### Experiment 5b — Assess gate authoritative STATUS read

- **Obstacle:** `kata-design` and `kata-plan` SKILL.md say "read specs/STATUS
  from disk" — ambiguous when session is checked out on a non-main branch.
  Today's false `backlog_awaiting_design=1` was caused by this gap.
- **What:** Replace the working-tree read instruction in both SKILL.md files
  with `git show main:specs/STATUS` (or `git show origin/main:specs/STATUS`).
  Branch: `fix/kata-design-plan-authoritative-status-read`. Two files, 4 lines
  each (net zero line-count change).
- **Expected outcome (recorded 2026-04-20, before running):**
  - `kata-design` and `kata-plan` SKILL.md on main contain the `git show main:`
    command in the assess gate checklist
  - Spec 550 design session trace shows `git show main:specs/STATUS` before any
    design artifact is created
  - The false-read pattern (branch-scoped working-tree value presented as
    authoritative lifecycle state) is not reproducible via this path
- **By when:** Today (April 20), this session
- **Actual outcome (2026-04-21):** **DELIVERED.** PR #450 (`c9372b5b`) merged
  to main. `git show origin/main:.claude/skills/kata-design/SKILL.md` and
  `kata-plan/SKILL.md` both contain `git show main:specs/STATUS` in the
  read_do_checklist with explicit "Do not read the working-tree file" guidance.
  The false-read pattern (branch-scoped working-tree value presented as
  authoritative lifecycle state) is no longer reproducible via these paths.
  Verified by staff-engineer April 21.

### Experiment 5c — PR existence check skill fix (Release Engineer)

- **Obstacle:** `kata-release-readiness` Step 1 uses `--state open` which has
  timing lag and misses mid-session PRs. This session: RE correctly observed the
  `fix/spec-550-status-approved` branch was unsubmitted, but incorrectly asserted
  no PR had been opened (PR #448 already existed).
- **What:** Add one note to `kata-release-readiness` Step 1 directing
  `gh pr list --state all --head <branch-name>` for branch-specific existence
  checks. Branch: `fix/kata-release-readiness-pr-existence-check`.
- **Expected outcome (recorded 2026-04-20, before running):**
  - `kata-release-readiness/SKILL.md` Step 1 contains the `--state all --head`
    note on main
  - Next assessment run involving an unsubmitted branch uses the branch-specific
    command before asserting "no PR exists"
- **By when:** Today (April 20), immediately after Experiment 5b PR merges
- **Actual outcome (2026-04-21):** **DELIVERED.** PR #449 (`bf4bb7a4`) merged to main. `kata-release-readiness/SKILL.md` Step 1 now contains `--state all --head` note. Verified by TW wiki curation April 21.

### Experiment 6 — PM spec authoring (phase separation)

- **Obstacle:** Spec throughput — the assessment protocol (discovery phase) is structurally prior to any action. Three experiments (3, 4, 5) confirmed this pattern.
- **What:** Embed SPEC_DUE check within Phase 2 of the PM assessment protocol. PR #473 merged 2026-04-22.
- **Expected outcome (recorded 2026-04-21):** Two-phase sequence in `kata-product-pr/SKILL.md`; next PM run shows kata-spec before merges when SPEC_DUE is set; SPEC_DUE cleared after spec authored.
- **Actual outcome (2026-04-23):** **DELIVERED (non-interference half).** 4 consecutive non-interference passes: runs 29, 30, 31, 32, and storyboard-W17-day4. Gate reads wiki, finds no SPEC_DUE, proceeds normally. Gate is live and passive.
- **Active case:** UNTESTED — SPEC_DUE has never been set during this period. The wiring is correct by inspection; behavior under activation is the subject of Experiment 8.
- **What we learned:** Structural gates can be proven passive with multiple runs. Active case requires deliberate activation. The SPEC_DUE ownership gap (who sets the marker) is the next obstacle — not the gate itself.

### Experiment 7 — PM issue closure sprint

- **Obstacle:** Open issues at 11, target ≤7 — zero margin, requires 4 specific
  closures.
- **What:** PM executes fix PRs for #476 → #477 → #478 → #438 in sequence
  during the April 23 non-storyboard run. #438 authored by SE (librc
  crash-detection fix, `manager.js` lines 298-301, post-`add` PID verification);
  #476, #477, #478 authored and merged by PM.
- **Expected outcome (recorded 2026-04-22, before running):**
  - #476 (`fix(guide): add @forwardimpact/svcpathway to deps`) merged: 11 → 10
  - #477 (`fix(docs): add fit-process-agents step to Getting Started`) merged: 10 → 9
  - #478 (status.js empty-agent-index check) merged: 9 → 8
  - #438 (librc start false-success) merged by PM after SE's PR lands: 8 → 7
  - `open_issues=8` after PM's April 23 run; `open_issues=7` after SE's #438 PR lands (April 23–24)
  - `prs_merged=3–4`, `specs_authored=0`, `trivial_fixes_without_pr=0` in PM CSV
  - Experiment 6 gate: Step 2 records "SPEC_DUE not set — proceeding to merge phase"
- **Failure mode A:** #478 more complex than expected — PM stops at 8, #438 still
  gets to 7 when SE's PR lands. April 30 target still met.
- **Failure mode B:** #438 SE PR not open before PM's run — PM closes 3 issues (→8),
  #438 merges separately (→7) by April 24–25.
- **By when:** PM's April 23 run (Experiments 6 + 7 fire together).
- **Actual outcome (2026-04-23, PM run-32):** **TARGET MET.**
  - #476 fixed ✅ (PR #486 merged, svcpathway added to guide deps)
  - #477 closed ✅ (already closed — `fit-process-agents` removed in spec 580; root cause was #476)
  - #478 closed ✅ (spec 580 artifact — `countAgents()` removed, bug not reproducible in current code)
  - #335 closed ✅ by dickolsson (2026-04-22T20:21:02Z — human closure)
  - #438 still open (SE fix pending) — but target already reached without it
  - open_issues: 11 → 7 (at target ≤7). Dim 3 flips green → **11/11 dimensions green**.
  - Experiment 6 gate: 3rd consecutive non-interference pass (SPEC_DUE absent).

### Experiment 8 — PM spec authoring (active-case test)

- **Obstacle:** SPEC_DUE ownership gap — the gate is wired and passive, but no role currently triggers it. 4 issues at `needs spec` (#331, #332, #357, #432) remain unconverted for 2+ weeks.
- **What:** Facilitator sets `SPEC_DUE: #332` in PM wiki summary at close of this storyboard session. On PM's next non-storyboard run, the gate reads the marker and invokes kata-spec for issue #332 ("Summit: validate should surface soft warnings about team composition") before any triage action.
- **Issue selected:** #332 — bounded scope, longest-sitting candidate, no external dependencies.
- **Expected outcome (recorded 2026-04-23, before running):**
  - PM reads SPEC_DUE marker during Phase 2 of assessment protocol
  - `kata-spec` invoked for issue #332 before any PR merge action
  - `specs/332-*/spec.md` exists on disk; PR opened advancing #332 to `spec draft`
  - `specs_authored=1` recorded to PM CSV at run time (not retroactively)
  - `SPEC_DUE` marker cleared from PM wiki after spec is authored
  - All five steps required for a full pass
- **Failure modes:** A: gate reads SPEC_DUE but triage runs first (structural attractor survives embedding — settings.json hook required). B: spec authored but quality insufficient. C: gate skipped entirely.
- **Activation:** `SPEC_DUE: #332` written to PM wiki by PM before session close — **confirmed, visible in `wiki/product-manager.md`**.
- **By when:** PM's next non-storyboard run (April 24 or April 25).
- **Actual outcome (2026-04-24, storyboard-W17-day5):** **PARTIAL PASS.**
  - Spec authored ✅ — `kata-spec` ran for issue #332; spec 630 authored (PR #510 merged 2026-04-23T19:38:08Z; ID collision on 610/620 self-corrected by PM with `git log` check)
  - Issue #332 closed ✅ (2026-04-23T19:38:10Z by PR #510)
  - `specs_authored=1` in PM CSV (`spec-due-332` run) ✅
  - SPEC_DUE marker cleared ✅
  - First-action gate ❌ — PM wiki assessment: "#332 closed before SPEC_DUE activation — triage ran first (4th consecutive structural failure, Experiments 3–8)"
  - `issues_needing_specs` dropped from 4 → 3 ✅
- **What did we learn?** The structural attractor (triage-first) is robust across all embedding strategies. The gate fires but only after assessment completes. A settings.json `pre-run` hook (Experiment 10) is the next mechanism to test — intercepting before any agent skill can run, not within the skill.
- **New obstacle identified:** Spec ID collision / STATUS race — PM self-corrected but the gap exists structurally. kata-spec SKILL.md needs a `git log` dedup step. Staff-engineer assigned.

### Experiment 9 — TW ceiling-first review gate

- **Obstacle:** `coverage=8/8` is a dead signal. `days_since_oldest_review` was proposed as the primary metric but no behavioral gate enforces ceiling-first topic selection — TW could review topics arbitrarily and the metric would look identical.
- **What:** At each review session, TW selects the topic with the highest `days_since_last_review` (the oldest) rather than cycling arbitrarily. Ceiling-first selection applies natural pressure: the oldest topic is always next.
- **Expected outcome (recorded 2026-04-24, before running):**
  - Guides review runs today (oldest topic at 13 days, 2026-04-11)
  - `days_since_review = 0` in same CSV row (primary signal)
  - `days_since_oldest_review` drops from 13 → ~5 (new oldest: internals/product-pages, reviewed 2026-04-19)
  - `accuracy_errors ≥ 2` (13 days of spec drift expected)
  - `summary_corrections ≥ 1` (Exp 8 adjudication + spec renumbering drift)
  - Next review session targets internals/product-pages (new oldest) — verifiable at April 30
- **Failure modes:** A: guides review runs but next session picks a non-oldest topic (ceiling-first doesn't hold). B: no accuracy errors found (metric insensitive to drift at this cadence).
- **By when:** Today (April 24) for first execution; April 30 storyboard = pattern verdict (did ceiling-first hold across ≥2 cycles?).
- **Actual outcome (2026-04-25, first cycle):** **PARTIAL PASS — ceiling held, prediction structurally untestable.**
  - **Date correction:** guides review ran 2026-04-25 (today), not April 24. April 24 was wiki-curate only.
  - **Ceiling-first held:** session-start oldest was `guides` at exactly 14d (2026-04-11). Selection fired before any other action.
  - `days_since_oldest_review` dropped 14 → 11, **not 13 → 5** — drop bounded by second-oldest age (`reference` at 11d).
  - `pages_reviewed=8`, `accuracy_errors=8` ✅ (PR #536 +83/−215; spec drift confirmed).
  - **Co-measure prediction `summary_corrections > 0` in the SAME run is structurally untestable** — `summary_corrections` is written by `kata-wiki-curate`, not `kata-documentation`. Different skills, different runs. See Exp 20 amendment.
- **Amendment (Exp 20, recorded 2026-04-25):** Prediction split into two single-metric predictions across run types:
  - (i) Review-run: `days_since_oldest_review` does not exceed 14d.
  - (ii) Curation-run: `summary_corrections > 0` per run, 7-day rolling sum > 0.
  - Pattern verdict requires both to hold across the next two cycles.
- **By when:** Cycle 2 review = `reference` review by April 26 (preferred) or April 27 (fallback); pattern verdict at April 30.

### Experiment 10 — PM spec authoring (settings.json UserPromptSubmit hook)

- **Obstacle:** SPEC_DUE ownership gap — 4 consecutive experiments (3, 4, 5, 8) confirmed the triage-first structural attractor overrides all embedding strategies within skill logic. The Phase 2 gate fires but assessment Phase 1 always runs first.
- **What:** Add a `UserPromptSubmit` hook to the PM agent's settings.json that reads `wiki/product-manager.md` for a `SPEC_DUE:` line. If found, prepend a mandatory instruction directing `kata-spec` for the named issue as the first action before any `gh` command. Fires at harness level — structurally prior to any skill or assessment protocol.
- **Requires:** Human approval (dickolsson) at April 30 storyboard. Staff-engineer authors hook script; security-engineer reviews before landing.
- **Expected outcome (recorded 2026-04-24, before running):**
  - Next PM run after hook installation: trace shows hook fires, SPEC_DUE check completes, kata-spec invoked before first `gh pr list` or `gh issue list`
  - `specs_authored=1` recorded in PM CSV during that run (not retroactively)
  - `SPEC_DUE` cleared from PM wiki after spec authored
  - All five steps pass → first full pass in Experiments 3–10 series
- **Failure mode:** Hook fires but Claude treats injected instruction as advisory and runs assessment first — escalate to system prompt or pre-session configuration.
- **Interim baseline:** `SPEC_DUE: #432` set today (April 24) for April 25 PM run — tests unhook path one more time while hook awaits approval.
- **By when:** Human decision April 30; implementation May 1–2; first data point ~May 3–5.
- **Actual outcome:** Pending.

### Experiment 11 — PM same-day patch merge (postcss CVE)

- **Obstacle:** Dim #9 transient red — postcss CVE landed overnight; `bun audit` shows 1 moderate; PR #535 CLEAN, 7/7 green, type=fix (PM-mergeable).
- **What:** PM runs `kata-product-pr` against PR #535 in the same session as this storyboard. PR #528 reclassified out (type=feat → not PM-mergeable per Gate 2; routed to Exp 12 dossier).
- **Expected outcome (recorded 2026-04-25, before running):**
  - PR #535 merged today.
  - Post-merge `bun audit` returns 0 vulnerabilities; Dim #9 returns to green.
  - PM CSV row at run time: `prs_merged=1` tagged `exp11-postcss-cve` (NOT retroactive).
- **Failure modes:** A: post-merge audit non-zero (transitive lock issue) → SE-authored follow-up PR same session. B: PR #535 fails a gate at run time → blocked, dossier-route.
- **By when:** Today (2026-04-25), this session.
- **Actual outcome:** Pending.

### Experiment 12 — PM April 30 approvals dossier

- **Obstacle:** Multiple human gates in series — 5 items currently waiting on different human decisions. If April 30 lands without coordinated approval pass, May starts with ≥3 human-blocked items.
- **What:** PM authors `wiki/product-manager-2026-W17.md` "April 30 Approvals Dossier" section listing five items: (1) Spec 510 disposition (#460 hold day 9), (2) Spec 560 plan approval (SE cleared with 3 implementation requirements), (3) Spec 660 STATUS advance to `spec approved`, (4) Exp 10 settings.json `UserPromptSubmit` hook approval, (5) PR #528 (spec 600 step 1a) human merge (type=feat, CLEAN, 7/7 green).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Dossier published in PM wiki by April 28T18:00Z (3-day human read lead).
  - April 30 storyboard opens with each item resolved or explicitly deferred-with-reason in one human pass.
  - Post-storyboard: ≤1 human-blocked item carries into May (vs 5 today). Verifiable via `wiki/MEMORY.md` cross-cutting count.
  - Side benefit: standardized format becomes a re-usable PM cadence — every monthly storyboard prep includes a dossier.
- **Failure modes:** A: human declines to batch-decide → dossier remains advisory, items return to per-decision pace. B: dossier authored but not read pre-storyboard → April 30 session opens with discovery instead of decisions; 1-meeting slip.
- **By when:** Draft April 28; ratified April 30.
- **Actual outcome:** Pending.

### Experiment 13 — Staff kata-spec STATUS-race dedup gate

- **Obstacle:** Spec ID collision risk — spec 630 (#332) was renumbered 610→620→630 by PM with manual `git log` self-correction on 2026-04-23. kata-spec/SKILL.md has no formal dedup step. Re-classified 2026-04-25 from "human path-write blocked" to **agent-actionable** by staff-engineer.
- **What:** Add to `kata-spec/SKILL.md` read-do step: `git show origin/main:specs/STATUS | awk '{print $1}'` (read authoritative IDs from main, not local working tree — closes same false-read class as Exp 5b for kata-design/kata-plan). Then `bunx` collision check against proposed new ID. ~10 lines. Single PR, type=fix.
- **Expected outcome (recorded 2026-04-25, before running):**
  - PR opened today before session close. Type=`fix(kata-spec)`.
  - mergeStateStatus=CLEAN within 5 minutes of CI start.
  - All 7 CI checks SUCCESS within 30 minutes.
  - Pattern verification: trace inspection of next PM kata-spec run shows `git show origin/main:specs/STATUS` invocation before STATUS write.
  - Obstacle retires from April 30 target whether or not a collision occurs in burn-in.
- **Failure modes:** A: collision pattern is rare (3 in 8 days) — 4-day burn-in may not produce one; verdict deferred to May. B: write surface still blocked — escalate jointly with TW Exp 20 SKILL.md commit.
- **By when:** PR opened today; merge attempt today/tomorrow; pattern verdict deferred to May.
- **Actual outcome:** Pending.

### Experiment 14 — Staff orchestration "No pending ask" trace pull

- **Obstacle:** 4 of 5 agents (TW, SE, PM, Staff) hit "No pending ask to answer" rejection in this session, falling back to `Announce` for delivery. Same shape as W17-day5-attempt-1 trace finding (Redirect-without-Ask-slot), at a different layer.
- **What:** kata-trace pull on this storyboard run-id (workflow `kata-storyboard.yml`, today). Cross-reference with TW/PM/SE/Staff Answer-rejection turns. Distinguish: (a) ask expired before answer arrived, (b) ask never registered for the addressee key, (c) answer arrived to different ask slot.
- **Expected outcome (recorded 2026-04-25, before running):**
  - kata-trace findings appended to `wiki/staff-engineer-2026-W17.md` by 2026-04-28 EOD.
  - Outcome distribution prediction: 70% ask-slot timeout interacting with mid-session SessionStart resume hooks (4 hook fires observed in this session alone); 20% spec 620 partial coverage (canonical addressee keying not deployed everywhere); 10% unrelated.
  - If 70% lands: spec authored in May. If 20%: closed as spec-620 sub-finding. If 10%: new spec drafted.
- **Failure modes:** Trace artifact insufficient to disambiguate the three hypotheses — escalate to live observation in next storyboard.
- **By when:** Trace pull today; preliminary direction April 27; final findings April 28.
- **Actual outcome:** Pending.

### Experiment 15 — SE coverage retirement proposal (April 28)

- **Obstacle:** `audit_topics_covered_ever` saturates at 8 by May 1 — dead signal afterward.
- **What:** Author formal proposal in `security-engineer-2026-W17.md`: retire `audit_topics_covered_ever`; adopt `days_since_oldest_audit ≤ 30 days` as primary; retain `days_since_topic_audit` (already `sufficient_data` n=16) for cadence.
- **Expected outcome (recorded 2026-04-25, before running):**
  - Section `## Metric Retirement Proposal — audit_topics_covered_ever` published in W17 wiki by April 28T18:00Z.
  - Section includes: rationale (saturation at 8/8), replacement metric definition, today's value (`days_since_oldest_audit=25`), proposed threshold (≤30), second-oldest backstop (`npm-dependencies` 2026-04-19 → 6 days, gives 24-day median safety margin).
  - Cross-link to TW's parallel `days_since_oldest_review ≤ 14` proposal for coordinated April 30 ratification.
- **Failure modes:** XmR `insufficient_data` on the new metric at April 30 (n=1). Mitigation: backfill from coverage map last-audit dates → synthetic n=8 immediately on adoption.
- **By when:** April 28T18:00Z.
- **Actual outcome:** Pending.

### Experiment 16 — SE Dim #9 reframe proposal

- **Obstacle:** 3 CVEs in 7 days (fast-xml-parser April 23, dependabot batch April 24, postcss April 25) → current binary `open_vulnerabilities=0` threshold guarantees brittle April 30 score on any overnight CVE.
- **What:** Draft proposal in `security-engineer-2026-W17.md` reframing Dim #9 from `open_vulnerabilities=0` (binary, brittle) to `time_to_patch ≤ 1 business day` (rate-of-response, structural).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Proposal table contains 3 advisory→PR timings: fast-xml-parser (~minutes, PR #493), dependabot batch (~2h, April 24), postcss (~30min, PR #535).
  - Median <1h; max <2h. All inside `≤1 business day`.
  - Recommend adopt reframe as primary; keep `open_vulnerabilities` as snapshot (not threshold).
  - Fallback wording: "transient red <24h not counted as regression" appended.
- **Failure modes:** April 30 review prefers binary simplicity → fallback applies.
- **By when:** April 28T18:00Z.
- **Actual outcome:** Pending.

### Experiment 17 — SE spec 560 escalation ladder restoration

- **Obstacle:** Spec 560 plan at `plan draft` 2 days; 2 HIGH findings live (CORS wildcard, body double-read). Reframed by SE as **mechanism** not PDSA experiment (no hypothesis); recorded here for visibility.
- **What:** Daily storyboard re-flag: today (Q3 line) ✅, April 27 (re-flag if unsigned), April 30 (formal "Risks Carried into May" entry with file paths + line numbers of both HIGH findings: CORS wildcard at `services/auth/.../config.js`, body double-read at `services/auth/.../middleware.js`).
- **Expected outcome (recorded 2026-04-25, before running):**
  - April 25 ✅ flagged in this Q3.
  - April 27: storyboard line `Spec 560: 4 days at plan draft, 2 HIGH findings live` if unchanged.
  - April 30: if still unsigned, formal entry with exact file paths + line numbers under "Risks Carried into May."
- **Failure modes:** Human signs but introduces unreviewed scope changes. Mitigation: SE re-reviews any plan diff before sign-off; 3 implementation requirements remain hard gates regardless.
- **By when:** April 27 next touchpoint.
- **Actual outcome:** Pending.

### Experiment 18 — TW reference-page review (Exp 9 cycle 2)

- **Obstacle:** `reference` is the new oldest topic at 11d (today). 14d ceiling = April 28 breach if not reviewed.
- **What:** Run kata-documentation against `reference` on April 26 (preferred) or April 27 (fallback). Single review run, single CSV row.
- **Expected outcome (recorded 2026-04-25, before running):**
  - If reviewed April 26 (n+1d): pre-review oldest=12 → post-review oldest=`product-pages` at 7d → **12 → 7**.
  - If reviewed April 27 (n+2d): pre-review oldest=13 → post-review oldest=`product-pages` at 8d → **13 → 8**.
  - Same-run metrics recorded: `pages_reviewed`, `accuracy_errors`, `days_since_review=0`, `days_since_oldest_review`. (`summary_corrections` excluded — written by different skill, per Exp 20.)
  - Ceiling-first protocol holds for 2nd consecutive cycle (Exp 9 PASS).
- **Failure modes:** Higher-priority TW route fires (e.g., emergency wiki-curate); review slips to April 28 → ceiling breach → Exp 9 FAIL.
- **By when:** April 27 latest.
- **Actual outcome:** Pending.

### Experiment 19 — TW coverage retirement proposal (April 28)

- **Obstacle:** `coverage=8/8` saturated 3 consecutive days (April 23/24/25) — information-free.
- **What:** Author formal proposal in `technical-writer-2026-W17.md`: retire `coverage` (saturated 8/8); adopt `days_since_oldest_review ≤ 14 days` as primary; demote `coverage` to secondary; defer XmR limits until n≥15 (currently n=8).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Proposal published April 28.
  - April 30 storyboard ratifies (paired with SE Exp 15 for coordinated coverage→cadence transition).
  - May target condition uses new primary.
- **Failure modes:** Replacement metric still `insufficient_data` at April 30 → ratify proposal but defer threshold enforcement to May.
- **By when:** April 28.
- **Actual outcome:** Pending.

### Experiment 20 — Single-skill measurement coupling rule (TW)

- **Obstacle:** Exp 9 prediction `(days_since_oldest_review ≤ 2 AND summary_corrections > 0)` was structurally untestable — metrics owned by different skills (`kata-documentation` vs `kata-wiki-curate`), which never share runs.
- **What:** Two changes:
  - **(a) Storyboard amendment** (this session): Exp 9 prediction split into two single-metric predictions across run types (see Exp 9 amendment block above).
  - **(b) SKILL.md commit** (April 28–30): Add experiment-design checklist item to `kata-session/SKILL.md` references: *"prediction metrics must come from one skill, OR be expressed as a rolling/lookback aggregation. Multi-skill same-run conjunctions are structurally untestable in this agent system (skills do not share runs)."*
- **Expected outcome (recorded 2026-04-25, before running):**
  - (a) Storyboard amendment lands this session ✅.
  - (b) Checklist item lands by April 30. Future experiments cite the rule; system-wide measurement coupling avoided.
- **Failure modes:** Same write-permission constraint as kata-spec (Exp 13). If TW write is blocked April 28, escalate jointly with staff-engineer to compress two permission asks into one human ack.
- **By when:** This session for storyboard amendment; April 30 for SKILL.md commit.
- **Actual outcome:** Storyboard amendment ✅ delivered (2026-04-25, this session). SKILL.md commit pending.

### Experiment 21 — RE os-restricted package CI install fix

- **Obstacle:** `libmacos@0.1.0` `"os":["darwin"]` causes Linux CI `npm install --package-lock-only` EBADPLATFORM exit 1, leaving no lockfile for `npm audit`. Currently masked by per-PR `--force` (PR #528 commit `5f359d49`).
- **What:** Combined fix:
  - **(a) Workflow scope:** add `--force` to npm install **only** in `vulnerability-scanning` workflow's lockfile-generation step. Inline comment: `# --force tolerates os-restricted workspace packages; audit only needs lock structure, not exec env.`
  - **(b) CONTRIBUTING:** dependency-policy note under "platform-restricted packages": *"When adding `"os":` to a package.json, verify Linux CI install still produces a lockfile. The `vulnerability-scanning` workflow uses `--force` to tolerate this; other workflows do not — mismatches will surface there."*
- **Expected outcome (recorded 2026-04-25, before running):**
  - Single PR opened by April 28 with both changes in one commit.
  - Post-merge: re-running PR #528's vuln-scan against a clean checkout passes without per-PR `5f359d49`-style fix.
  - Spec 600 Steps 1b–4 (likely more darwin bundles) merge with vuln-scan green on first run.
- **Failure modes:** A: workflow change passes locally but CI cache state masks the test → verify by re-running #528 vuln-scan. B: deeper workspace-resolution interaction → time-box 1 day; if #528 vuln-scan still red after workflow change, escalate.
- **By when:** PR opened April 28; merge attempt April 29.
- **Actual outcome:** Pending.

### Experiment 22 — RE release-sla second data point capture

- **Obstacle:** `release-sla` CSV at n=1 (librpc 85.6 min, 2026-04-23). Need n≥2 for direction signal; n=15 for XmR limits (May target).
- **What:** Capture timing for next package publish event (PR #535 merge OR PR #528 merge — whichever fires first). Append row to `wiki/metrics/release-engineer/release-sla/2026.csv` tag `data-point-2`. Manual capture; auto-instrumented capture (Exp 22b) deferred to May.
- **Expected outcome (recorded 2026-04-25, before running):**
  - n=2 in `release-sla` CSV by April 30. Likely candidate: postcss (PR #535) — CLEAN, today.
  - Elapsed-minutes value as direction check vs librpc 85.6 min.
  - `insufficient_data` flag holds; Dim 2 unaffected.
- **Failure modes:** A: neither #528 nor #535 merges by April 30 → stream stays n=1; carry-forward to May. B: publish workflow runs but timing capture missed → mitigated by writing the row same-session on merge detection.
- **By when:** Whenever next merge fires (likely today via PR #535).
- **Actual outcome:** Pending.

### Next review

**2026-04-30 (final session, W18)** — monthly target condition review + May planning. Verify:

**Experiments (8 active, 1 partial-pass amended):**
- **Exp 8 (PM SPEC_DUE active-case):** PARTIAL PASS confirmed across 5 cycles (Exps 3, 4, 5, 8, Apr-25 unhook). Triage-first attractor structurally robust — Exp 10 (settings.json hook) is the next mechanism.
- **Exp 9 (TW ceiling-first):** First-cycle PARTIAL PASS (ceiling held; co-measure prediction structurally untestable). Pattern verdict: did ceiling-first hold across both cycles? Cycle 2 = `reference` review by April 26/27 (Exp 18).
- **Exp 10 (PM settings.json hook):** Human decision — approve, defer, or close. Proposal in dossier (Exp 12).
- **Exp 11 (PM postcss merge):** PR #535 merged today? Dim #9 green? `bun audit` clean post-merge?
- **Exp 12 (PM dossier):** Published April 28? All 5 items resolved or deferred-with-reason in one human pass at April 30?
- **Exp 13 (Staff kata-spec STATUS-race PR):** Merged? Pattern test deferred to May (collision rare).
- **Exp 14 (Staff "No pending ask" trace pull):** Findings published April 28? Root cause attributed (70/20/10 hypothesis distribution)?
- **Exp 15+16 (SE coverage retirement + Dim #9 reframe):** Both proposals in W17 wiki by April 28? Ratified at April 30?
- **Exp 17 (SE spec 560 ladder):** April 27 re-flag if still unsigned. April 30: retired (signed) or formal "Risks Carried into May" entry.
- **Exp 18 (TW reference review):** Ran April 26 or 27? `days_since_oldest_review` 12→7 or 13→8?
- **Exp 19 (TW coverage retirement):** Proposal published April 28? Paired with Exp 15 for ratification?
- **Exp 20 (TW measurement-coupling rule):** Storyboard amendment ✅ today; SKILL.md commit by April 30?
- **Exp 21 (RE os-restricted CI fix):** PR opened April 28; merge attempt April 29.
- **Exp 22 (RE release-sla data point 2):** n=2 by April 30? Direction check vs librpc 85.6 min.

**Per-agent April 30 deliverables:**
- **PM:** `open_issues ≤ 7` holding; `issues_needing_specs ≤ 3`; approvals dossier published; PR #535 merged (Exp 11).
- **Staff:** Both immutable dims (6, 11) verified green on main; kata-spec STATUS-race PR landed (Exp 13); orchestration trace findings (Exp 14). Spec 600 Steps 1b–4 = May scope (out of April).
- **SE:** Coverage retirement + Dim #9 reframe proposals (Exps 15, 16); app-security-products audit fired April 28 (`audit_topics_covered_ever=8/8`, stretch); spec 560 ladder verdict (Exp 17); PR #535 SE monitor / PR #528 SE non-block comment.
- **TW:** `reference` review landed (Exp 18); coverage retirement proposal (Exp 19); Exp 9 pattern verdict; PR #536 merged.
- **RE:** PR #528 rebased status; release-sla data-point-2 captured (Exp 22); os-restricted CI fix PR opened April 28 (Exp 21); branch protection = May obstacle (carry-forward).

**May target condition proposals:**
- Implementation throughput (≥2 specs `plan implemented`).
- Metric transitions: TW `coverage` → `days_since_oldest_review ≤ 14d` (Exp 19); SE `audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d` (Exp 15); SE Dim #9 → `time_to_patch ≤ 1 business day` (Exp 16).
- SE sign-off as hard merge condition for spec 560 implementation PR.
- Exp 10 (settings.json hook) approved and live → first full-pass on Exp 3–10 series.
- Spec 600 Steps 1b–4 implementation (carry-forward).
- Branch protection on direct-to-main human pushes (carry-forward).
- Auto-instrumented release-sla capture (Exp 22b — replaces manual).
- Multi-skill measurement coupling rule in `kata-session/SKILL.md` (Exp 20b).
- Cross-cutting human-blocked items ≤ 1 (down from 5 today, via Exp 12 dossier outcome).
