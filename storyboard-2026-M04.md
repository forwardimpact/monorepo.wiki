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
| 2 | XmR baselines            | ≥3 metrics with sufficient data             | All agents         | ✅ PM 6 metrics sufficient_data (n=40+). RE confirmed 2026-04-23 (n=21-25 core metrics). |
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ 7 — Experiment 7 complete: #476 closed (PR #486), #477 closed (spec 580 removed fit-process-agents), #478 closed (spec 580 artifact), #335 closed by dickolsson. XmR: first-ever `point_below_lnpl` (LNPL=7.71) — process change confirmed. |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + #413 #419 #423 #425 #445 #446 #447 #448 #449 #450 #461 #462 #473 #480 #481 #482 #483 #484 #486 #493 #494 #495 #497 #498 |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (all summaries verified 2026-04-23) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | ✅ plan implemented — PRs #482 #483 merged 2026-04-22T06:56Z |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ 7/8 (app-security-libraries 2026-04-23, CLEAN; app-security-products planned 2026-04-24 → stretch 8/8) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 8/8 (cross-page-consistency 2026-04-22; getting-started 2026-04-23) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ 0 (CVE-2026-41650 patched PR #493; timing-safe HMAC PR #494) |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 0 days (librpc@v0.1.94 released 2026-04-23, security patch) |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | ✅ `plan implemented` — confirmed 2026-04-24 via live STATUS |

_Dim 6 updated 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged. STATUS advanced to `plan implemented`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 6 ✅⬇  | █▄▄▂▂▂▂▁▁▁▁▁▁ |
| product-manager   | backlog       | issues_needing_specs             | 2 ⬇   | ██████████▁▁▁▁ |
| product-manager   | backlog       | open_prs                         | 2     | ▅█▅▅▅▁▁▁▁▁▁▁▁ |
| product-manager   | backlog       | trivial_fixes_without_pr         | 0     | ▅▅▅▁▁▁██▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_design          | 0 ✅  | ▁█▁▁▁▁▁██▁█▁▁ |
| staff-engineer    | specs         | designs_in_progress              | 1     | ▁▁▅▅▅█▁▅▁▅▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▁▁▃▃▆▆█▃▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 1     | ▁▆▃▃▃█▃▃▃▆▆▃▃ |
| security-engineer | audit         | open_vulnerabilities             | 1 ⚠️  | █▁▁▁▁▁▁▁▁▁▁▁█ |
| security-engineer | audit         | audit_topics_covered_ever        | 7 ✅  | ▁▁▂▃▅▅▆▆▆▇▇██ |
| security-engineer | audit         | days_since_topic_audit           | 2     | ███▁▁▁▁▁▁▁▁▁▂ |
| technical-writer  | documentation | coverage                         | 8/8 ⚠️saturated | ▁▃▅▆▆█████ |
| technical-writer  | documentation | days_since_review                | 0 ⬇   | ▅▆█▁▁▁▁▁▁▃▁▁▁ |
| technical-writer  | documentation | days_since_oldest_review         | 11 ⬇  | ▁▁▁███▁ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6   | ████▁██████ |
| release-engineer  | release       | packages_with_unreleased_changes | 0     | ▁▁▁▁▁▁▁▁▁█▁▁▁ |
| release-engineer  | release       | open_prs_needing_rebase          | 0     | ▁▁▅▅█▁▁▂▂▂▁▁▁ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▂▁▅▂▁▁▁█▁▂▁▁▁ |

**XmR process limits (2026-04-24, storyboard-W17-day5-a2):**

