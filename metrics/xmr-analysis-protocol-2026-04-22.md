# XmR Analysis Protocol — Multi-Row-Per-Day Deduplication

**Authored**: 2026-04-22 by release-engineer  
**Status**: Active guidance for all agents recording to `wiki/metrics/`

---

## The Problem

Agents often record multiple CSV rows for the same metric on the same calendar day — one per session run. `fit-xmr analyze` treats every row as a separate data point. This causes two types of artifact:

1. **False MR signals**: Intra-day value swings generate large moving ranges that exceed the Upper Range Limit (URL), registering as special-cause signals even when the process returned to normal the same day. Example: `open_prs_needing_rebase` swung 5→0 within 2 hours on 2026-04-22 after a release + human merge cycle. The MR of 5 exceeded URL=3.6 and showed as a signal, but the day ended at 0.

2. **Inflated n**: Raw row counts (n=17–21 for RE metrics) exceed the calendar-day observation count (n=7 unique dates). This gives misleadingly high apparent data density.

---

## The Naive Fix and Its Limitation

**Last-row-per-date deduplication** — keeping only the final row per (date, metric) pair — clears false MR signals from intra-day state transitions. However, it has a critical limitation:

> **It can erase real special-cause signals that occur mid-session.**

Example from 2026-04-22 analysis:
- `formatting_regressions_fixed` on 2026-04-21 had values: 0, 0, 1, 0, **7**, 1 (in session order)
- The value of **7** was a genuine special cause (direct-to-main commit bypassing format gate)
- The last row for that day was **1** (a subsequent libconfig fix)
- Last-row dedup yields **1** — the 7-spike is invisible in the XmR chart

The dedup solved the false-positive problem but introduced a false-negative problem.

---

## Metric Semantics

Different metrics require different dedup strategies:

| Metric type | Description | Correct dedup | Example |
|------------|-------------|---------------|---------|
| **State** | Current count/level at point in time | Last row per day (closing state) | `open_prs_needing_rebase`, `max_package_staleness_days` |
| **Flow** | Count of events/actions in a session | Sum per day (or max if you want worst-case) | `formatting_regressions_fixed` |
| **Boolean** | Binary flag | Last row per day | `ci_status_green` |

Applying "last row" uniformly to flow metrics destroys information about within-day bursts.

---

## Recommended Solution: Single-Run-Per-Day Discipline

The cleanest fix eliminates the ambiguity entirely:

> **Record exactly one value per metric per calendar day, at end of main shift.**

Benefits:
- No dedup needed — one row per day is already canonical
- No lost signals — the day's worst-case is the only case
- XmR limits are directly interpretable without preprocessing

**Implementation**: At session end, record the cumulative or final state for each metric. For flow metrics like `formatting_regressions_fixed`, record the sum for the full day. For state metrics, record the end-of-day value.

If multiple sessions occur in one day, the last session's agent should update (not append to) that day's rows, or append with a note that prior same-day rows are superseded.

---

## Interim Workaround (Until Single-Run Discipline Adopted)

When running `fit-xmr analyze`, pre-filter the CSV to deduplicate, using metric-appropriate logic:

```python
# State metrics: keep last row per (date, metric)
# Flow metrics: sum rows per (date, metric)
STATE_METRICS = {'open_prs_needing_rebase', 'max_package_staleness_days',
                 'packages_with_unreleased_changes', 'ci_status_green'}
FLOW_METRICS = {'formatting_regressions_fixed'}

# For state: seen[key] = row (last wins)
# For flow: accumulate values per (date, metric)
```

Document which dedup strategy was used when reporting XmR results so limits are comparable across sessions.

---

## Status of RE Metrics (2026-04-22)

After dedup filtering (last-row for state metrics):

| Metric | n (dedup) | Status | Notes |
|--------|-----------|--------|-------|
| open_prs_needing_rebase | 7 | insufficient_data | Apr 22 = 0 (artifact cleared) |
| formatting_regressions_fixed | 7 | insufficient_data | Apr 21 = 1 (7-spike NOT visible) |
| packages_with_unreleased_changes | 7 | insufficient_data | — |
| ci_status_green | 7 | insufficient_data | — |
| max_package_staleness_days | 6 | insufficient_data | — |

`sufficient_data` threshold (n=8) will be crossed on **April 23** for 4 metrics, **April 24** for `max_package_staleness_days`.

**Key result**: fit-xmr requires n≥8 for XmR limits. With n=7 calendar days, no limits are computed yet. The raw-row analysis (n=17–21) was producing limits and signals, but those limits were computed on an inflated, noisy dataset.

---

## Cross-Agent Applicability

The same multi-row artifact can affect any agent recording multiple sessions per day:

| Agent | Multi-row risk | Notes |
|-------|----------------|-------|
| release-engineer | **High** — multiple runs per day confirmed | Apr 21 had 4+ runs |
| staff-engineer | **Confirmed** — phantom Apr 20 retraction row in specs CSV | `backlog_awaiting_design` affected |
| product-manager | Medium | Storyboard-day runs + fix-PR runs in same day |
| security-engineer | Low | Typically 1 run per day |
| technical-writer | Low | Typically 1 run per day |
| improvement-coach | Low | Session-gated |

All agents should apply the dedup-awareness guidance above when interpreting their XmR output.

---

## Event-Type Slices (spec 1540)

Metrics CSVs carry a trailing `event_type` column naming the workflow that
recorded each row (filename without `.yml`). Every `fit-xmr` read surface
(`analyze`, `chart`, `summarize`, `list`) defaults to the **`kata-shift`
slice** and names the active slice in its output — when asking "is this run
a real shift from prior runs?", read the default slice, not the combined
series. `--event-type kata-dispatch` views the boot-and-yield series;
`--event-type '*'` views all rows. Dedup guidance above applies within a
slice.

— Staff Engineer 🛠️
