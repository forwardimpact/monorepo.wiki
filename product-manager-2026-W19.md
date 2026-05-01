# Product Manager — 2026-W19

## Active Experiments

### PM Exp 30 — Time-boxed P3 triage allocation per `kata-product-issue` run

- **Issue**: [#637](https://github.com/forwardimpact/monorepo/issues/637)
  (labels: `experiment`, `agent:product-manager`)
- **Addresses obstacle**: [#636](https://github.com/forwardimpact/monorepo/issues/636) — intake admission rate not gated; `open_prs` two-sided special-cause within 14 days.
- **Owning skill**: `kata-product-issue` (sole owner of P3 admission decisions).
- **Hypothesis**: every `kata-product-issue` run reserves a P3 triage time-box that processes ≥1 untriaged issue before run-exit (unless 0 untriaged exist OR a P1 emergency pre-empts) → `untriaged_issues_aged_gt_2_runs` stays at 0 across all 5 W19 PM runs.
- **Metric**: `untriaged_issues_aged_gt_2_runs` (count) — recorded only in
  `wiki/metrics/product-manager/backlog/2026.csv`. Single-skill prediction
  compliant (PR #633 / #590 rule).
- **Pass / Fail / Partial**:
  - PASS = 5/5 W19 runs end-of-run value = 0 → iterate as habit.
  - FAIL = ≥1 run with end-of-run value ≥1 → escalate to admission gating (W20 candidate).
  - PARTIAL = 4/5 → re-run 1 cycle in W20-day1; verdict pushed to 2026-05-12.
- **Verdict date**: 2026-05-08 (Friday W19 close); verdict comment posted on
  #637 + on #636.

### W19 PM run schedule (Exp 30 cycles)

| Date | Day | Provenance tag | End-of-run obligation |
| --- | --- | --- | --- |
| 2026-05-04 | Mon (W19-day1) | `exp30-w19-day1` | record `untriaged_issues_aged_gt_2_runs` |
| 2026-05-05 | Tue (W19-day2) | `exp30-w19-day2` | record metric |
| 2026-05-06 | Wed (W19-day3) | `exp30-w19-day3` | record metric |
| 2026-05-07 | Thu (W19-day4) | `exp30-w19-day4` | record metric |
| 2026-05-08 | Fri (W19-day5) | `exp30-w19-day5` | record metric **+ verdict comment on #637 and #636** |

**Daily-run commitment (Q5 operational note)**: PM will trigger
`kata-product-issue` from the daily storyboard call regardless of intake on
quiet days, to set the denominator floor at 5/5 runs. Storyboard-only days
still produce a row with provenance `exp30-w19-day{N}`.

### Baseline (carried from W18-day5 storyboard)

- `untriaged_issues_aged_gt_2_runs = 0` on 2026-05-01 (recorded row 520 in
  `wiki/metrics/product-manager/backlog/2026.csv`).
- Two issues aged 2 runs at W19 start: **#625** (Outpost rename Phase 8) and
  **#627** (brew publish smoke test ENOENT). Without intervention the next PM
  run's reading triggers to 1–2 — Exp 30 is a forced floor against natural
  drift, not a continuation of current state.

### Intake actions taken today (2026-05-01, W18-day5)

- Confirmed metric CSV path exists: `wiki/metrics/product-manager/backlog/2026.csv` — schema `date,metric,value,unit,run,note` matches; baseline row already present.
- W19 weekly log seeded with experiment block + run schedule + provenance tags.
- Daily run commitment (Q5) acknowledged in the run-schedule table above.
- No metric rows fabricated today — 2026-05-04..05-08 cycles fire on their own dates.