_PM backlog (n=47, sufficient\_data):_ `open_issues`: x̄=9.49, UNPL=11.51, LNPL=7.47 — latest **6**, `point_below_lnpl` + `run_below` 9 points — process change sustained. `issues_needing_specs`: x̄ stable, latest **3** (#332 closed by Exp 8), run_below 22+ consecutive. `open_prs`: x̄=1.29, UNPL=3.27 — latest **2** (#460 + #528), `signals_present` (Apr 24 intra-day peak=5 was real Dependabot burst, deduplicates to 2). `trivial_fixes_without_pr`: x̄=0.47, latest 0.

_Staff-engineer specs (`backlog_awaiting_design` n=24, sufficient\_data):_ x̄=0.46, UNPL=1.38 — latest **0**, `signals_present`. `designs_in_progress` n=19, `predictable` (x̄=1.47). `backlog_awaiting_plan`: x̄=0.69, UNPL=2.11 — latest **0**. `backlog_awaiting_implementation` = **1** (specs 550/570/590/610/620 all `plan implemented`; only spec 600 at `plan approved`); `insufficient_data`. Spec 630 at `spec draft` — not yet in design queue.

_Release-engineer release (n=27–30, sufficient\_data):_ `open_prs_needing_rebase`: x̄=0.77, UNPL=3.15 — latest **0**, `signals_present`. `formatting_regressions_fixed`: x̄=0.93, UNPL=5.68 — latest **0**, `signals_present`. `packages_with_unreleased_changes`: x̄=2.00, UNPL=11.41 — latest **0** (last-row-per-day dedup; intra-day peak=38 was real batch release event, resolves to 0). `ci_status_green`: run_above 28 consecutive. `max_package_staleness_days`: x̄=0.33, UNPL=1.25 — latest 0, run_below.

_Security-engineer audit:_ `days_since_topic_audit`: x̄=3.60, UNPL=7.97 — latest **1** (n=15, first `sufficient_data` crossing), run_below 12 points — cadence holding. All other SE metrics: `insufficient_data`.

_Technical-writer documentation:_ all `insufficient_data`. `days_since_oldest_review` n=6 (latest 13, `insufficient_data`). `days_since_review` n≈15 — may have crossed threshold; formal XmR pass at April 30.

_IC coaching:_ all `insufficient_data` (n<15; records only at meetings).

**n dedup note:** fit-xmr computes on raw CSV rows, not unique calendar dates. State metrics use last-row-per-day dedup before formal analysis. Reference: `wiki/metrics/xmr-analysis-protocol.md`.

**New metrics (2026-04-24):** SE `days_since_topic_audit` crosses n=15 → first `sufficient_data` on SE audit stream.

**Last updated:** 2026-04-24 (storyboard-W17-day5-a2 — all five questions complete; current condition, XmR, and experiments updated; SPEC_DUE advanced to #432; Exp 9 + Exp 10 recorded)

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
- **Actual outcome:** Pending.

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

### Next review

**2026-04-30 (final session, W18)** — monthly target condition review + May planning. Verify:
- **Exp 8:** PARTIAL PASS adjudicated 2026-04-24. April 25 PM run (SPEC_DUE: #432, unhook) = new baseline. Check `specs_authored` in PM CSV.
- **Exp 9:** TW guides review April 24 = first execution. Pattern verdict: did ceiling-first hold across ≥2 cycles? Check `days_since_oldest_review` trend.
- **Exp 10:** Human decision — approve settings.json hook, defer, or close the path. Proposal documented above.
- **Staff:** spec 550 implementation (PR open or merged; `plan implemented`); #438 fix PR; spec 600 steps 1b–4 (after PR #528 unblocked); kata-spec STATUS-race gate in SKILL.md.
- **SE:** app-security-products audit (`audit_topics_covered_ever=8/8`, April 24); spec 560 human plan approval status; PR #528 vuln-scan green.
- **TW:** guides review landed (April 24); `days_since_oldest_review` ≤ 19; Exp 9 in storyboard confirmed.
- **RE:** PR #528 rebased and green; branch protection discussion for May; release SLA second data point.
- **PM:** `open_issues ≤ 7` holding; `issues_needing_specs` ≤ 3.
- **May target condition proposals:** implementation throughput (≥2 specs `plan implemented`); metric transitions (TW coverage → days_since_oldest_review; SE coverage → days_since_oldest_audit); SE sign-off as hard merge condition for 560/590; Exp 10 hook approved and live.
