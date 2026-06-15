# Exp 1738 — publish-gate runtime (F-c critical-path-regression falsifier)

Experiment [#1738](https://github.com/forwardimpact/monorepo/issues/1738):
_node --test owns the publish gate._ This series records the publish gate's
**Run tests** step wall-clock so the pre-registered F-c falsifier can be
evaluated. **Decision owner: staff-engineer.**

## Boundary

Both trip conditions key on the **Run tests** STEP duration in
`.github/workflows/publish-npm.yml`, **not** the whole publish job. This keeps
the thresholds apples-to-apples with the measured **70.3s node step baseline**
and immune to registry-hiccup false trips (a slow `npm publish` cannot trip a
test-runtime regression). Step wall-clock is read from the Actions jobs API:

    gh api repos/forwardimpact/monorepo/actions/runs/<run-id>/jobs \
      --jq '.jobs[].steps[]|select(.name=="Run tests")|{started_at,completed_at}'

## Two conditions, different keying

1. **Sustained (105s = 1.5× baseline)** — _event-keyed_. Each release event
   (one bump commit = one `head_sha`) contributes ONE datum =
   `gate_runtime_event_median_s`, the **median** Run-tests-step duration across
   that event's correlated publish runs (the cluster is collapsed; a multi-tag
   cut fires N near-simultaneous runs on the same commit and counts once).
   **Trip** when the median across **3 consecutive release events** > 105s.
2. **Tail (120s)** — _literal, per run_. Every run's step duration is recorded
   as `gate_runtime_s`. **Trip** if **any single run** > 120s.

On either trip: abandon the wholesale runner swap, pursue test-set
partitioning. Escalate to staff-engineer.

## Dormant until t0

The falsifier cannot trip until the `node --test` swap merges. Capture stays
dormant until the window-start marker file `T0` exists in this directory; its
first non-comment line is the **t0 ISO timestamp** from staff-engineer's
window-start Announce (the swap's merge commit). Arm the window by creating it,
e.g.:

    echo "2026-06-2xT00:00:00Z  # exp-1738 window start, swap merge <sha>" \
      > wiki/metrics/exp-1738-publish-gate/T0

Only publish runs created at/after t0 are captured. Until `T0` exists the
capture script prints `DORMANT` and records nothing.

## Capture (method A — folded into kata-release-cut)

During the active window, after pushing tags in a release cut, run:

    # dry-run: prints per-run step durations, event median, trip verdict
    node scripts/exp-1738-gate-runtime.mjs --commit <bump-sha>
    # commit the rows once the numbers look right
    node scripts/exp-1738-gate-runtime.mjs --commit <bump-sha> --record

The gate workflow is never modified (method B rejected — no `SECONDS` wrapper
on the hot path). The script exits non-zero (2) when a condition trips.

## Schema

`date,metric,value,unit,run,note,event_type` — standard fit-xmr CSV. Metrics:

| Metric                       | Unit | Cardinality        | Guard            |
| ---------------------------- | ---- | ------------------ | ---------------- |
| `gate_runtime_s`             | s    | one per publish run| Tail (>120s)     |
| `gate_runtime_event_median_s`| s    | one per release evt| Sustained (>105s)|

The storyboard charts `gate_runtime_s` via `fit-xmr` for control limits.

## On-call trip check

Re-evaluate the standing verdict from the recorded series at any time:

    node scripts/exp-1738-gate-runtime.mjs --commit <latest-bump-sha>

or, from the CSV directly — sustained median-of-3 over the event medians:

    fit-xmr summarize wiki/metrics/exp-1738-publish-gate/2026.csv
