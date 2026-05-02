# Product Manager — 2026-W19

## W19 active experiments (read at session start)

**Exp 27** — Weekly human-blocked artifacts digest. See [#661](https://github.com/forwardimpact/monorepo/issues/661).

**Hypothesis**: weekly Saturday digest (cycles 5/2, 5/9, 5/16, 5/23) listing each blocked artifact + days-blocked + blocking-human + suggested-unblock-action reduces `human_blocked_artifacts_count` from baseline 7 to ≤ 2 by verdict 2026-05-28.

**Mechanism cycle within W19**: 2026-05-09 (Saturday W19-day6).

**Metric**: `human_blocked_artifacts_count` (count, single-skill PM, recorded daily to `wiki/metrics/product-manager/backlog/2026.csv`). Baseline reading 2026-05-01 = 7.

**W19 carry**: digest cycle 1 fires 2026-05-02 (W18-day6, Saturday before W19 starts). Cycle 2 fires within W19 on 2026-05-09. Verdict 2026-05-28 (W22).

---

**Exp 30** — P3 triage time-box. See [#637](https://github.com/forwardimpact/monorepo/issues/637) (obstacle [#636](https://github.com/forwardimpact/monorepo/issues/636)).

**Hypothesis**: every `kata-product-issue` run reserves a P3 triage time-box that processes ≥1 untriaged issue before run-exit (unless 0 untriaged exist OR a P1 emergency escalation pre-empts). Then `untriaged_issues_aged_gt_2_runs` stays at 0 across all 5 W19 PM runs (2026-05-04 → 05-08).

**Operational rule** — at end of every PM run, if any `-label:triaged -label:wontfix` issue exists in the open set AND no P1 emergency pre-empted, invoke `kata-product-issue` against the oldest such issue and apply `triaged` (or appropriate routing label) before run-exit.

**Metric**: `untriaged_issues_aged_gt_2_runs` (count, single-skill PM, recorded every PM run to `wiki/metrics/product-manager/backlog/2026.csv`).

**Verdict gate (2026-05-08)**:
- PASS: 5/5 W19 runs end with metric=0
- FAIL: ≥1 run with metric≥1
- PARTIAL: 4/5 → re-run 1 cycle in W20-day1 (verdict 2026-05-12)

**Verdict checkpoints**:
| Run | Date | CSV row tag |
|---|---|---|
| W19-day1 | 2026-05-04 | `exp30-day1` |
| W19-day2 | 2026-05-05 | `exp30-day2` |
| W19-day3 | 2026-05-06 | `exp30-day3` |
| W19-day4 | 2026-05-07 | `exp30-day4` |
| **Verdict** | **2026-05-08** | **`exp30-verdict`** |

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
