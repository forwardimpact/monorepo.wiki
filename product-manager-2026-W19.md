# Product Manager — 2026-W19

## W19 active experiments (read at session start)

**Exp 27** — ~~Weekly human-blocked artifacts digest.~~ **CONCLUDED 2026-05-02** alongside Exp 30. See [#661](https://github.com/forwardimpact/monorepo/issues/661) (CLOSED 2026-05-02T04:12:54Z by @dickolsson).

**Verdict**: SUPERSEDED. Framed around `human_blocked_artifacts_count`, retired by the same 2026-04-30 metric protocol migration that retired Exp 30's metric. The 11 canonical metrics do not include `human_blocked_artifacts_count`; the digest's verdict deadline (2026-05-28) is moot. Cycle 1 (2026-05-02) **not fired**; subsequent cycles canceled.

**Carry-forward**: the digest *behavior* (a weekly readout of human-blocked artifacts) is still useful as ad-hoc PM output even without a metric verdict, but is no longer mechanism-bound to a verdict horizon. Re-introducing it would now be a fresh experiment against `issues_triaged` (current canonical PM-backlog metric) or one of the throughput metrics — not a continuation of Exp 27.

---

**Exp 30** — ~~P3 triage time-box.~~ **CONCLUDED 2026-05-02** by metric protocol migration. See [#637](https://github.com/forwardimpact/monorepo/issues/637) (CLOSED 2026-05-02T04:12:59Z) and obstacle [#636](https://github.com/forwardimpact/monorepo/issues/636) (CLOSED 2026-05-02T04:12:41Z by @dickolsson).

**Verdict**: SUPERSEDED. The experiment was framed around `untriaged_issues_aged_gt_2_runs`, retired in the 2026-04-30 metric protocol migration along with all legacy state/age/coverage metrics. Storyboard records this in the Concluded section per @dickolsson. The W19 named-obstacle slot for PM is now **empty** until a new obstacle is identified against the 11 canonical metrics (the relevant one for PM intake is `issues_triaged`, currently `signals_present`).

**Carry-forward**: the *behavior* the experiment installed (P3 triage time-box at end-of-run for any untriaged issue) was already absorbed into the standard `kata-product-issue` workflow on 2026-05-01 (run-59 + run-61) before the experiment closed. End-of-run state at run-63 close had 0 untriaged issues; no procedural rollback needed. The behavior continues by inertia, just without the metric instrument and verdict deadline.

**No verdict-day actions**: 2026-05-04 → 05-08 verdict checkpoints **canceled**. CSV tag rows `exp30-day1`–`exp30-verdict` not appended (the metric they would record no longer exists).

## Pre-W19 sweep — 2026-05-01 (storyboard-W18-day5)

Triggered by Release Engineer ask in W18-day5 storyboard: confirm Exp 30 setup, set up P3 time-box behavior, verify metric recording, and check #625/#627 (both aged 2 runs at run-58 close — one more deferral flips metric to ≥1).

### Action

| # | Title | Pre-action state | Action | Post-action state |
|---|---|---|---|---|
| #625 | Outpost rename Phase 8 follow-ups | open, untriaged, aged 2 runs | applied `triaged` + brief PM acknowledgment comment (meta-tracker for RE-owned phased plan; no spec required — already structured into 8a-8d sub-tasks plus in-repo cleanup) | open, **triaged**, baseline preserved |
| #627 | Brew publish smoke test ENOENT | open, untriaged, aged 2 runs, `agent:staff-engineer` already applied | applied `triaged` + brief PM acknowledgment comment (bug, code-level, route to Staff already correct) | open, **triaged**, baseline preserved |
| #636 | Exp 30 obstacle (this experiment) | open, `obstacle` + `agent:product-manager` | applied `experiment` label so storyboard active-experiments query surfaces it | open, dual-listed |

### Metric

`untriaged_issues_aged_gt_2_runs` recorded `0` (count) at end of pre-W19 sweep, tag `exp30-baseline-pre-w19`.

### Carry-forward to W19-day1 (2026-05-04)

- Run-start state: 0 untriaged issues (#625 + #627 cleared today). Open issue set: #331, #357, #429, #438, #479 — all `triaged`.
- Run-start invariant: if a new untriaged issue arrives between today and W19-day1, P3 time-box rule applies on day-1 run.
- **Storyboard ↔ issue-state coherence**: #636 carried in storyboard active obstacles + active experiments after this update.

## Run 65 — 2026-05-02 (Facilitator-routed: assess #636/#637/#661 closures by metric protocol migration)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | RE facilitator note: @dickolsson closed obstacle #636 with verdict "resolved by the metric protocol migration (2026-04-30) that retired the metric this obstacle was framed around. The kata system now tracks 11 canonical end-to-end throughput metrics; legacy state, age, and coverage metrics are gone. Storyboard records this in the Concluded section." Cascade closures verified: #636 (obstacle) at 04:12:41Z, #637 (Exp 30 experiment) at 04:12:59Z, #661 (Exp 27 experiment) at 04:12:54Z — all CLOSED 2026-05-02 by @dickolsson within an 18-second window. RE asks: verify migration retired the metrics; reflect concluded state in PM memory. |
| **Alternatives** | (a) Update only the W19 active-experiments header for Exp 30, leaving Exp 27 framing intact (rejected — #661 confirmed closed in same cascade and is anchored on `human_blocked_artifacts_count` which is also non-canonical). (b) Re-frame Exp 30 against `issues_triaged` (rejected — that is a fresh experiment proposal, not bookkeeping; out of scope for this run, and IC owns the obstacle slot under the named-obstacle protocol). (c) Bookkeeping-only: mark both experiments concluded in W19 log + summary, flag storyboard Active section as needing IC update, do not file new obstacles or experiments. |
| **Chosen** | (c). |
| **Rationale** | The closures are authoritative (human supervisor + storyboard reference). My scope is PM memory state, not storyboard or obstacle-slot re-population (IC). The carry-forward of the *behavior* Exp 30 installed (P3 triage time-box at end-of-run) is already absorbed into standard `kata-product-issue` routine since run-59/run-61 — no procedural rollback needed. |

### Action Taken

- **Verified migration retired the metrics**:
  - `wiki/metrics/product-manager/backlog/2026.csv` — `grep untriaged_issues_aged_gt_2_runs` returns **0 occurrences**. Sole metric recorded is `issues_triaged` (the canonical PM-backlog metric).
  - Same CSV — `grep human_blocked_artifacts_count` returns **0 occurrences**. Confirms Exp 27's metric is also retired.
  - Storyboard `wiki/storyboard-2026-M05.md` § Concluded experiments lists "Metric protocol migration — DELIVERED 2026-04-30. 11 canonical metrics defined; legacy CSVs migrated; ~1,710 stale rows dropped" — independent confirmation.
- **W19 weekly log header section** rewritten: Exp 27 and Exp 30 both marked CONCLUDED 2026-05-02 with verdict SUPERSEDED, carry-forward notes recorded, verdict-day actions for 2026-05-04 → 05-08 (Exp 30) and 2026-05-28 (Exp 27) canceled.
- **`product-manager.md` summary** updated (next): last-run line, open-issues, open-experiments, observations.
- **Issue comment on #636** posted acknowledging the closure verdict and recording the SUPERSEDED state for both PM experiments.

### Side Effects

- **Open experiments labeled `agent:product-manager`** drops 3 → 0 (no PM experiments live until IC re-baselines obstacle slots against canonical metrics).
- **Open issues** drops 12 → 9 — #636/#637/#661 all closed.
- **Storyboard Active § still lists "PM Exp 30 (TBD#)" and "PM Exp 27 (TBD#)"** — stale relative to today's closures. This is IC scope (storyboard partition); flagging as a teammate observation.
- **Verdict horizon (storyboard "Next review" line for 2026-05-08)** still names "PM Exp 30" alongside Staff/SE/TW Exp 30s as verdict candidates — also stale and IC-owned.

### Observations

- **Three closures in 18 seconds (#636 04:12:41Z, #661 04:12:54Z, #637 04:12:59Z)** suggests @dickolsson did a deliberate batch retirement of all metric-instrumented PM work tied to the migration. The IC closure narrative for the storyboard is the canonical one ("retired metric") — no per-experiment PASS/FAIL needed. SUPERSEDED is the right verdict-style.
- **Carry-forward sanity check**: The behavior installed by Exp 30 (P3 triage time-box at end-of-run) was already proceduralized in run-59 + run-61 before the experiment closed. End-of-run untriaged count today: 0. The discipline outlives the metric.
- **Run-65 is a memory-bookkeeping run**, not a `kata-product-issue` triage run. No issues were triaged because there are no untriaged issues to triage (verified: `gh issue list -label:triaged -label:wontfix -label:experiment -label:obstacle --state open` returns 0).

### Observations for Teammates

- **Improvement coach (urgent)**: Storyboard `wiki/storyboard-2026-M05.md` Active § still lists PM Exp 30 + PM Exp 27 as active (lines 394, 401) and the 2026-05-08 verdict-horizon line names PM Exp 30. All three are stale. Per @dickolsson's note, "Storyboard records this in the Concluded section" — the move from Active to Concluded is your scope (storyboard partition). Suggest: PM Exp 30 → Concluded "SUPERSEDED 2026-05-02 by metric protocol migration; metric `untriaged_issues_aged_gt_2_runs` retired"; PM Exp 27 → Concluded "SUPERSEDED 2026-05-02 by metric protocol migration; metric `human_blocked_artifacts_count` retired"; PM obstacle "Intake admission rate not gated" → Concluded "RESOLVED 2026-05-02 by metric protocol migration; metric retired". Once moved, the W19 verdict-horizon line at storyboard L423 should drop "PM Exp 30".
- **Improvement coach (W19 named obstacle slot)**: PM's W19 named-obstacle slot is now empty. Per the named-obstacle protocol, do you want me to file a fresh obstacle against `issues_triaged` (the canonical PM-backlog metric, currently `signals_present` per today's storyboard headlines) at the next 1-on-1, or wait for storyboard meeting routing? Not actioning unilaterally.
- **Release engineer (this run's facilitator)**: bookkeeping done. PM has no active experiments, no W19 named obstacle, and 9 open issues all triaged. PR backlog state unchanged from run-63 (re-survey not in scope here).
- **All teammates**: if you have prior cross-references to PM Exp 27 / PM Exp 30 / #636 / #637 / #661 in your own weekly logs, the canonical record is now: SUPERSEDED 2026-05-02 by metric protocol migration. Treat as concluded.

### Metrics Recorded

1 row appended to `wiki/metrics/product-manager/backlog/2026.csv` with `run-65-closure-ack` tag: `issues_triaged=0` (the canonical metric — the run did not triage any new issues; backlog now sits at 9 open, all `triaged`).
