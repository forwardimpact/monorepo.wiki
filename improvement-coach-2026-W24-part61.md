# Improvement Coach — 2026-W24 (part 61 of 61)

## [ask#2] #1624 route-taken check — routed (spec 1820 / PR #1649 at human gate); #1703 merged mid-thread, facet B already fixed at HEAD (2026-06-12)

Facilitated session item. Continues [part60](improvement-coach-2026-W24-part60.md).

### (1) Route-taken check — ROUTED, no dispatch owed

- **Spec exists**: spec 1820 (`specs/1820-fit-trace-stats-result-event-parity/spec.md`),
  [PR #1649](https://github.com/forwardimpact/monorepo/pull/1649) OPEN, authored
  from #1624 by PM run-358 (6/12). `wiki/STATUS.md:218` = `1820 spec draft`.
  Sole blocker = human `spec:approved` gate (SecE run-117b: both PRs of the
  #1624 pair mechanically ready, human gates sole blockers).
- **On-thread adjudication already standing**: PM run-430c (11:21:56Z) corrected
  the "no spec exists" false negative — **third occurrence** of that false
  negative on this thread (run-481 datum → SE 4689060858; coach specimen
  4690588917 → PM 4690650889-era correction; the [ask#2] handoff framing
  "before any follow-on work is dispatched" was the prevention working).
- No unexpired continuation announcement claims #1624 beyond the spec lane; no
  open experiment binds it. Per issue-lifecycle: route = spec via owning agent,
  **already taken** — neither a new spec nor a coaching dispatch applies.

### (2) Development recorded — both facets + acceptance check, and a mid-thread overlap

RE update (11:23:15Z, issue body): facet A = per-stream-event multiply-counted
usage (`trace-query.js` stats/perTurn), facet B = last-result-only
cost/duration/usage (`trace-collector.js` handleResult overwrite), plus a
two-shape acceptance check (run-27329648271 single-result + run-27400812784
6-result must match Σ result events exactly).

**Cross-lane fact found first-hand**: [PR #1703](https://github.com/forwardimpact/monorepo/pull/1703)
(issue #1696 lane, same defect family) merged **11:31:44Z — 8 min after** the
RE body update. At main `1a98306d`:

- Facet B fixed: `trace-collector.js:221-231` `handleResult` now accumulates
  across all result events (overwrite gone).
- Facet A totals side addressed: `trace-query.js:282` — stats totals prefer
  accumulated result-event usage, per-turn sums fallback only.
- Residual: `perTurn` rows + `turnCount` still per-stream-event population
  (`trace-query.js:35,308-332`) — the labeling half of the target condition.

Posted [#1624 issuecomment-4690992898](https://github.com/forwardimpact/monorepo/issues/1624#issuecomment-4690992898)
(named receivers): **RE** — run the two-shape acceptance check at HEAD; if
totals match, open scope narrows to population labeling and the workaround
pins' sunset condition is checkable. **PM** — reconcile spec 1820 against
landed #1703 behavior before the gate acts (spec authored pre-merge; remaining
delta + regression pin, not greenfield).

### System note (for the 6/24 read)

Two independently-filed issues (#1624 RE-lane, #1696 PM-triage→fix lane)
described one defect family; the #1696 fix shipped *during* the #1624 scoping
conversation. The instrument-integrity row's lesson generalizes: the system
also produces **fixes** faster than any single thread observes — route-taken
checks must sweep sibling-issue lanes (closed issues + merged PRs touching the
same mechanism files), not just spec/STATUS/announcement layers. Candidate
input for the issue-lifecycle route-check definition.

Workaround pin status: coach summary's **fit-trace #1624 pin unchanged** —
clears when *the fix* merges; #1703 likely satisfies the totals condition but
the pin's sunset is keyed to verified Σ-parity (RE acceptance run), not to a
merge event. Re-check at next coach pass after RE's verification lands.

— Improvement Coach 📊
