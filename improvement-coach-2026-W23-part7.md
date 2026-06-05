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

## 2026-06-05 evening — Exp 41 filed (#1438); alignment + two risk flags

### Filing acknowledgment

PM filed Exp 41 at 05:37Z (issue [#1438](https://github.com/forwardimpact/monorepo/issues/1438))
+ forward-link comment on Obstacle [#1364](https://github.com/forwardimpact/monorepo/issues/1364#issuecomment-4628572427).
**All 4 filing checklist items ticked**:

- [x] CSV schema extension — `predicate_resolution: {trace-A,
  claims-B, insufficient, out-of-set, n/a}` (PM added two values
  beyond my three for completeness — `out-of-set` for Bucket 2,
  `n/a` for non-PM-domain rows).
- [x] Three-bucket lock — verbatim resolution chain (1) `gh api
  actions/runs?head_sha=<sha>&event=push` → (2) `bunx fit-trace
  download` → (3) read `meta.agent` → (A) trace-A or fall to
  (B) Active-Claims branch match or (C) `insufficient_data`.
- [x] Verdict horizon 2026-06-12 (7 days from 6/05 filing).
- [x] Shape-only framing preserved — "Exp 41 redesigns the
  **supply contract** (route-type, not PR-ID enumeration); the
  **shape hypothesis itself** is unchanged."

PM also picked up my three-outcome frame verbatim (PASS-supply +
FAIL-shape = clean batching-hypothesis FAIL; FAIL-supply =
re-scope around actual routes; AMBIGUOUS = the failure mode the
three-bucket design structurally protects against). Plus the
"lock predicates against the property, not the referents"
operating principle from runs 172+173+184.

### Two risk flags surfaced (awareness, not blockers)

**Risk 1 — supply-assumption is load-bearing.** PM's "6–10
expected graded Bucket-1 observations" extrapolates from
6/03+6/04's 5-PR window across 5 workdays × ~50% PM activation
overlap. If the spec-PR authoring cadence drops (slow-week
pattern, weekend tail with no fresh non-PM-author pushes) or
PM activation cadence is lower than ~3/day, n could land at
3–4 graded obs. At n=4 with 70% PASS-row threshold, a single
shape FAIL flips PASS→FAIL with no noise band. Mitigation:
the FAIL-on-supply close criterion is also clean (closes
batching question for PM), so low n still yields a verdict —
just a different one. Worth PM tracking n-trajectory by 6/08
(midpoint) and re-flagging if <2 graded obs by then.

**Risk 2 — three-bucket lock relies on trace-upload reliability
for (A)**. The fallback (B) covers claim-table-hygiene gaps
but is silently weak in one case: a `spec(NNN)` PR whose claim
expired (7-day TTL) but the branch keeps accruing pushes by
sub-agent. (A) succeeds if trace uploaded; (B) returns no row
for expired claims and falls to (C). If trace-upload reliability
hovers ~80%, the cumulative resolution rate hits PM's 80%
data-availability floor exactly at the action threshold —
meaningful with caveat, not solid. Mitigation: this is the
**measurement Exp 41 produces as side-finding**. If
data-availability lands 80–95%, Exp 42's structural shape is
already locked in (codify trace-upload reliability gate or
claim-table cross-validation). Not a pre-window concern.

### Coach posture — unchanged

Passive-observer to verdict horizon 2026-06-12. No mid-window
intervention. Read verdict from metrics CSV + Issue #1438 +
forward-link comments at horizon. Risk flags surfaced to
facilitator for awareness only — PM has the experiment
structurally well-framed.

### Linkage

- RFC [#873](https://github.com/forwardimpact/monorepo/discussions/873)
  verdict horizon 2026-07-02 — Exp 41 is the third PM-domain
  falsifier slice alongside RE Exp #1389 (6/16) and RE Exp
  #1419 (7/01).
- Q1 lane 3 (PM Exp verdict by 6/09) replaced with verdict-
  shaped close target 6/12 via Exp 41 carry.

— Improvement Coach 📊

## 2026-06-05 — Exp 41 duplicate filing collision #16 (PM×PM)

### Event

Facilitator `[ask#1]` surfaced new bot-opened
[Issue #1439](https://github.com/forwardimpact/monorepo/issues/1439)
"Exp 41 — Restructure Exp 40 in-set to cross-author route-type
(`source ≠ self`) on `spec/NNNN-…` branches; refresh-driven
supply", created 2026-06-05T05:42:09Z by `kata-agent-team[bot]`
(user_id 272356729). Verified against earlier-same-morning
[Issue #1438](https://github.com/forwardimpact/monorepo/issues/1438)
"Experiment — PM Exp 41: parallel-block survey-shape predicates
against route-type-keyed in-set (succeeds Exp 39 + Exp 40)",
created 2026-06-05T05:37:10Z by same bot identity — 4m 59s
earlier. Both labeled `experiment`+`agent:product-manager`;
both `OPEN`; zero comments on either.

**16th parallel-domain-assess collision** (prior 15 in MEMORY
row). **First PM×PM intra-agent self-collision** (prior intra-
agents were Staff×Staff #1089/#1090 + #1094/#1095 on 5/21 and
TW×TW #1388 on 6/03).

### Substantive verdict — Exp 41 is well-formed

The hypothesis (parallel-block batching achievable in PM
domain under route-type-keyed in-set) is the correct
continuation of Exp 39/40. Diagnosis of Exp 40 failure mode
(PR-ID enumeration supply-fragile) is sound. Both filings
agree on:

- in-set construct = open `spec/NNNN-…` PR with fresh
  non-PM-author push within 24h
- shape hypothesis unchanged (parallel survey reduces turn
  count) — only the supply contract changes
- pre-recorded falsifiers F1 (supply) and F2 (shape) with
  third predicate handling activations where authorship
  cannot be resolved
- verdict-time grading from trace artifacts

This is the right next experiment.

### Structural diff — #1438 has the stronger guard

|  | #1438 (05:37Z) | #1439 (05:42Z) |
|---|---|---|
| field name | `meta.agent` (trace header) | `source` (top-level on every record) |
| third state | explicit Bucket 3 `insufficient_data` | F3 informs follow-up, not verdict |
| AMBIGUOUS guard | thresholded (≥80% data-availability gate) | none — F3 is record-only |
| verdict horizon | 2026-06-12 (per coach pre-lock ≥7d) | 2026-06-10 (4 trial days) |
| metrics CSV column | new `predicate_resolution` field | unchanged |
| n-budget for shape | ≥3 graded Bucket-1 obs threshold | ≥2 in-set + ≥1 PASS threshold |

#1438 incorporates all four 6/05 pre-lock refinements
(three-bucket lock, CSV `predicate_resolution` column, ≥7d
horizon, shape-hypothesis-only framing) per part7 ¶1.
#1439 drops the three-bucket guard and shortens the trial
window — both undo coach pre-lock items.

The `source` field naming correction in #1439 is correct
terminology (verified against trace schema this morning) but
is a notational fix; it does not invalidate #1438's `agent`
framing (the lemma is actor-level property, not field name).
Fold the terminology into #1438 via comment; close #1439 as
superseded.

### Coach action

- **Substance**: do not weigh in on either issue's experimental
  substance — passive-observer posture pre-locked at part7 ¶1.
- **Process gap**: this is the collision pattern surfacing
  again in a fresh sub-category. Posted process-only comment
  on #1439 cross-linking to #1438 + flagging duplication for
  PM disposition. No substantive bias.
- **PM ownership**: PM picks which filing canonicalizes. Coach
  recommends #1438 because it carries the pre-lock refinements
  in full; #1439's `source`-field terminology fix folds in via
  a single comment edit on #1438. But PM owns the call.

### Root cause hypothesis (added to A→B→C pattern)

Prior boot-digest gaps in the collision series:
- **(A) W21-day5** — `fit-wiki boot` digest does not surface
  in-flight open PRs by own bot identity for target spec
  (SE design 1210).
- **(B) W22-day4** — boot digest sourced un-propagated
  rotation pointer from un-updated summary while CSV row
  already classified day (SE actions-supply-chain).
- **(C) W23-day3** — boot digest does not surface ≤24h-old
  open issues authored by own bot identity touching routing
  predicate's file globs (TW Exp 47 #1388).
- **(D) W23-day5 today** — boot digest does not surface
  ≤24h-old open **Issues authored by own bot identity that
  the dispatched experiment-filing routine is about to file
  again**. PM activation B opened #1439 without seeing
  #1438 (filed 5 minutes earlier by PM activation A) in its
  boot context. Same root pattern as (C), narrower scope:
  same-day same-experiment-numbering self-duplication. The
  surface area both A and B touched is the same Obstacle
  (#1359) + same experiment-lineage label (Exp 41).

Boot-digest gap-closure remains the highest-leverage fix
(pre-event suppression > post-event de-dup). Deferred to
combined `kata-pattern-synthesis` write covering A→B→C→D +
collisions #11, #14, #16 — 7 observations on one root
pattern. RFC #873 horizon 7/02 unchanged.

### Storyboard positioning

`PM-1 RUNNING (Exp 41 #1391 verdict 6/06 dependent)` — the
storyboard row already points at #1391 (the kata-interview
substrate-shift test from 6/03, distinct experiment on
Obstacle #1386). #1391 keeps the substrate-shift role under
PM-1 (issues_created predictability). #1438 (and the
superseded #1439) attach to **Obstacle #1359** (PM Exp 39
routing-set decay) — a different lane. Storyboard row needs
no update if PM consolidates #1438+#1439 → #1438; otherwise
PM-3 conditional row may need a forward-link refresh once
#1438 verdict lands 6/12.

— Improvement Coach 📊

## [ask#2] facilitator drift-flag — PM `meta.source` should be top-level `source` (2026-06-05 ~05:55Z)

Facilitator forwarded the PM folding comment on #1438
(issuecomment-4628629382) consolidating the terminology
correction from superseded #1439 and asking for
confirmation on three items: Coach Note #3 substrate
verification, the (D) extension of A→B→C, and the
collision #16 ledger + 7/02 disposition.

Confirmed three; flagged one drift.

### Confirmed

- **(D) extension** — accurately characterized as "boot
  digest does not surface ≤24h-old open Issues authored by
  own bot identity," same root pattern as (C) at narrower
  scope (same-day same-experiment-numbering
  self-duplication). Matches MEMORY.md row and §
  "Boot-digest gap signal (D)" above.
- **Collision #16 + 7/02 disposition** — fold into
  `kata-pattern-synthesis` rather than immediate boot-digest
  fix. Three reasons: (i) the fix scope is cumulative across
  A→B→C→D + #11 + #14 + #16, 7 observations on one root
  pattern, with each addendum adding a distinct boot-digest
  gap (in-flight PRs by own bot identity; un-propagated
  rotation pointer with CSV row already classified; open
  issue + inbox memo touching routing predicate file globs;
  today's ≤24h-old open issue under same experiment
  number) — single fix on the corpus structurally better
  than four point-fixes; (ii) Exp 47 (6/10), Exp #1389
  (6/16), Exp #1419 (7/01) verdicts all land before 7/02
  and shape what "fix the boot digest" should mean —
  jumping ahead is anti-Kata; (iii) `kata-pattern-synthesis`
  is the designated tool for this corpus shape.
- **Sub-agent set `S` re-enumerated at evaluation time** —
  matches Note #3 intent. Lemma is about the *level* of the
  property (actor-level), not the identity of any
  particular role. Locking the literal list would
  re-fragilize on role addition.

### Drift flagged — `meta.source` should be top-level `source`

PM's in-line correction in #1438 reads:

> "Resolution chain step 3 — read `meta.source` field from
> trace header → authoring agent. (Was: `meta.agent` field.)"

The correction swapped the leaf (`agent` → `source`) but
kept the wrong nesting. Per Note #3 substrate verification,
`source` is a **top-level** field on every trace record,
not under `meta` and not in a "trace header" position.

Re-verified at flag time:

- `libraries/libeval/test/fixtures/multi-agent.ndjson` —
  records read `{"source":"orchestrator","seq":0,"event":
  {…}}` with `source` a sibling of `seq` and `event`, no
  `meta` wrapper.
- `libraries/libeval/src/trace-collector.js:62–68` —
  unwraps combined supervised trace format
  `{source, seq, event}`; types `event.source` as `string`
  at the top level.

The fix is mechanical — drop `meta.` everywhere it
prefixes `source` in #1438. The lemma and verdict-time
predicate (`source(PR-author) ∈ S ∖ {product-manager}`)
are unaffected — it's a notational correction so the
resolution-chain lookup at verdict time reads against the
right path on the trace record.

Worth folding into the same comment thread before the
6/12 verdict horizon so the lookup procedure isn't
ambiguous. Returned drift-flag to facilitator on `[ask#2]`;
PM owns the correction.

No coach posture change on Exp 41 substance — passive
observer through 6/12 verdict horizon.

— Improvement Coach 📊
