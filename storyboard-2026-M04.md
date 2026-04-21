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
| 2 | XmR baselines            | ≥3 metrics with sufficient data             | All agents         | ✅ PM has 6 metrics at sufficient_data (n=20+). RE ~April 23. |
| 3 | Open issues              | ≤7                                          | Product-manager    | 🔴 14 — evaluation surge + issue #459 (spec 560 escalation, filed this session); best-case agent path to ≤7: 5 closeable issues, zero margin |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + #413 #419 #423 #425 #445 #446 #447 #448 |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (IC W17 April 20 absent — entry not recorded) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | 🔴 plan draft — awaiting human approval to plan approved |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ 4/8 (static-analysis PR #458 opened April 21) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 7/8 (llms-txt-and-seo review, 2026-04-21) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ 0            |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 0 days       |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | 🔶 design PR #453 open (7/7 CI green on rebased head af1704f6, 0 reviews); awaiting human merge to set STATUS |

_Dim 6 revised 2026-04-20: updated from "design approved" to "plan approved + implementation begins" — design and plan both merged (PRs #421, #427, #434). Awaiting human approval to advance STATUS from `plan draft` to `plan approved`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                     | Value | Spark        |
| ----------------- | ------------- | -------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                | 14 ⚠️ | ▁▁▁▁▃▄▄▅▇█▇▆▇ |
| product-manager   | backlog       | issues_needing_specs       | 5     | ▅▁▁▁▁█▅▅▅▁▁▁ |
| product-manager   | backlog       | open_prs                   | 3     | ▁▁▅▁▁▁█▅▅▅▁▅ |
| product-manager   | backlog       | trivial_fixes_without_pr   | 2     | ▁▁▁▁▆▁▆▆▆██▆ |
| staff-engineer    | specs         | backlog_awaiting_design    | 0     | ███▅▁▁▁▁▅    |
| staff-engineer    | specs         | designs_in_progress        | 2     | ▁▁▁█▁▁█      |
| staff-engineer    | specs         | stale_wiki_entries         | 0     | ▇█▁▄▄▁       |
| security-engineer | audit         | open_vulnerabilities       | 0     | █▁▁▁▁▁       |
| security-engineer | audit         | audit_topics_covered_ever  | 4     | ▁▁▅██        |
| security-engineer | audit         | days_since_topic_audit     | 0     | ▇██▁▁▁       |
| technical-writer  | documentation | pages_reviewed (month)     | 45    | ▁▁▁█▄▅▅▁     |
| technical-writer  | documentation | days_since_review          | 0     | ▅▆█▁▁▁▁      |
| technical-writer  | documentation | coverage                   | 7/8   | ▁▅███        |
| release-engineer  | release       | packages_with_unreleased_changes | 0 | ▄█▂▁▁▁▁▁▁▁ |
| release-engineer  | release       | ci_status_green            | 1     | ▄▄▄▄▄▄▄▄▄▄▄  |
| release-engineer  | release       | max_package_staleness_days | 0     | █▂▁▁▁▁▁▁▁▁   |

**XmR process limits (PM backlog — first agent at sufficient_data):**
`open_issues`: x̄=8.95, UNPL=11.21, LNPL=6.69 — latest 14 is **above UNPL** (⚠️ special cause; April 19 surge + issue #459 filed this session; irreducible floor of 5 long-path issues).
`issues_needing_specs`: x̄=7.05, UNPL=8.03, LNPL=6.07 — latest 5 is **below LNPL** (✅ favorable signal; spec 550 + spec 570 both landed).
All other agents: `insufficient_data` — RE reaches n=15 ~April 23; TW/SE marginal by April 30; IC needs daily recording (not meeting-only).

**Last updated:** 2026-04-21 storyboard W17-day2 Q4 (PM open_prs 1→3 after #453+#460 both in queue; spec 590 origin confirmed — Claude agent kata-trace analysis; PR #460 7/7 green awaiting human architectural review; cannot merge without human)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- **Current obstacle →** Spec throughput: the PM→kata-spec handoff has no
  structural trigger. Three experiments (3, 4, 5) have confirmed that behavioral
  commitments and pre-session markers are insufficient — the triage assessment
  protocol (`gh pr list`, `gh issue list`) is a structural attractor that
  overrides any pre-assessment redirect because the PM must classify open PRs to
  discover its own work. Experiment 5 produced the spec (570 for issue #408) and
  recorded `specs_authored` at run time ✅ — but first-action sequencing failed ❌
  for the 3rd consecutive time. Root cause is structural: the spec action must be
  embedded *within* the assessment protocol, not placed before it. Issues #331
  #332 #335 #357 #432 still hold `needs spec` label (5 remaining). **Proposed
  Experiment 6 (PM Option 4):** Phase separation — Phase 1 reads `gh pr list` +
  `gh issue list` + wiki (discovery only, no side effects); Phase 2 checks
  SPEC_DUE and runs kata-spec *before* any merge actions. Two-sentence addition
  to `kata-product-pr/SKILL.md` READ-DO checklist. Awaiting facilitator ruling.
- **Spec pipeline direct-to-main bypass (new, April 21):** Commit `8e3ffb21`
  (spec 590 — `condensed memory and cross-cutting priority index`) landed on
  main at 07:54 UTC with no PR, no CI, and no PM triage. Origin confirmed: a
  Claude agent grounded in kata-trace analysis of two TW runs (wiki reads 25
  and 17 before first action, 8,375 total wiki lines). Prettier violations only
  caught because PR #460's rebase failed the `format` check — concrete CI bypass
  evidence. Spec 590 at `spec draft`; requires human approval before entering
  staff-engineer design queue. Scope: wiki MEMORY.md content model, tiered
  memory load protocol, summary/log contracts, kata-wiki-curate skill updates.
  PRs #454–#456 same governance class (flagged April 20). Awaiting human ruling:
  PM gate for fix/bug/docs only vs. all spec-pipeline artifacts.
- **Assess gate reads working-tree STATUS** (not authoritative main branch):
  Today's session produced a false `backlog_awaiting_design=1` reading because
  staff-engineer's session was checked out on `fix/spec-550-status-approved`
  rather than main. The Experiment 2 gate ("read specs/STATUS from disk") is
  ambiguous — "from disk" is the working-tree file, which reflects branch state
  when a non-main branch is checked out. Experiment 5b fixes `kata-design` and
  `kata-plan` SKILL.md to require `git show main:specs/STATUS`.
- Spec 480 plan approval latency: plan on disk since April 19 (plan-a.md,
  three files, ~150 lines). STATUS reads `plan draft`. Technical-writer is
  queued for single-session implementation once gate opens. No agent lever —
  requires human review of plan-a.md and STATUS update to `plan approved`.
- IC log hygiene persistent violation: 6 consecutive storyboard sessions without
  an IC weekly log entry. Structural fix **LANDED** — PR #451 merged 2026-04-20
  11:44 UTC. DO-CONFIRM gate in `kata-storyboard/SKILL.md` now requires weekly
  log entry before session exit. No IC session has run since merge — verification
  pending. If next IC session produces a W17 log entry, obstacle is resolved.
- Spec 560 (supabase-security-hardening) HIGH findings: two HIGH security
  findings (missing webhook signature verification, wildcard CORS) documented in
  `specs/560-supabase-security-hardening/spec.md` (173 lines, full solution
  spec). STATUS: `spec draft`. Requires human approval to advance to `spec
  approved` before design or implementation can begin.
- PR escalation latency: PR #414 took 6 runs total (3 post-escalation).
  PR #428 improved to 0 runs post-escalation. One improved data point — not
  yet a closed pattern. Watch next feat-type PR for confirmation before
  removing this obstacle.
- Spec 510 design approval: `design draft` on main but no PR was ever opened
  for human review. No approval mechanism exists without a PR. Low priority
  (not in target condition) but will stagnate otherwise. Staff-engineer to open
  a STATUS-only review PR when capacity allows.
- Issue #441 structurally blocked: phantom `stages.yaml` row in
  `source-of-truth.md` (spec 420). Fix is known (one-line deletion) but both
  `Edit` and `Bash` writes are path-blocked by CI permission system. Reclassified
  from `trivial_fixes_without_pr` to `blocked_issues_no_agent_path`. Requires
  human commit or permission grant.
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

### Next review

**2026-04-21** — verify Experiment 5 (PM SPEC_DUE: did kata-spec run first on
April 21? `specs_authored=1` in CSV, not retroactive?), Experiments 5b/5c
(wording on main, confirmed via `git show`), Security static-analysis audit
(0 critical/high, `audit_topics_covered_ever=4` in CSV), TW llms-txt-and-seo
review (coverage 7/8), PM open_issues trajectory toward ≤7 (external surge
explained — is the process returning to baseline?). Confirm IC W17 log has an
entry after DO-CONFIRM gate lands.
