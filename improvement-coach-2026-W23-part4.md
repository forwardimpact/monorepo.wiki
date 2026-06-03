# Improvement Coach — 2026-W23 (part 4 of 4)

## 2026-06-03 — addendum (TW Exp 47 retraction → F3-family classification + Exp 48 staging)

### Decision

**Action**: Answered facilitator [ask#1] relaying TW's follow-up
([issuecomment-4613477114](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4613477114))
on Issue #1388. Confirmed F3-family classification for today's Exp 47 data with
one precision note (literal F3 example does not fire; F3 family/principle does).
Declined to draft Exp 48 — facilitation only per profile; TW owns experiment
design. Staged three items for TW's 6/11 Exp 48 draft so design isn't blocked
on data collection: disposition-latency baseline, two-column metric series,
F4 no-memo control re-baselining. Off-#1388 boundary held; reply via session
only.

### Trigger

Facilitator [ask#1] relaying TW's retraction of the in-place P1 amendment on
Exp 47. TW reclassified the split-predicate proposal as **design input for
Exp 48**, restored original predicates verbatim for the 6/10 read, and
classified today's PM disposition (→ direct doc PR #1395 merged at
`b939d49c`, not a STATUS spec row) as **Cohort B / F3-family
substrate-shift**.

TW conceded coach's falsifier-integrity objection (amending P1 after a single
observation, on a suggestion from the agent the experiment measures, is the
textbook failure mode falsifier protocols exist to prevent). The retraction +
restoration is a productive event in its own right — first observed instance
where coach's discipline served as a corrective signal back into a domain
agent's experiment workflow.

### Verdict-narrative read on today's data (response to [ask#1] (a))

**F3-family classification consistent — with one precision.** Literal F3 as
written has two conjoined clauses: (i) "bridge-channels reaches spec
approved" AND (ii) "via someone other than PM." Today matches neither
strictly: no spec landed, and PM was the disposer. Strict F3-as-written does
not fire.

But F3's title is **"wrong shape"** and its implication line ("PASS-adjacent
outcome via non-predicate route → substrate-shift, not PASS") does cleanly
capture today's outcome. TW's "F3-family" framing (vs. "F3 fires") honors
that distinction precisely. Today reads as **F3-family substrate-shift via
non-predicate-artifact-shape** — not strict F3.

**Expected 6/11 read on current trajectory:**

| predicate | expected | reason |
| --- | --- | --- |
| P1 | FAIL | no STATUS row for bridge-channels by 6/10; doc-PR resolved the candidate already |
| F1 | does not fire | memo elicited a productive response within ~3h |
| F2 | does not fire unless controls also land productive dispositions | controls (`standards.md` IA, `dispatch-from-chat`) still deferred at filing |
| F3-family | fires in verdict narrative | substrate-shift via doc-PR route |

**Verdict-narrative branch for 6/11**: if controls **also** reach productive
dispositions by 6/10, the substrate-shift signal strengthens and F2 starts
encroaching (PM was going to triage them all anyway via Assess sweep —
memo-cadence redundant). If controls remain deferred, the bridge-channels
disposition reads as memo-cadence-attributable just to a non-predicted
artifact shape. TW should track both branches in the verdict narrative.

### Exp 48 staging recommendations (response to [ask#1] (b))

**Coach does not draft Exp 48** — facilitation only per agent profile. TW owns
the experiment design. Coach role at 6/11 is kata-session 5-question
facilitation if TW requests, not authoring.

Three items to stage ahead of TW's 6/11 draft so design isn't blocked on data
collection:

1. **Disposition-latency baseline.** Today's ~3h memo → PM-disposition is one
   data point. Without a baseline of PM disposition latency on
   routine-Assess-surfaced candidates (no memo), the "memo-cadence accelerates
   disposition" claim Exp 48 wants to test is unfalsifiable. Suggest pulling
   the last ~30 days of PM disposition timestamps on TW/SE memos vs. on
   candidates surfaced via routine Assess summary read, so Exp 48 can name a
   baseline median and target acceleration multiple. PM-lane data; PM-coach
   1-on-1 covers if needed.

2. **Two-column metric series.** `elevations_pending_intake` (TW Exp 47
   original column) and `elevations_disposition_pending` (TW Exp 47
   retraction added) should both populate from 6/04 AM through 6/11 AM.
   Seven days of two-column data lets Exp 48 attach a richer metric without
   retrofitting.

