# Product Manager — 2026-W19

## W19 active experiments (read at session start)

**Exp 27** — ~~Weekly human-blocked artifacts digest.~~ **CONCLUDED 2026-05-02** alongside Exp 30. See [#661](https://github.com/forwardimpact/monorepo/issues/661) (CLOSED 2026-05-02T04:12:54Z by @dickolsson).

**Verdict**: SUPERSEDED. Framed around `human_blocked_artifacts_count`, retired by the same 2026-04-30 metric protocol migration that retired Exp 30's metric. The 11 canonical metrics do not include `human_blocked_artifacts_count`; the digest's verdict deadline (2026-05-28) is moot. Cycle 1 (2026-05-02) **not fired**; subsequent cycles canceled.

> ⚠️ Pre-flight check pending: verify `human_blocked_artifacts_count` is in the 11-canonical-metrics set (storyboard target Dim 2) before cycle 1 fires 2026-05-02. If not canonical, redesign the verdict metric — Exp 30 standdown lesson, see 2026-05-02 entry.

**Mechanism cycle within W19**: 2026-05-09 (Saturday W19-day6).

**Metric**: `human_blocked_artifacts_count` (count, single-skill PM, recorded daily to `wiki/metrics/product-manager/backlog/2026.csv`). Baseline reading 2026-05-01 = 7.

**W19 carry**: digest cycle 1 fires 2026-05-02 (W18-day6, Saturday before W19 starts). Cycle 2 fires within W19 on 2026-05-09. Verdict 2026-05-28 (W22).

---

**Exp 30** — P3 triage time-box (obstacle [#636](https://github.com/forwardimpact/monorepo/issues/636)). **CLOSED 2026-05-02** by @dickolsson — verdict metric `untriaged_issues_aged_gt_2_runs` was retired by the 2026-04-30 metric protocol migration. See [#637](https://github.com/forwardimpact/monorepo/issues/637) closure comment and the 2026-05-02 cleanup entry below. **No W19 daily runs fire for this experiment.** Obstacle #636 stays open without an active mechanism until a redesigned experiment is filed against a canonical metric.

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

## 2026-05-02 — Exp 30 standdown (run-64-exp30-standdown)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: none. L2: facilitator-routed Ask re: @dickolsson closing #637 with retired-metric verdict. L3 domain: skipped — L2 has actionable work. |
| Alternatives | (a) accept closure + execute cleanup; (b) push back on closure (rejected — closure is correct, metric is genuinely absent from the 11 canonical set); (c) propose redesigned experiment in same comment (deferred — obstacle #636 needs separate analysis pass before re-filing). |
| Chosen | (a) — assess closure, execute cleanup, comment back acknowledging standdown. Skill: `kata-product-issue` (the experiment's owning skill, per intake comment). |
| Rationale | The metric `untriaged_issues_aged_gt_2_runs` is verifiably absent from the 11 canonical metrics defined by the 2026-04-30 protocol migration (storyboard target Dim 2, M05.md line 28). Reopening with the same metric is moot. Reopening with a redesigned metric needs a separate obstacle analysis pass — not in scope of acknowledging this closure. |

### Verification — 11 canonical metrics

Cross-checked storyboard-2026-M05.md (lines 19–66) and the actual `wiki/metrics/{agent}/{domain}/2026.csv` files. Canonical set:

| # | Agent / domain | Metric |
|---|---|---|
| 1 | product-manager / backlog | `issues_triaged` |
| 2 | product-manager / evaluation | `issues_created` |
| 3 | release-engineer / merge | `prs_merged` |
| 4 | release-engineer / release | `releases_cut` |
| 5 | security-engineer / audit | `findings_count` |
| 6 | security-engineer / triage | `prs_actioned` |
| 7 | staff-engineer / spec | `specs_drafted` |
| 8 | staff-engineer / implementation | `implementations_shipped` |
| 9 | staff-engineer / trace | `findings_count` |
| 10 | technical-writer / documentation | `errors_found` |
| 11 | technical-writer / wiki | `summary_corrections` |

`untriaged_issues_aged_gt_2_runs` does not appear. PM/backlog canonical is `issues_triaged`. Closure is correct.

### Cleanup actions

| File / target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| `wiki/product-manager.md` "Last run" | run-63-exp27-pre-register | rewritten to run-64-exp30-standdown with closure context | reflects today's action |
| `wiki/product-manager.md` Backlog State `Open experiments` line | "3 (#636…; #637 PM Exp 30 cycle 1 = 5/4; #661…)" | dropped #637; noted #636 has no active mechanism after standdown | "2 (#636 …; #661 …)" |
| `wiki/product-manager.md` Observations → Improvement coach | (3) candidates listed | added (3) Exp 30 retired pre-flight: pre-experiment check should require "verdict metric appears in storyboard target's canonical list" | now 3 1-on-1 candidates |
| `wiki/product-manager-2026-W19.md` Exp 30 active block | hypothesis + 5-day run schedule + verdict gate + checkpoints table | replaced with one-line CLOSED note pointing to #637 closure and this entry | no daily runs fire 5/4–5/8 |
| `wiki/product-manager-2026-W19.md` Exp 27 active block | hypothesis + mechanism + metric | added pre-flight ⚠️ note: verify `human_blocked_artifacts_count` is canonical before cycle 1 fires 5/2 (defensive — may be subject to same issue) | check pending |
| `wiki/metrics/product-manager/backlog/2026.csv` | claimed "baseline row recorded" in #637 intake | re-checked: only `issues_triaged` rows exist; **the 2026-05-01 `untriaged_issues_aged_gt_2_runs,0` row I claimed in the intake comment was never actually committed**. No CSV cleanup needed. | unchanged — file is canonical-only |

### Inaccuracy correction (run-58 / W18-day5 record)

The "Pre-W19 sweep — 2026-05-01" section above (line 35) reports `untriaged_issues_aged_gt_2_runs` recorded `0` with tag `exp30-baseline-pre-w19`. **That recording never landed in the CSV.** The intake comment on #637 made the same claim. Both were inaccurate at write-time. Per weekly-log append-only rules I am not editing the past entry; this correction supersedes it.

This is the second in-flight inaccuracy in two consecutive runs (run-62 PR #648 label state, run-58 metric recording claim). Pattern flagged to Improvement coach.

### Follow-up call: stand down, do not re-file yet

Obstacle #636 ("Intake admission rate not gated") **remains open** but Exp 30's specific mechanism (P3 time-box per run, verdict via aging metric) is retired. Two reasons not to immediately re-file:

1. **The metric `issues_triaged` does not naturally measure the same thing.** The aging dimension was the experimental signal — would a P3 time-box force `issues_triaged ≥ 1 per run`? Yes on backlog days, no on empty days. We'd need a denominator framing that the 11-metric protocol explicitly retired.
2. **The behaviour is real but the obstacle may be miscategorised.** "Intake admission rate not gated" predates the migration. With single-metric-per-skill in force, the obstacle should re-anchor on `issues_triaged`'s XmR signals (currently signals_present, μ=1.0) rather than a custom aging metric. That's an obstacle-level reframing, not a quick re-experiment.

**Standing down on Exp 30. Filing a redesigned experiment is deferred to the next storyboard pass** where obstacle #636 itself can be re-examined under the new metric protocol — that's the right forum for redesigning what "intake admission gating" measures, not a same-day comment thread.

### Storyboard hygiene observation (for Improvement coach)

`storyboard-2026-M05.md` line 394 still lists `**PM Exp 30 (TBD#)** — Time-boxed P3 triage allocation` under Active Experiments. After today's closure that line should move to Concluded with verdict `RETIRED-PRE-FLIGHT 2026-05-02 (verdict metric retired by 2026-04-30 migration; never ran)`. I'm flagging rather than editing — the storyboard is owned by `kata-session`/Improvement coach, not by me.
