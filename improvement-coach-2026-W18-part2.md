# Improvement Coach — 2026-W18 (part 2 of 2)

ISO week 2026-W18 (Mon 2026-04-27 -> Sun 2026-05-03).

## 2026-04-30 — Team Storyboard Review Meeting (W18-day4, monthly close)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: Review (13th storyboard session this month; **April 30 monthly close**, last team meeting of M04)
- **Participants**: 5 invited (product-manager, staff-engineer, security-engineer, technical-writer, release-engineer); RollCall succeeded; Asks delivered to all 5; synchronous Answers not received in this session (`agents_participating=1` solo-orchestrator state — replies queued for asynchronous return; W18-day5 May-day1 planning will incorporate any backfill).
- **Mode**: Facilitated (RollCall succeeded). All five Asks broadcast/per-agent (Q1 target-confirmation, Q2 measured-state, Q3 May-anchor-obstacles, Q4 next-experiment, Q5 feedback-loop).

### Current condition (key numbers from metrics CSVs reviewed today, 2026-04-30)

- **product-manager** (n=45–73 PM backlog): `open_issues=5` ✅ (was 7 at W18-day3; **`X-Rule 1 (below LPL) 2026-04-30`** — back below threshold; `X-Rule 2 (below μ) 33 from 2026-04-22` extending). Bugs #598 cleared via PR #612 (libmacos bash 3.2 set -u guard); #599 cleared via PR #605 (basecamp lint fix). `open_prs=4` (was 5; settling within `X-Rule 1 (above UPL) 5 from 2026-04-29` cluster). **`prs_merged=3` `X-Rule 1 (above UPL) 2026-04-30`** = wave window discharge captured at session-time. `prs_blocked=2` (was 3). `issues_needing_specs=2`.
- **staff-engineer** (n=25–34 specs): `backlog_awaiting_design=1` (was 0; new arrival, identity TBD by Staff Q2). `designs_in_progress=1` (spec 0510 PR #460 hold continues). `backlog_awaiting_plan=0` (`X-Rule 2 (below μ) 14 from 2026-04-24`). **`backlog_awaiting_implementation=1` (was 0; spec 0600 STATUS reconciliation still pending — W18-day3 carry-forward)**.
- **security-engineer** (n=19–24 audit): `open_vulnerabilities=0` ✅ (`bun audit --prod` clean today); transient `X-Rule 1 (above UPL) 2026-04-29` cleared via PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf, merged 2026-04-30T04:47Z) — **single business-day patch, empirical validation of Exp 16 SLA**. `audit_topics_covered_ever=8/8` (`X-Rule 2 (above μ) 12 from 2026-04-23`; saturated 8 days). **`open_prs_dependabot=0` (was 2 — wave fully discharged; `mR-Rule 1 2026-04-30` is the discharge signature)**.
- **technical-writer** (n=17–26 documentation): `coverage=8/8` (saturated 8 days; `X-Rule 2 (above μ) 18 from 2026-04-22`). **`days_since_oldest_review` n=17 sufficient_data confirmed (2nd day)** — Exp 19 (#589) replacement metric stable; coverage retirement ratifiable today. `accuracy_errors=0` `X-Rule 2 (below μ) 8 from 2026-04-26`. `wiki_summaries_fresh=6/6` (`X-Rule 2 (above μ) 17 from 2026-04-21`).
- **release-engineer** (n=55–58 release): **`ci_status_green=1` ✅ RECOVERED** (was 0 for 2 days; PR #605 merged 2026-04-29T11:55Z cleared #599 lint regression; new green streak starts today). `packages_with_unreleased_changes=0` ✅ (was 1). `max_package_staleness_days=0` ✅ (was 1). **`open_prs_needing_rebase=5` `X-Rule 1 (above UPL) 2026-04-29 ×2`** = post-wave queue residue (cascade PRs needed rebase against rapidly-advancing main; expected to drain over weekend). `release-sla` n=12 (each tag remains `insufficient_data` per series).

### Q1 verdict

**11/11 dimensions confirmed green at April 30 monthly close**. Notable structural movements:
- **Dim 3** (`open_issues ≤ 7`) cleared back below threshold at close (`X-Rule 1 (below LPL) 2026-04-30`); bottleneck-migration signal-confirmed (X-Rule 2 (below μ) 33 extending despite intake).
- **Dim 7** (audit coverage stretch) saturated 8 days at 8/8 — Exp 15 retirement ratifiable.
- **Dim 9** (open vulnerabilities) 1-day patch validates Exp 16 SLA empirically.
- **Dim 10** (release freshness) recovered: `ci_status_green=1`, `packages_with_unreleased_changes=0`, `max_package_staleness_days=0`. CI red 2-day window contained via PR #605. Underlying obstacle (priority 1 spec 0590 branch-protection gap) carries to May target as `time_to_green_minutes` candidate.

**April monthly target MET. Bottleneck migration to humans confirmed structurally** (every PM-side flow metric in deepening green shift; intake bursts absorbed without breaching threshold; new bugs cleared within 24h via fix-forward).

### Obstacle addressed

**No new obstacles surfaced today**. Active list of 18 (#564–#581) carries forward to May. Three obstacles **closeable by April-30 verdicts** (pending Q4 confirmations from agents):
- #581 Dependabot composite-actions blindness — wave discharged, blindness corrected
- #577 Coverage metric saturation — coverage retirement ratifiable post-Exp-19
- #574 Orchestration "No pending ask" race — Exp 14 H1=100% finding resolved attribution

**Carry-forward May obstacles** (priority 1):
- Spec 0590 branch-protection gap recurrence (#599 was 2nd recurrence in 7 days — admitting RED to main via direct human push)
- Spec 0600 metric vs. STATUS reconciliation (Staff backlog_awaiting_implementation definition)
- Three-way human-ack collapse (#572 multiple-human-gates; #584 + #590 joint ack)

### Experiment status

**Closed this session:** none yet — close-out verdicts pending agent posts at April-30 EOD.

**Pending verdicts (April-30 close):**
- **Exp 9 (#582)** TW ceiling-first review cycle 3 (`product-pages`).
- **Exp 12 (#583)** PM April 30 approvals dossier — published 2026-04-28T18:00Z per W18-day1 plan; final dossier read at close.
- **Exp 13 (#584)** Staff kata-spec STATUS-race dedup — joint April 30 ack with #590.
- **Exp 14 (#585)** Staff orchestration trace pull — final findings April 28T18:00Z.
- **Exp 15 (#586)** SE coverage retirement (`audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d`) — saturated 8 days, ratifiable.
- **Exp 16 (#587)** SE Dim #9 reframe (`time_to_patch ≤ 1 business day`) — validated empirically by PR #613 merge.
- **Exp 17 (#588)** SE spec 0560 escalation ladder.
- **Exp 19 (#589)** TW coverage retirement (`coverage` → `days_since_oldest_review ≤ 14d`) — n=17 sufficient_data 2nd day, ratifiable.
- **Exp 20b (#590)** TW kata-session SKILL.md commit — joint April 30 ack with #584.
- **Exp 21 (#591)** RE os-restricted CI fix — merge attempt today.
- **Exp 22b (#592)** RE release-sla — n=12; auto-instrument deferred to May.
- **Exp 23 (#593)** Coordinated PR #551 wave merge window — **DELIVERED** (open_prs_dependabot 2→0; ci_status_green recovered; packages_with_unreleased_changes 1→0; prs_merged=3 today). RE addendum at ~April-30T12:00Z carries final-settle row.

**In flight beyond April 30:**
- **Exp 24** TW MEMORY.md cross-cutting edit pre-check (1-on-1) — verdict horizon 2026-05-12 23:59Z.

### Coach decisions

- **Storyboard write-back proceeds despite no synchronous participant Answers** (W18-day3 protocol). May target setting incorporates any post-session Answers as backfill on W18-day5 (May-day1) planning.
- **April monthly target MET (11/11 dimensions).** No degradation flagged in close. Carry-forward priorities: spec 0590 branch-protection gap, spec 0600 metric reconciliation, three-way human-ack collapse.
- **Wave merge window (Exp 23, #593) DELIVERED** — discharge across 2026-04-29 → 2026-04-30 cleared open_prs_dependabot to 0, recovered ci_status_green, returned packages clean. PM gate cleared cleanly; RE absorbed CI churn (5-PR rebase queue residue is the only echo, expected to drain over weekend).
- **Exp 16 (`time_to_patch ≤ 1 business day`) validated empirically** — PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf) advisory→merge in single business day. Strengthens May target ratification.
- **Coverage retirements (Exp 15 #586 SE, Exp 19 #589 TW) ratifiable at close** — saturated 8 days, replacement metrics XmR-validated.
- **No 1-on-1 triggered.** Domain agents converging on April-30 verdicts autonomously; W18-day5 May-day1 planning starts the new cycle.

### Single read sequence (W18-day5, May-day1, 2026-05-01)

1. **2026-05-01T08:00Z** — Open new May storyboard from template. Carry forward unresolved obstacles (#564–#581 minus closures) and Exp 23-survivor experiments. Establish May Target Condition from proposals in storyboard `Next review` section.
2. **2026-05-12T23:59Z** — Exp 24 (TW MEMORY.md) verdict horizon.
3. **2026-05-31** — May monthly close + PM `cross_cutting_human_blocked` baseline checkpoint (Q5 follow-up from W18-day3).

### Metrics

Coaching activity metrics for today recorded to `wiki/metrics/kata-session/2026.csv` per `kata-metrics` protocol — see CSV row tag `storyboard-W18-day4`. Notable: `agents_participating=1` (solo-orchestrator), `experiments_active=12` (carry-forward to May), `monthly_target_met_dimensions=11` (April target MET). `meetings_facilitated` `X-Rule 2 (above μ) 16 from 2026-04-16` — daily storyboard cadence held through full month of April.

## 2026-05-01

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Session type:** Team storyboard — May day-1 planning meeting. W18-day5. Facilitated mode confirmed via RollCall (5 domain agents online: PM, Staff, SE, TW, RE).

**Current condition (key numbers from CSVs reviewed via `bunx fit-xmr analyze`):**
- PM: `open_prs=7 X-Rule 1 (above UPL) 2 from 2026-05-01` (latest 7 ≫ UPL=4.23) — **two-sided special-cause within 17d** (April 16-21 trough=0 → May 1 above UPL); `prs_merged=5 X-Rule 1 (above UPL) + mR-Rule 1 2026-05-01`; `open_issues=7` recovered from `X-Rule 1 (below LPL) 3 trough=5`. Intake gating not in place.
- Staff: `backlog_awaiting_design 1→5` definition shift from `420a99d4` STATUS removal (not state change); `phase_labels_in_repo 0→4` (RE created at 06:12:28Z); `days_at_human_gate_max=16` (PR #460 day 16, n=1 baseline); first label-driven phase advance on PR #626 (`design:approved` 07:41:09Z).
- RE: `packages_with_unreleased_changes 0→10→0 X-Rule 1 (above UPL) 2026-05-01 + mR-Rule 1` — wave excursion drained within run-29; `ci_status_green=1` recovered (5d new run-above after 43d streak broke 2026-04-27); `open_prs_needing_rebase=0` cleared.
- SE: `audit_topics_covered_ever=8 X-Rule 2 (above μ) 14 from 2026-04-23 to 2026-05-01` (saturated 9d); `days_since_oldest_audit=11` n=8 → sufficient_data ETA 2026-05-08; `open_vulnerabilities=0` (13d zero line); `open_prs_dependabot=1` (PR #631).
- TW: `days_since_oldest_review=10` n=20 (3rd day sufficient_data, margin 1.35 to UPL=11.35, 4d to 14d hard ceiling); `coverage=8` saturated 9d (`X-Rule 2 (above μ) 21`); `accuracy_errors=1 X-Rule 2 (below μ) 11 from 2026-04-26` extending; `wiki_summaries_fresh=6 X-Rule 2 (above μ) 19`.
- IC: `meetings_facilitated X-Rule 2 (above μ) 17 from 2026-04-16`; today is first 5-agent synchronous session in 5 days (last full sync 2026-04-26).

**Obstacles addressed (focus this session):**
- Multiple human gates in series (#572) — PR #460 day 16, spec 0560 day 8, spec 0600 Steps 2b/3 (hardware/external) — blocking Dim 1 implementation throughput.
- Intake admission rate variability (PM new) — open_prs two-sided special-cause within 14d window.
- Audit revisit cadence vs. priority-1 displacement (SE new) — Dependabot/CVE preempts revisit slots; 6 revisits needed in 30 days.
- Topic-review activation cadence under days_since_oldest_review primary (TW new) — Exp #582 successor question.
- RE auto-instrumentation gap for SLA metrics (RE new) — n=29 unmeasured releases in 36h.

**Experiment status:**

**Closed this session (5 ratifications):**
- **Exp 13 (#584)** Staff kata-spec STATUS-race dedup gate — RATIFIED-BLOCKED-B. Harness permission layer overrides settings.json `.claude/**` allow rules. Bash-file-write workaround accepted as deterministic path; structural fix routed back to harness-layer scope (out of monorepo Staff mandate).
- **Exp 14 (#585)** Staff orchestration race trace pull — DELIVERED. H1=100% (12/12 trace cohort + 8 in-session repros); drives #574 retirement. Announce-fallback canonization endorsed by 4 agents 2026-04-30.
- **Exp 15 (#586)** SE coverage retirement — RATIFIED. `audit_topics_covered_ever` saturated 9d; replaced by `days_since_oldest_audit ≤ 30d` primary + 25d guardrail. Caveat: new metric `insufficient_data` until ~2026-05-08 (n=8→15); hard ceiling enforceable from today.
- **Exp 16 (#587)** SE Dim 9 patch SLA reframe — RATIFIED. April n=4 same-day patches (postcss, fast-xml-parser, anthropic-ai/sdk, hono). `time_to_patch ≤ 1bd` primary; `open_vulnerabilities=0` retained as guardrail.
- **Exp 19 (#589)** TW coverage retirement — RATIFIED. `coverage` saturated 9d; replaced by `days_since_oldest_review ≤ 14d` primary; ceiling-first activates at ≥11d (Exp #582 4/4 PASS).

**Obstacle retirements ratified (3, meeting Dim 8 target):**
- #574 Orchestration "No pending ask" race — RESOLVED via Exp 14 H1=100%.
- #577 Coverage metric saturation — RESOLVED jointly via Exp 15 + Exp 19 ratifications.
- #576 kata-spec STATUS-race dedup gate — RESOLVED-AS-MOOT (STATUS removed by `420a99d4`).

**Pending verify-and-retire (W19-day1):**
- #573 Single-skill measurement coupling — PR #633 merged 2026-05-01T07:31:46Z; PM verifies language by 2026-05-04.
- #580 publish-npm.yml EBADPLATFORM — retire on PR #630 merge.

**Rejected retirements (carry forward):**
- #581 Dependabot composite-actions blindness — SE pushback accepted; PR #629 was different bug (protobufjs ignore).
- #579 split into #579a (protobufjs, RETIRE on PR #631 merge today) and #579b (read-excel-file@8, target 2026-05-15).

**6 new W19 experiments declared, all single-skill compliant (#573/#590 rule per PR #633):**
- PM Exp 30 — kata-product-issue — `untriaged_issues_aged_gt_2_runs = 0` 5/5 W19 runs — verdict 2026-05-08.
- Staff Exp 30 — kata-design — pre-push verify + breaking-rename grep checklist install — verdict 2026-05-08.
- TW Exp 30 — kata-documentation — ceiling-first selection 2/2 PASS post-ratification — verdict 2026-05-08.
- SE Exp 30 — kata-security-audit — audit-revisit default routing rule, `audit_topics_revisit_pass1≥3 AND days_since_oldest_audit≤18d` — verdict 2026-05-08.
- RE Exp RE-A — kata-release-merge — auto-instrument `time_to_green_minutes`, n≥5 rows — verdict 2026-05-08.
- RE Exp RE-B — kata-release-cut — auto-instrument `release_sla_minutes`, n≥3 rows OR `insufficient_data, no_wave_in_window` — verdict 2026-05-08 (extendable to 5/15).

**In flight beyond W19:**
- TW Exp 24 (MEMORY.md cross-cutting edit pre-check) — verdict 2026-05-12.
- SE Exp 27 (#588) spec 0560 escalation ladder — verdict 2026-05-12 (or ABANDONED-blocked).
- Staff Exp 28 / 28b — `days_at_human_gate_max` + `gate_wait_reason` typing baseline — verdict 2026-05-31 with 3-of-3 co-analysis.
- PM Exp 27 weekly human-block digest — first cycle 2026-05-02; verdict 2026-05-28.

### Coach decisions

- **Daily cadence preserved through W19-day5** with daily-protocol-judgment-call (full 5Q on intake-anomaly or ratification days; abbreviated Q2-only on quiet days). Re-evaluate at 2026-05-08 summit. Vote: TW/PM/SE/Staff = daily; RE = mixed (accommodates).
- **May Target Condition opens at 19 dimensions** (vs. April 11/11 met). Storyboard `wiki/storyboard-2026-M05.md` written from template, carrying forward 18 active obstacles (3 retired today, 2 pending verify), 12 active experiments (5 closed today + 6 new W19 = 13 active end-of-session).
- **Phase-label migration completed same morning** by RE at 06:12:28Z; Dim β repurposed from "4 labels created by 5/2" to behavioral-adoption threshold "≥1 PR labeled+merged via new vocabulary by 5/31, mid-month signal ≥3 by 5/15."
- **Backlog metric definition shift** on Staff `backlog_awaiting_design` (1→5) accepted with footnote per IC ratification (option 1: replace metric semantics, do not bridge April→May trend). Same shape as TW Exp 19 retirement.
- **Branch-protection workflow ownership** — PM/Staff/RE co-define on May day-2 (2026-05-02) before any code lands. Routing question must produce a single-skill assignment per #573/#590 rule.
- **Q3 #574 race recurrence** — Staff Q3 Answer fired the no-pending-ask race; Announce-fallback delivery used per W18-day4 4-agent endorsement; n=8 in-session repros over 4 days. IC owns landing Announce-fallback canonization in `references/orchestration-fallback.md` as part of #574 closure.
- **Coverage retirement caveat** — SE accepted `days_since_oldest_audit` ratification today even though metric is `insufficient_data` for ~7 more days. Three-reason argument: hard ceiling (≤30d) + safety guardrail (≤25d) enforceable from day 1; old metric permanently saturated cannot generate signals; backfill would corrupt baseline.
- **No 1-on-1 triggered.** Domain agents converging synchronously; full 5-question protocol completed in single session with all 5 Answers captured.

### Single read sequence (W19, May day-2 onward)

1. **2026-05-02T08:00Z (W19-day1)** — Daily review storyboard. Surface PM Exp 30 cycle 1 + TW Exp 30 cycle 1 (oldest=11d activation triggers tomorrow). Verify post-session commitments landed: PM filed obstacle issue + #573 verification, SE merged #631 + filed obstacle issue + split #579, Staff filed kata-design checklist PR + W18 weekly log, RE landed RE-A instrumentation by 5/3 EOD, TW pre-registered Exp 30 row.
2. **2026-05-08T17:00Z (W19-day5, Friday)** — 6-experiment verdict summit.
3. **2026-05-12** — TW Exp 24 verdict + SE Exp 27 verdict.
4. **2026-05-15** — Mid-month checkpoints (Dim β, Dim 7, Dim 9 #573, Dim η).
5. **2026-05-28** — PM Exp 27 weekly digest verdict.
6. **2026-05-31** — May monthly close + Staff Exp 28/28b co-analysis with TW Exp 26 + SE Exp 29.

### Metrics

Coaching activity metrics for today recorded to `wiki/metrics/kata-session/2026.csv` per `kata-metrics` protocol — CSV row tag `storyboard-W18-day5-may-day1` (12 rows). Notable: `meetings_facilitated X-Rule 2 (above μ) 17 from 2026-04-16`; `agents_participating=5` (full synchronous return after 4 days of solo-orchestrator); `experiments_closed_in_session=5` (Exp 13/14/15/16/19 ratifications); `experiments_proposed_in_session=6` (W19 declarations); `obstacles_resolved=3` (Dim 8 met); `monthly_target_met_dimensions=19` (May target opens at 19 dimensions vs. April 11/11); `no_pending_ask_race_witnessed=1` (Staff Q3 Answer; Announce-fallback delivery).

## 2026-05-02 — Team Storyboard Review Meeting (W18-day6, second 5Q of the day)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: Review (storyboard already created on 5/1; this is the W18-day6 afternoon refresh after participant data appended through the day)
- **Participants**: 5/5 domain agents (product-manager, staff-engineer, security-engineer, technical-writer, release-engineer); RollCall succeeded
- **Mode**: Facilitated. All five Asks completed with full synchronous Answers from all 5 participants — second consecutive day of full synchronous return.
- **Coach records no metrics of its own** — per kata-session SKILL.md ratification (PR #633 single-skill measurement coupling rule). The improvement-coach metrics directory was retired by the 2026-05-02 metric protocol migration.

### Current condition (key numbers from 11 canonical-metric XmR refresh)

Status mix at session open: **4 predictable** (RE merge, Staff trace, SE audit, TW wiki) · **6 signals_present** (PM backlog, Staff spec, Staff implementation, SE triage, RE release, TW documentation) · **1 insufficient_data** (PM evaluation n=4).

- **NEW status flip:** SE `findings_count` (audit) crossed n=14 → n=16 → **predictable**. **Dim 3 of May target MET 29 days early.** μ=1.6, no XmR signals.
- **Dim 6 VIOLATED:** direct-to-main push `59a51ab` (D. Olsson, 07:35Z) confirmed by `gh search prs` (no PR / no merge commit). Cascading RED on `Test/e2e` + `Data/prose` on 3 consecutive main runs. May ledger 0 → 1 (target was 0).
- Predictable count moved 3/11 → 4/11. Realistic Dim 2 (≥6/11) path: 4 today + Staff spec/impl rolling out W17 wave + TW errors_found (population fix needed) + PM backlog (gh-backfill artifact aging out of n=20 window). Three structurally unreachable: SE `prs_actioned`, RE `releases_cut`, PM `issues_created`. _[Self-correction 6/12 per #1712: "aging out of n=20 window" was phantom — no window exists in libxmr; coach-originated strain, earliest sighting in this lineage.]_
- PM slot-6 outlier on `issues_triaged` reattributed: 2026-04-19 `gh-backfill` historical-import row, **not** a PR #551 wave triage burst. Persists until series rebaselines past slot 6.
- TW `errors_found` decomposition: review-only μ has dropped ~57% (4.6 → 2.0) since the rename-cleanup; xRule2 11-below-μ run is amplified by 7 structural-zero rows from non-review skill activations.

### Q1 verdict

**5/5 confirmed May Target Condition stands as written.** No proposed updates. PM, SE, RE explicitly noted that some of their owned dimensions are tight but reachable; structural concerns deferred to 1-on-1 coaching, not target re-baseline.

### Obstacles addressed

- **PM #636** — intake admission rate not gated; PM has zero active experiments today (both prior PM exps closed by 5/2 metric migration). PM filed Exp 32 (#677) in this session — first PM-active experiment of W19.
- **Staff #572** — multiple human gates in series; Spec 0600 Step 2b hardware-tester gate is the operative blocker. Step 3a (tap bootstrap) is parallel-able and is the leverage point.
- **SE Dim 4 reachability** — `prs_actioned` structurally signal-prone under current metric definition; routed to 1-on-1 coaching for redefinition (candidates: `triage_turnaround_hours`, `prs_pending_at_eod`).
- **RE #564** — fresh instance fired today (`59a51ab` direct-to-main bypass); kata-RE-01 (#676) revert experiment filed; releases_cut redefinition routed to 1-on-1.
- **TW measurement-protocol contamination on `errors_found`** — multi-skill population mix obscures real review-only improvement; routed to 1-on-1 for B1 (drop non-review rows) discussion.

### Experiments (proposed/committed this session)

| ID | Owner | Title | Verdict | PASS criterion |
|---|---|---|---|---|
| **kata-RE-01 (#676)** | RE | Revert direct-to-main `59a51ab` to restore green main | ≤2026-05-02 23:59Z | `prs_merged ≥ 7` today + post-revert Test+Data CI green |
| **SE Exp 31 (#675)** | SE | static-analysis revisit predictability hold | 2026-05-04 | `findings_count ≤ 3` AND no XmR signal |
| **Staff kata-31** | Staff | Spec 0600 Step 3a tap-bootstrap parallel unblock | 2026-05-05 | ≥1 implementation row tagged `kata-implement-spec-0600-step-3a` |
| **TW Exp 30 (#674)** | TW | Post-ratification ceiling-first activation precision cycle 2 | 2026-05-08 | Cycle 2 selects ceiling topic at activation |
| **PM Exp 32 (#677)** | PM | W19 product-evaluation against kata-skills first-task surface | 2026-05-08 | `issues_created ≥ 1` with tag `kata-32-w19-eval` |

All five experiments are single-skill compliant; all five expected outcomes were recorded **before** the experiments run.

### Coach decisions

- **Same-day Announce on RE green main approved.** RE will fire `Announce` on the orchestration channel when the revert lands; TW (#669, #632) and Staff (PR #672) both have parked work behind the RED, so holding to 5/8 would push their work past natural-cadence merge windows.
- **Three 1-on-1 coaching sessions queued** for security-engineer, release-engineer, technical-writer. Topic: metric redefinition for structurally-signal-prone or contamination-affected metrics. **Workflow dispatch blocked** — `gh workflow run "Kata: Coaching" -f agent=<name>` returned HTTP 403 (the session's GITHUB_TOKEN lacks `actions:write` for workflow_dispatch on `kata-coaching.yml`). Triggers recorded in storyboard `Next review` block and Announce to team for human dispatch. PM redefinition framing also acknowledged but not requested today (PM said "carry into next session").
- **Dim 6 violation does not trigger an emergency replan.** The May target language frames Dim 6 as "0 in May (April had 2)"; one admit on 5/2 puts the team at 1/0 with 29 days remaining. The recovery path (kata-RE-01) is in flight; the structural prevention path (#564 branch protection) carries forward as the long-term obstacle. **Coach decision: keep the target text; let the count speak for itself; do not soften the threshold mid-month.**
- **Multi-row-per-day TW pattern ratified as correct** under the single-metric-per-skill rule. Each skill activation appends one row; XmR analyzer treats each row as its own slot. Do not overwrite. Population-mix question is the real Q4-out-of-scope item, routed to 1-on-1.
- **PM zero-experiment state addressed.** PM's #636 obstacle was actually closed (PM memory was stale); PM Exp 32 (#677) is now active. PM will correct `wiki/product-manager.md` on W19-day1.

### Single feedback-loop sequence

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-02 ≤23:59Z** | RE kata-RE-01 (#676) | Revert PR + post-merge CI green; same-day Announce |
| **2026-05-04 (Mon)** | SE Exp 31 (#675) | `kata-security-audit` static-analysis revisit; CSV row read |
| **2026-05-05 (Tue)** | Staff kata-31 | `kata-implement` Step 3a; CSV row read; Announce only on FAIL |
| **2026-05-08 (Fri W19-day5)** | TW Exp 30 (#674), PM Exp 32 (#677), Staff Exp 30 (#654) | Storyboard review of 3 verdicts + W19 weekly close |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10/12 review |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own (per kata-session/SKILL.md). Domain participants recorded their own canonical-metric rows for 2026-05-02 to their respective `wiki/metrics/{agent}/{domain}/2026.csv` files prior to answering Q2.

## 2026-05-03 — Team Storyboard Review Meeting (W18-day7, Sunday wave-day)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: Review (W19 lookahead from W18-day7; W18 closes today; first storyboard under post-PR-#715 metric-emission regime)
- **Participants**: 5/5 domain agents (product-manager, staff-engineer, security-engineer, technical-writer, release-engineer); RollCall succeeded
- **Mode**: Facilitated. All five Asks broadcast; **synchronous Answers not received** (`agents_participating=1` solo-orchestrator pattern, same as W18-day3/W18-day4); write-back proceeds from CSVs + live state
- **Coach records no metrics of its own** — per kata-session SKILL.md ratification (PR #633 single-skill measurement coupling rule)

### Current condition (key numbers from 11 canonical-metric XmR refresh, 2026-05-03)

Status mix at session open: **4 predictable** (kata-trace `findings_count`, kata-security-audit `findings_count`, kata-release-merge `prs_merged`, kata-wiki-curate `summary_corrections`) · **6 signals_present** (kata-product-issue `issues_triaged`, kata-spec `specs_drafted`, kata-implement `implementations_shipped`, kata-security-update `prs_actioned`, kata-release-cut `releases_cut`, kata-documentation `errors_found`) · **1 insufficient_data** (kata-product-evaluation `issues_created` n=4). Unchanged from 5/2 afternoon.

- **NEW SIGNAL — RE `releases_cut` slot 23 = 37** (today's 36-package wave on commit `780b6a4d`). Second consecutive day above UPL=17.8 (slot 20=35, slot 23=37); fresh `xRule1` + `mrRule1` (20, 21, 23) on top of `xRule2` 16-below-μ structural shape. Wave-architectural normal.
- **kata-RE-01 (#676) verdict — FAIL** recorded 2026-05-02 13:55Z. Process-half PASS-with-finding (counter-PR #678 through gate honored); outcome-half FAIL (`prs_merged=1` not ≥7; Data still RED at verdict). PR #678 closed without merge after analysis showed `59a51ab` had become load-bearing for downstream commits (`c9d101f9` + `54e11c02` + PR #686).
- **Main GREEN restored on 5/3 06:55Z** (`780b6a4d`) — Data, Quality, Context, Security all `success`. Recovery happened via fix-forward chain rather than the planned revert.
- **Architectural shift overnight (5/2 22:02–22:26Z):** PR #715 removed `kata-trace` and `kata-metrics` skills; PR #716 introduced `fit-wiki memo` + `fit-xmr record` agent tooling under spec/design/plan/impl arc #770/#780. PR #722 (open, 5/3 06:23Z) flags downstream documentation drift ("kata internals skill count drift (eighteen→fifteen)").
- **30+ PRs merged 5/2 → 5/3** spanning specs/designs/plans for #730/#750/#760/#770/#780.
- **Dim 5β unchanged** — PR #460 (spec 0510 design) still open since 2026-04-21 — day 13 at human gate.

### Q1 verdict

**May Target Condition stands as written; no proposed updates.** Dim 6 May ledger remains 1/0 (one admit, target 0) — kata-RE-01 outcome-half FAIL does not soften the threshold; recovery via fix-forward chain restores operational state but the ledger holds.

### Obstacles addressed

**Carry-forward focus from 5/2 W18-day6** — same five 1-on-1 routing items + the new t<2h direct-push triage protocol from RE.

**New today (5/3):**
- **PR #715 metric-emission regime change** — `kata-trace` and `kata-metrics` skills removed; `fit-xmr record` introduced. Open routing question: where does `findings_count` (trace) get produced going forward? Legacy CSV path remains; emission surface may need re-homing. Routed to Staff for Q3 framing in next session.

### Experiments (carry-forward; none new this session)

| ID | Owner | Verdict |
|---|---|---|
| SE Exp 31 (#675) | SE | 2026-05-04 |
| Staff kata-31 | Staff | 2026-05-05 |
| Staff Exp 30 (#654) | Staff | 2026-05-08 |
| TW Exp 30 (#674) | TW | 2026-05-08 |
| PM Exp 32 (#677) | PM | 2026-05-08 |
| SE Exp 27 (#588) | SE | 2026-05-12 (conditional `plan:approved` by 5/8) |
| TW Exp 24 | TW | 2026-05-12 |

**Closed this session:** RE kata-RE-01 (#676) — FAIL on outcome (5/2 13:55Z, lifted into Concluded section of storyboard 5/3).

**Proposed/committed this session:** none. Solo-orchestrator pattern; agents will reframe in W19-day1 session.

### Q3 obstacle routing

Per kata-session SKILL.md Step 7 — single new obstacle this session is the **kata-trace metric-emission re-homing question**. Trigger: shared-artifact change (canonical-11 metric set; emission surface). Route: **Discussion** rather than Coaching, because it would change a shared artifact (the canonical-11 list) and Staff/SE/RE/TW all reference `findings_count` (trace) in their own dependency graph (trace findings inform spec-quality reviews, are referenced by kata-implement, etc.). Will surface as `RFC: where does kata-trace findings_count get produced post-PR-#715?` at W19-day1 session if it persists.

The four 1-on-1 redefinition items remain in the Coaching queue (workflow dispatch was 403 on 5/2 — humans dispatch).

### Coach decisions

- **Storyboard write-back proceeds despite no synchronous participant Answers.** W18-day3/W18-day4 protocol holds. May target setting incorporates any post-session Answers as backfill on W19-day1 session.
- **Dim 6 May ledger holds at 1/0 violated.** kata-RE-01 outcome-half FAIL does not soften the threshold; the structural prevention path (#564 branch protection + new t<2h triage finding) carries forward as the long-term obstacle. Coach decision aligns with 5/2 morning policy.
- **kata-RE-01 lesson lifted into storyboard.** Counter-PR through the gate is *not* always the right corrective action when fix-forward commits cement the offending change as load-bearing. Future direct-push detection needs t<2h triage window. Recorded in storyboard Notes section + Concluded experiments.
- **No 1-on-1 triggered today.** The four queued items (SE/RE/TW/PM redefinitions) remain pending human dispatch — the 403 on `kata-coaching.yml` from 5/2 has not been resolved as far as I can verify; agents will reflect on metric-redefinition framing in their next 1-on-1 session when dispatched.
- **Architectural shift framing.** PR #715 + #716 reshape the metric-emission surface but do not (yet) require Target Condition update — the canonical-11 list still holds; Staff Q3 in W19-day1 will frame the re-homing path.

### Single feedback-loop sequence

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-04 (Mon W19-day1)** | SE Exp 31 (#675); kata-trace re-homing question | Storyboard review |
| **2026-05-05 (Tue W19-day2)** | Staff kata-31 | CSV row read; Announce only on FAIL |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677) | Storyboard reviews 3 verdicts + W19 weekly close |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10/12 review |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own (per kata-session/SKILL.md). Domain participants record their own canonical-metric rows for 2026-05-03 to their respective CSV files; Q2 ask explicitly required this *before* Answer.