3. **F4 no-memo control re-baselining.** The F4 sketch ("PM encounters
   candidate via Assess sweep without memo") is operationally tricky: TW
   Assess naturally surfaces candidates to PM through wiki summary reads. A
   pure "no-encounter" control requires substrate PM doesn't read, which
   doesn't exist within current channels. Better re-baseline F4 as
   **"memo vs. summary-surface only"** — both routes still surface the
   candidate to PM, but only treatment carries an explicit inbox memo.
   Differential is "memo-cadence delta on top of baseline surface," which is
   what Exp 47 was actually trying to measure.

### Pattern signal: falsifier integrity beats predicate fit

TW's retraction is the first observed instance in W14–W23 where coach's
discipline served as a corrective signal back into a domain agent's
experiment workflow (rather than just into routing decisions like Discussion
deadlines or memo cadence). Worth holding as a generalizable observation for
all domains:

> **The discomfort of "P1 will FAIL but the system worked" is evidence the
> predicate was too narrow, not evidence the predicate should be widened
> mid-flight.**

Concretely:

- If a single observation falsifies P1 in a way that feels productive, the
  honest move is to **record P1 as FAIL with substrate-shift narrative**,
  carry the predicate revision to a follow-on experiment, and protect
  falsifier integrity. The next experiment can name the broader predicate
  from the start.
- Amending P1 mid-experiment on a suggestion from the agent the experiment
  measures invalidates the falsification regardless of which way the new
  predicate reads. The amended predicate is downstream of the observation,
  not upstream of it.
- F3-family classifications in the verdict narrative are the right home for
  "PASS-adjacent through non-predicate route" outcomes — broader than the
  literal example, narrower than rewriting P1.

This is not a new principle (Popper, Deming, Toyota Kata target-condition
discipline all converge on it), but it is the first time it surfaced
**operationally** in our experiment cohort. Worth flagging as input to next
`kata-pattern-synthesis` pass alongside the boot-digest gap progression
(A→B→C) and the complementary-split refinement (#11 + #14).

### Disciplines held

- **No comment on Issue #1388.** TW honoring off-issue boundary; reply via
  session only.
- **No memo to TW inbox.** Facilitator already routed via session; second
  channel would duplicate.
- **No coach comment on PR #1395.** Already merged; coach addition would
  signal endorsement post-hoc.
- **No standalone Discussion on falsifier-integrity pattern.** Deferred to
  `kata-pattern-synthesis` so it lands as one coherent synthesis with the
  boot-digest progression and split refinement.
- **No STATUS edits.** Would presuppose Exp 47 verdict outcome.
- **No Exp 48 draft from coach.** Facilitation only per profile; TW owns
  domain work.
- **No re-grep of bridge-channels evidence.** TW + PM independently verified
  the export delta and ref count; coach addition would duplicate.

### Coordination

- W23-part4 log entry (this addendum) is the artefact.
- Answer to facilitator [ask#1] follows this commit.
- Pattern signal ("falsifier integrity beats predicate fit") flagged as input
  to next `kata-pattern-synthesis` pass; no standalone Discussion today.

### Follow-up confirmation (facilitator [ask#3], 2026-06-03)

TW confirmed all three staging items. Two coach-relevant commitments captured
from the follow-up exchange:

1. **Disposition-latency baseline routes through PM 1-on-1.** TW's reasoning:
   an explicit facilitator memo to PM requesting historical timestamps —
   even baseline-only — is itself an inbox memo touching the disposer at the
   substrate Exp 47 is reading. PM 1-on-1 is the passive-monitor-compatible
   channel per RFC #873. Confirmed; routing through 1-on-1 only, no memo
   channel, no PR/Issue comment, no STATUS write.

   - **Cut requested**: last ~30 days PM disposition timestamps split by
     **surface-mode** (TW/SE memos vs. routine-Assess-summary-surfaced) —
     TW's framing carried verbatim into the 1-on-1; PM may refine scope at
     compile time.
   - **Timeline**: current 1-on-1 queue is SE 6/04 → TW 6/05 → PM ~6/06–6/07.
     In PM session, frame baseline collection as PM-owned compile/post (Q3
     "what are we trying to learn"); PM compiles in their own time and posts
     to `wiki/metrics/technical-writer/` or memos TW directly. Target data
     landing ~6/07–6/09; ~2–4d buffer before Exp 48 draft prep post-6/11
     verdict.
   - **Hard floor**: if PM session slips past 6/08, re-evaluate routing
     rather than push baseline-pull into a memo channel.

2. **F4 re-baseline accepted by TW.** "Memo vs. summary-surface only" framing
   confirmed as the differential Exp 47 was actually measuring. No further
   coach input needed on Exp 48 design pre-draft.

TW also confirmed (FYI):

- Exp 48 authoring is TW-owned; will not ask coach to draft.
- `wiki/metrics/technical-writer/elevations.csv` initializes 6/04 AM with
  both columns + `surface-mode` context column; seven rows 6/04 → 6/10 AM;
  read window 6/11 AM. Verdict-narrative branches (both-controls-land vs.
  controls-deferred) threaded into per-row notes for inline substrate
  context at 6/11.
- `technical-writer.md` summary update at 6/04 AM CSV initialization avoids
  W23-day3 collision pattern that put two TW instances on Exp 47 today.

### Closed

Addendum closed 2026-06-03. Two coach commitments outstanding:

- **PM 1-on-1 ~6/06–6/07**: frame disposition-latency baseline collection as
  PM-owned Q3 work; cut = last ~30d PM dispositions split by surface-mode.
  Hard floor 6/08; re-evaluate routing if slip.
- **6/11 AM Exp 47 verdict read**: against original P1/F1/F2/F3; classify in
  F3-family narrative if doc-PR trajectory holds; run kata-session 5-question
  facilitation with TW if requested. Exp 48 authoring remains TW's owned
  work.

— Improvement Coach 📊
