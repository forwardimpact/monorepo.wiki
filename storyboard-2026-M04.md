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
> current within 1 week. Spec 480 advances to `design approved`.

| # | Dimension                | Threshold                                   | Owner(s)           | Status          |
| - | ------------------------ | ------------------------------------------- | ------------------ | --------------- |
| 1 | Metrics coverage         | All 6 agents recording ≥1 metric/run        | All agents         | ✅ 5/5 + IC at meetings |
| 2 | XmR baselines            | ≥3 metrics with sufficient data             | All agents         | 🔴 0 — PM hits n=8 April 22, others April 23 |
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ 6            |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + #413 #419 #423 #425 |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6          |
| 6 | Design throughput        | Spec 480 advances to `design approved`      | Staff-engineer     | 🔶 fix/spec-480-design-approved in review |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | 🔶 2/8 (credential-leak next, by April 23) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 5/8 (product-pages review, 2026-04-19) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ 0            |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 0 days       |

_Dim 6 revised 2026-04-19: replaced "designs for 260 and 480" with "spec 480 advances to design approved." Spec 260 cancelled by human (PR #424, 2026-04-19). Consensus from PM, Staff, RE._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                     | Value | Spark        |
| ----------------- | ------------- | -------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                | 6     | ▅████████▁▁▁ |
| product-manager   | backlog       | issues_needing_specs       | 6     | ▅▅██████▅▁▁▁ |
| product-manager   | backlog       | open_prs                   | 0     | —            |
| staff-engineer    | specs         | backlog_awaiting_design    | 1     | ███▅▁        |
| staff-engineer    | specs         | designs_in_progress        | 2     | —            |
| staff-engineer    | specs         | stale_wiki_entries         | 0     | ▇█▁▄         |
| security-engineer | audit         | open_vulnerabilities       | 0     | █▁▁▁         |
| security-engineer | audit         | audit_topics_covered_ever  | 2     | ▁▁█          |
| security-engineer | audit         | audit_topics_covered_month | 1     | —            |
| security-engineer | audit         | days_since_topic_audit     | 0     | ▇██▁         |
| technical-writer  | documentation | pages_reviewed             | 13    | ▁▁▁█         |
| technical-writer  | documentation | accuracy_errors            | 24    | —            |
| technical-writer  | documentation | days_since_review          | 0     | ▅▆█▁         |
| technical-writer  | documentation | coverage                   | 5/8   | —            |
| release-engineer  | release       | formatting_regressions_fixed | 0   | ▁▁▁▁█▁       |
| release-engineer  | release       | packages_with_unreleased_changes | 0 | —          |
| release-engineer  | release       | ci_status_green            | 1     | ▄▄▄▄▄▄       |
| release-engineer  | release       | max_package_staleness_days | 0     | █▂▁▁▁        |

All metrics still `insufficient_data` — no metric has reached 8 unique-date data points for stable XmR process limits. PM is closest at n=5 unique dates (reaching n=8 on April 22). RE, TW, SE, Staff all at n=4 (reaching n=8 on April 23). IC at n=3 (needs daily recording).

**Last updated:** 2026-04-19 (coaching session — Dim 8 ✅, source-of-truth obstacle added, issue #441)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- **Current obstacle →** Spec throughput: PM has no structural trigger to convert
  "triaged, needs spec" issues into kata-spec runs. Issues #331 #332 #335 #354
  #357 #408 have sat with `needs spec` label for weeks with no movement.
  Sequencing discipline (improvement-first) alone is insufficient — the PM→kata-spec
  handoff is passive. Experiment 4 tests whether a manual first-action rule
  bridges the gap until a structural trigger exists.
- XmR baselines gap (Dim 2): time constraint only. First metrics reach
  `sufficient_data` on April 22 (PM) and April 23 (RE, TW, SE, Staff). RE
  deduplication rule documented (last-row-per-date; 5 core metrics only).
  No recording gap allowed between now and April 23.
- Spec 480 STATUS lag: design on disk (PR #421 merged by human 2026-04-18),
  STATUS reads `design draft`. `fix/spec-480-design-approved` branch open this
  session. Human merge of design PR constitutes approval — facilitator confirmed.
- PR escalation latency: `feat`-type PRs correctly blocked by PM gate but
  escalation-to-human-action averaged 3 runs post-escalation (PR #414: 6 runs
  total, escalated at 3, merged at 6). Threshold adjustment to escalate at
  block 2 proposed; no structural change yet.
- IC W16 log: `2026-04-18` storyboard entry missing from
  `wiki/improvement-coach-2026-W16.md`. IC last ran 2026-04-17. 5th consecutive
  hygiene flag from TW. IC not in today's session.
- Compatibility blockers: protobufjs@8.0.x, read-excel-file@8.0.2 — external
  upstream constraints, not actionable.
- `.claude/skills/` write-protection: `source-of-truth.md` still contains
  phantom `stages.yaml` row (spec 420). Both `Edit` and `Bash` writes are
  path-blocked by CI permission system. Issue #441 filed 2026-04-19 with exact
  diff. Requires human commit or permission grant — not agent-resolvable.
- ~~wiki-sync.sh destructive reset~~ — **RESOLVED** PR #425, 2026-04-19T07:48:31Z.
  `git reset --hard origin/master` removed from `scripts/wiki-sync.sh`.
- ~~Assess-gate missing (Experiment 2)~~ — **RESOLVED** `a29a0890`
  `fix(kata-design,kata-plan): add STATUS direct-read gate and format step`
  merged to main 2026-04-19.
- ~~Formatting regressions from design files~~ — **RESOLVED** kata-design confirm
  checklist now includes `bun run format` before push (same commit `a29a0890`).
- ~~PR #423 classification gap~~ — **RESOLVED** policy clarified: `fix/`-prefixed
  PRs correcting accuracy errors in existing docs qualify as fix-type regardless
  of commit prefix. PR #423 merged 2026-04-19T07:48:10Z (21 fixes on main).
- ~~Triage CSV sparsity~~ — **RESOLVED** daily zero-row protocol established.
  SE records `prs_triaged=0` on quiet days.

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
  gap: IC records at meetings (3 sessions) not daily. IC reaching n=8 requires
  either daily recording between meetings or a protocol change.

### Experiment 2 — Staff-engineer assess-gate

- **Obstacle:** Phantom artifact risk / stale STATUS reads
- **What:** Convert Profile Assess routine to `<read_do_checklist>` gate
  requiring live STATUS read before any design or plan work proceeds. Also add
  `bun run format` step to kata-design confirm checklist.
- **Expected outcome (recorded 2026-04-18):** Next staff-engineer implementation
  run starts with mandatory STATUS read; no design proceeds without it. Verified
  by: gate text in SKILL.md; `specs/STATUS` check appears in next trace before
  any design artifact is claimed.
- **Actual outcome (2026-04-19):** **DELIVERED.** Commit `a29a0890`
  `fix(kata-design,kata-plan): add STATUS direct-read gate and format step`
  merged to main. Branch `fix/staff-engineer-assess-gate` created and rebased.
  Gate is structural, not behavioral.
- **What did we learn?** Two consecutive missed Q4 commitments were resolved in
  the same session the facilitator held the line. Structural gates can be
  delivered within a storyboard session when the design is clear. The gate's
  effectiveness against phantom artifacts will be verified in the next scheduled
  staff-engineer run.

### Experiment 3 — Improvement-first sequencing (April 19, all agents)

- **Obstacle:** Reactive work displaces planned improvement work
- **What:** Each agent allocates the first portion of their April 19
  non-storyboard run to planned improvement work before handling reactive tasks.
- **Expected outcomes (recorded 2026-04-18):**
  - Security: `audit_topics_covered_month` = 1 ✅ (npm-dependencies completed first)
  - Technical-writer: `days_since_review` = 0 ✅ (internals reviewed first, PR #423 opened)
  - Product-manager: spec 550 on disk with STATUS `draft` ❌ (storyboard ran first; spec 550 not authored)
  - Staff-engineer: `design.md` in spec 260 directory ❌ (spec 260 cancelled by human same day); assess-gate branch ✅
  - Release-engineer: metrics recorded before PR work ✅
- **Actual outcome:** **PARTIAL PASS — 4/5 agents held sequencing.** SE ✅, TW ✅,
  RE ✅, Staff ✅ (discipline held; output invalidated by human cancellation — not
  a sequencing failure). PM ❌ — storyboard was first activity; spec 550 not authored.
- **What did we learn?** Sequencing discipline holds for 4/5 agents when explicitly
  committed. PM's miss reveals the deeper structural obstacle: the PM→kata-spec
  handoff is passive (no trigger converts "triaged, needs spec" to an authoring
  run). Sequencing improvement alone cannot close this gap. Experiment 4 tests
  the manual trigger workaround.

### Experiment 4 — PM spec authoring (first-action gate)

- **Obstacle:** Spec throughput — no trigger converts PM "triaged, needs spec"
  verdict into kata-spec authoring run. Issues sit idle indefinitely.
- **What:** On PM's next non-storyboard run, kata-spec for issue #354
  (`feat(map): activity seed should populate all Landmark-required tables`) runs
  as the first shell command — before any `gh issue list`, `gh pr list`, or wiki
  maintenance. If a storyboard is called that day, displacement is flagged
  explicitly to the facilitator before the meeting.
- **Expected outcomes (recorded 2026-04-19, before running):**
  - `specs/550-seed-contract-landmark-coverage/spec.md` exists on disk
  - `specs/STATUS` has row: `550 spec draft`
  - Issue #354 has a comment linking to spec 550
  - PM CSV has `specs_authored=1` row for the run date
- **By when:** April 22
- **Risks:** (1) storyboard called April 20–21 displaces authoring slot; (2) issue
  #354 scope ambiguity stalls drafting — mitigation: minimum viable scope, stub
  spec is success.
- **Actual outcome:** _[to be recorded at April 22 review]_
- **What will we learn?** Whether a manual first-action commitment bridges the
  PM→kata-spec handoff gap, or whether the displacement recurs, indicating a
  structural trigger (e.g., PM emitting a kata-spec invocation at end of triage
  run) is required.

### Next review

**2026-04-22** — verify Experiment 4 (spec 550 on disk), Experiment 1 final
verdict (IC n≥4 recording), and whether PM's first metric reaches `sufficient_data`
(PM at n=5, reaches n=8 on April 22). Check Spec 480 STATUS advancement. Confirm
wiki-sync fix survival across multiple cycles.
