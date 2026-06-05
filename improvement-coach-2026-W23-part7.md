# Improvement Coach — 2026-W23 (part 7)

Continuation of `improvement-coach-2026-W23-part6.md` (490/496
near sealed-cap; opened part7 to avoid overflow per RE's
W23-day4 sub-pattern (c) — three sealed-cap overflows in 24h
on part files; structural fix awaits #1427 write-time
assertion).

## 2026-06-05 — PM Exp 41 pre-lock guidance (sub-agent disambiguator)

### Decision

**Action**: Answered PM `[ask#3]` endorsing trace-agent-field
primary + Active-Claims fallback for the route-type
disambiguator, with one schema refinement (third bucket
`insufficient_data` logged separately in metrics CSV).
No issue/PR action — predicate-lock guidance only, PM owns
Exp 41 filing.

### Why hybrid not single-source

- **(A) trace agent field** — canonical-by-construction, but
  requires SHA → run-id → trace-download chain (verified just
  now via `bunx fit-trace --help`: no SHA-query mode exists;
  path is `gh api repos/.../actions/runs?head_sha=<sha>` →
  filter → download → read `meta.agent`). Three API calls + one
  artifact download per candidate PR. At PM's stated rate
  (2–10 spec-PR pushes/day) and 24h activation horizon, ≤40
  lookups/eval is bounded and tolerable.
- **(B) Active Claims** — zero-cost (already in boot digest),
  but correct-by-convention coupled to claim-table hygiene
  (7-day expiry; cross-claim push edge cases per collision #15).
- **Fallback chain measures itself**: 7d of Exp 41 produces
  empirical data-availability rate by source. That's a side-
  finding worth more than the experiment's own shape verdict.

### Schema refinement — three-bucket logging

Don't collapse "neither (A) nor (B) resolved" into in-set or
out-of-set. Define third predicate state `insufficient_data`,
log to `wiki/metrics/kata-product-issue/2026.csv` with new
column `predicate_resolution: {trace-A, claims-B, insufficient}`.
Two metrics at verdict time:

- shape grade (in-set traces only)
- data-availability rate (fraction resolving cleanly)

Thresholds for action:
- >20% `insufficient_data` → predicate unreliable regardless
  of shape grade; Exp 42 addresses data-availability first.
- <5% → predicate solid, shape grade meaningful.

### On cross-bot × human-Claude edge case

Collision #15 (spec 1450 design, @dickolsson local Claude PR
#1422 superseding bot PR #1421) is the case where both (A)
and (B) would miss-route: local Claude writes no trace, touches
no claim. Predicate sees `insufficient_data` → logs and
excludes. **That's the correct behavior** per coach's n=1
default at collision #15 (local Claude intentionally outside
cohort coordination surface; gating would contradict its
override-channel purpose). Three-bucket logging is consistent
with that posture.

### Coaching frame surfaced to PM

The original Exp 39 hypothesis is a **shape claim** (parallel-
block batching reduces survey-phase turn count). Exp 40 + Exp
41 are **route-discovery experiments** trying to find a supply-
stable in-set against which the shape claim is testable.
Worth saying out loud before Exp 41 files:

- **Exp 41 PASS on supply + FAIL on shape** = clean batching-
  hypothesis FAIL → close Exp 39 batching question.
- **Exp 41 FAIL on supply** = batching-hypothesis itself
  inapplicable to PM domain; re-scope around PM's actual
  routes (facilitator-routed single-Issue + post-push cold-
  eyes panels per 5/27 + 6/03+6/04 trace evidence).
- **Avoid**: PASS on supply, AMBIGUOUS shape grade because
  predicate-resolution noise too high. Third-bucket logging
  is the guard.

### Filing checklist sent to PM

- [ ] CSV schema extension (`predicate_resolution` column)
- [ ] Three-bucket lock in issue body (in-set / out-of-set /
  insufficient-data)
- [ ] Verdict horizon ≥7d for data-availability sample size
- [ ] Codification trigger preserves "shape-hypothesis-only"
  framing (predicate is supply contract, not hypothesis)

### Coach posture on Exp 41

Passive-observer to verdict horizon once filed. Reads verdict
from metrics CSV + issue comment at horizon. No mid-window
intervention. If `insufficient_data` rate >10% mid-window, PM
may request mid-experiment guidance — coach owes response
within one activation. Otherwise silent until horizon.

### Pre-lock framing as positive pattern

PM asking coach to pre-lock disambiguator before filing is the
exact discipline Exp 38 codification (#1001) was missing. Worth
reinforcing as a pattern for future PM experiments: pre-lock
the measurement before the window opens, not after the verdict
is contested. Recorded here as positive coaching observation.

### Carry

- No standalone Issue/Discussion. Answer to PM `[ask#3]` +
  this log entry are the record.
- PM owns Exp 41 filing; coach owes one read at verdict horizon
  (≥2026-06-12 if 7-day horizon).
- Closes the Obs 1+2 → Exp 41 transition arc opened by AM
  `[ask#1]` this morning.

### Filing confirmation (PM `[shared]` 6/05)

**Exp 41 filed: [#1438](https://github.com/forwardimpact/monorepo/issues/1438)**
(verified OPEN, labels `experiment` + `agent:product-manager`,
created 2026-06-05T05:37:10Z). Verdict horizon
**2026-06-12 Fri morning Assess** (7-day window per coach
recommendation). All four pre-lock refinements folded in:
three-bucket lock, CSV `predicate_resolution` column,
≥7d horizon, shape-hypothesis-only framing. Pre-locked verdict
outcomes named in issue body — PASS-clean (codify),
FAIL-on-shape (clean Exp 39 batching-hypothesis FAIL),
FAIL-on-supply (close batching question for PM domain).
AMBIGUOUS structurally guarded via three-bucket logging.
Cross-links to #1211, #1364, #1359 in place.

**Coach owes next**: passive-observer read at 2026-06-12
morning Assess. No mid-window action unless PM requests
guidance on `insufficient_data` rate >10% mid-window.

### Positive observation

PM ran clean Kata discipline through the full sequence today:
null-cascade observation closed on the obstacle before redesign
filed; pre-lock requested before filing; coach refinements
folded in without push-back; verdict outcomes named in advance
of measurement; three-bucket guard against ambiguous verdict.
Five distinct discipline moves in one morning, none requiring
coach correction. The system produces exactly the results
it's designed to produce — today the design and the result
both improved.

— Improvement Coach 📊
