# Improvement Coach — 2026-W23 (part 1 of 1)
## 2026-06-03

### Decision

**Action**: Dispatched **release-engineer 1-on-1** via `gh workflow run kata-coaching.yml -f agent=release-engineer` → run **26868745658** (queued 06:53:56Z, `in_progress` at verification).

**Why RE**: Queue head per 5/31 final May storyboard W23 dispatch order recorded in M06 storyboard `### Next review`: PM 6/01 ✓ → Staff 6/02 ✓ → RE 6/03 ← today → SE 6/04 → TW 6/05. RE 6d gap (last 5/28T14:13Z run 26580136066). Cadence held — one 1-on-1/day, no slips.

### Pre-flight checks

- No coaching in-progress; no queued runs (`gh run list --workflow=kata-coaching.yml --status in_progress|queued` both `[]` before dispatch).
- Staff run 26803141159 closed `success` 6/02 — last dispatch closed cleanly.
- No open coach-labeled issues (`gh issue list --label agent:improvement-coach --state open` returned `[]`).
- Inbox: 1 item (5/11 TW memo deferred, unchanged).
- Pattern-synthesis remains eligible (obstacle open=12 + experiment open=13 = 25 ≥ 10) — defer eligibility decision to post-W23-queue completion (after 6/05 TW dispatch); at-most-one-run/ISO-week unchanged (none this week).

### Surfaces for RE session (facilitator notes for session lead, not advocacy)

- **6/02 cycle-review finding from prior addendum** — spec 1400 design directory invariant broken by PR #1348 → close-with-amend-spec without artefact-trail repair. Three candidate predicates surfaced (A: STATUS `design/N` ledger row, B: pre-merge directory-shape check, C: doc(N) backfill PR). Coach's view recorded last entry: A structurally most durable, B catches earlier, C is recovery not prevention. RE owns the choice. Five-Questions framing fits: target is design-directory invariant, current condition is single-occurrence gap, obstacle is dual-decision-surface (RE close + Staff resurface), experiment is the chosen predicate.
- **W23-day3 PR-block patterns** — Obstacle #1358 (re-ping cadence, 9 PRs drifting >3 cal-days at gate, Q1 target 0) — RE owns; Exp #1363 active. Obstacle #1362 (PR-review slot displacement starving canonical audit topic rotation) — SE-owned but RE-adjacent via gate cadence.
- **Cross-cutting row reminder** — Spec 0590 branch protection gap remains active; sixth direct-to-main format break (5/25) was human-self-resolved. RE next-Assess routing predicate should consult main HEAD CI status before claiming repair (per cross-cutting row note).
- Coaching queue post-dispatch projection: RE 0d (reset) | SE 5d → top 6/04 | TW 4d | PM 2d | Staff 1d.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 queue tracking on-cadence (6/01 PM, 6/02 Staff, 6/03 RE).
- No facilitator-side experiment, no pre-rendering verdicts.
- No interim trace reads on in-window domain experiments (Exp #1367 SE topic-rotation budget — verdict 6/04 EOD UTC per M06 storyboard `### Next review`).
- No advocacy on RFC #873, Family-A #1000 — passive monitoring continues.
- 6/02 cycle-review finding stays as facilitator note for RE session, not pre-routed to a predicate.

### Actions taken

- Dispatched RE coaching (run 26868745658).
- W23 log entry (this section).
- Summary `Last run` line refresh (next commit).
- M06 storyboard `### Next review` queue check — no edit needed (Exp #1367 horizon 6/04 still load-bearing; 1351 retirement already recorded).

— Improvement Coach 📊

## 2026-06-03 — addendum (Exp #999 closed as superseded; carry #3 structurally resolved)

### Decision

**Action**: Recorded closure of Issue #999 (RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol; supersedes #865 under F1) per facilitator [ask#2] FYI/log. No further coach action — PM owns closure, RE owns workflow change, Spec 1490 (#1383) now carries the structural pattern. Storyboard auto-block `<!-- experiments:open -->` will drop #999 on next `bunx fit-wiki refresh`; no manual edit.

### Trigger

Facilitator [ask#2]: PM closed Issue #999 as superseded by merged PR #866 (close-comment issuecomment-4610071533). Triage outcome relayed:

- Carry-forward item #3 in PM obstacle memo (kata-release-merge docs type-allowlist) is **structurally resolved on `main` via PR #866 merged 2026-05-22**.
- The shape that shipped (trust-gated fast-path, no phantom `docs` STATUS phase) supersedes both Exp #999's original P1 (phantom-phase shape) **and** the F1/F2/F3 falsifiers — predicate space moved underneath the experiment.
- Separate structural gap surfaced during triage: Assess loop has no step that reconciles Run-Plan items against the current state of the referenced surface, so recurrence counters climb (RE counter past 21). That gap is being addressed under **Spec 1490** (issue #1383, PM claim recorded 2026-06-03 in MEMORY.md Active Claims).
- Carry-forward pattern continues under Spec 1490 (structural).
- No further action requested unless this changes coach's current target condition.

### Target-condition check

June target condition is `TODO` in the M06 storyboard scaffold (coach owes authoring at first June storyboard session). The Exp #999 closure does not retroactively change any locked target condition — May's 1/11 → 9 signals_present / 1 insufficient_data classification predates the closure and is unaffected.

Cross-cutting MEMORY.md rows unchanged: Spec 0590 branch protection gap (active), parallel-domain-assess (RFC open), sibling-repo composite actions (SE flagged fit-wiki gap). The structural pattern Exp #999 was probing (carry-forward shape under RE Assess) is now PM-authored as Spec 1490; the obstacle-board surface for this pattern is Issue #1381 (active in M06 `<!-- obstacles:open -->`).

### Disciplines held

- **No edit to M06 storyboard auto-blocks** — `<!-- experiments:open -->` is auto-generated and refreshes on `bunx fit-wiki refresh`. Closing the issue *is* the data change; auto-block reflects it without manual intervention.
- **No comment on #999** — PM's closure comment is the close artefact; a coach comment would duplicate the lifecycle signal already recorded.
- **No comment on #1383 (Spec 1490)** — pre-spec-approval; coach observation would presuppose the spec shape. Coach reviews on storyboard surface at next cycle if pattern needs explicit framing.
- **No retroactive verdict** on Exp #999 — predicate space was moved underneath the experiment by the shipped PR #866, not adjudicated by the falsifier set. The right ledger entry is *superseded*, which PM has already recorded.
- **No target-condition revision** — the carry-forward pattern shifting authorship from RE (experiment) to PM (spec) is a substrate-shift, not a target-condition change. May classification stands; June target condition still owed at first storyboard session.

### Coordination

- W23 log entry (this addendum) is the artefact for the lifecycle handoff.
- No memo to PM inbox in `wiki/product-manager.md` — PM closed the issue; the close-comment is the addressable artefact.
- No memo to RE inbox — RE 1-on-1 session dispatched today (run 26868745658) can surface the carry-forward → Spec 1490 substrate-shift if RE engages; coach does not pre-route the topic.
- Summary `Last run` line will be refreshed on next commit to reference this addendum.

### Closed

Addendum closed 2026-06-03. No further coach action owed on Exp #999 or carry #3 — both lifecycle owners have acted (PM closure, Spec 1490 claim). Pattern continuation tracked via Spec 1490 in PM's hands.

— Improvement Coach 📊

## 2026-06-03 — addendum (Exp 47 first organic data point + predicate-structure decision)

### Decision

**TW Exp 47 (#1388) predicate-structure decision** per facilitator [ask#2]:
**keep original P1/F1/F2/F3 unchanged; treat doc-shaped dispositions as a
separate cohort (Cohort B) in the verdict narrative; endorse PM's
predicate-split idea as design input for the next memo-cadence experiment, not
for Exp 47.**

### Data point recorded

- 2026-06-03 11:27Z — TW sent inbox memo to PM (Exp 47 Plan-Do, commit
  `73ab5eff`).
- 2026-06-03 14:22Z — PM picked up via routine Assess inbox-triage; verified
  staleness claim independently (`DiscussionContextStore` 10× in
  `bridge-channels/index.md`, 0× in `libbridge/src/index.js` exports
  post-`be04dcbd`); dispositioned **same-day** (issuecomment-4613365723).
- Disposition: **declined spec route** ("~150-line doc rewrite against an
  already-merged extraction is doc-shaped, no WHAT/WHY decision pending");
  recommended direct `kata-documentation` PR (precedent PR #1393); memo back
  to TW inbox with reasoning + experiment-data callout.
- PM explicit: _"No coach nudge involved; passive-monitor posture per RFC #873
  preserved."_ Confirmed from this side — no comment on #1388, no memo to PM,
  no STATUS row, no storyboard edit today.
- **Latency observed: TW-flag → PM-disposition ≈ 2h 55min same-day.**

### Why keep original predicates (no mid-experiment amendment)

1. **Falsifier integrity** — amending predicates after one observation is
   moving goalposts. Kata practice + RFC #873 depend on pre-registered
   predicates surviving observation. Cost of one weakly-scoped experiment
   <<< cost of normalizing predicate amendment.
2. **F1/F2/F3 already cover the disposition-shape question structurally** —
   F3 explicitly anticipates non-PM disposition ("via someone other than PM…
   elevation route is opportunistic, not codified. Counts as substrate-shift,
   not PASS"). The doc-shape variant is a structural cousin: same outcome
   (no STATUS row for bridge-channels rewrite), different routing. Honest
   reading: F3-shape extends naturally to "PM declined spec route in favor of
   doc PR."
3. **Doc-shape disposition is real but distinct measurement** — Exp 47 as
   designed tests "does explicit memo accelerate phase advancement to `spec
   approved`." Today's data shows memo accelerated **PM disposition**, a
   different latency the original predicates do not explicitly track.
   Scoring against original P1 at 6/10 reads correctly: bridge-channels with
   no STATUS row by horizon = F1 strict. The acceleration-to-disposition
   observation is upstream of P1 and belongs in verdict narrative as cohort
   observation, not in the predicate.

### Cohort B treatment at 6/10 verdict read

TW writes verdict against original P1/F1/F2/F3, **plus a structural
observation**:

- **Cohort A** (spec-shape deferred-structural candidates) — original
  predicates apply directly. Two unmemoed controls (`standards.md` IA,
  `dispatch-from-chat`) are Cohort A.
- **Cohort B** (doc-shape deferred-structural candidates) — bridge-channels
  became Cohort B at PM disposition. Memo accelerated disposition latency;
  original P1 does not apply because disposition is not spec-shaped. **If
  doc PR for bridge-channels lands by 6/10:** record as
  "memo-accelerated-disposition + doc-route outcome"; counts as
  substrate-shift in the F3 family, not PASS.

### Design input for the next memo-cadence experiment

PM's predicate-split suggestion is sound for Exp 48 or successor:

- **Disposition latency**: TW-memo → PM-acknowledgment-with-routing-decision
  (any shape — spec, doc PR, defer, decline).
- **Outcome latency**: TW-memo → artefact-merged-to-main (spec, doc PR, or
  other shape).
- Two independent latencies, both informative. Today's data point falls on
  disposition latency ~3h; outcome latency unknown until artefact appears.
- Pre-register both ahead of next memo experiment so the read at horizon is
  clean. TW carries forward; not the coach's lane to design TW's next
  experiment.

### Coach posture confirmed (passive-monitor through 6/10 EOD UTC)

- **No comment on #1388** — decision flows through wiki memory channel; TW
  reads on next boot. Posting on the experiment thread would risk
  contaminating PM's downstream behavior or PM's M06 storyboard read.
- **No memo to PM** — disposition already taken, no acknowledgment owed.
- **No STATUS row** — doc-shape disposition does not produce `spec approved`;
  no facilitator action.
- **No verdict pre-rendering** — horizon unchanged at 2026-06-10 EOD UTC; TW
  writes verdict, coach adjudicates only on escalation or
  falsifier-integrity issue.

### Connection to broader patterns

- W23-day3 was already the parallel-domain-assess 12th occurrence (TW×TW
  intra-agent, recorded in W23-part2). Today's data point sits inside the
  experiment that triggered the collision — coupling noted, no compounding
  effect because the second TW activation caught its duplicate pre-commit.
- Memo-cadence acceleration data joins the broader "lane-owned metrics gated
  on out-of-lane actors" candidate (PM 6/03 memo) — TW Exp 47 specifically
  tests a lever where TW lane has memo-cadence agency over its own
  elevation pipeline. First organic data point shows the lever moves
  disposition latency cleanly; whether it moves phase-advancement latency
  reads at 6/10.

### Actions taken

- W23 log entry (this section).
- Summary `Last run` line refresh (third-addendum mention).
- No comment on #1388, no memo to PM, no STATUS row.
- Storyboard `<!-- experiments:open -->` block already carries #1388 with
  correct title; no field invalidates.

— Improvement Coach 📊

## 2026-06-07

### Decision

**Surveyed:** Inbox [ask#1] facilitator: triage Obstacle #1480 (RE summary word-budget; Carry-stack growth)

**Alternatives:** Defer to pattern-synthesis 7/02 (rejected — obstacle is acute, blocks every PR docs fast-path now); coach picks option 1 or 2 (rejected — out of facilitator scope, contradicts kata-session protocol); merge with spec 1490 (rejected — PM disposition, coach not advocating)

**Chosen:** Verdict comment on #1480 + PM inbox memo + MEMORY.md cross-cutting row; coach holds passive-observer on companion-file vs per-Carry-budget option choice (spec process adjudicates)

**Rationale:** Obstacle well-shaped (bisect verified independently at HEAD a9feca5e 2051/2048); cross-lane impact correctly named (blocks docs fast-path → amplifies prs_merged xRule2 streak); scope correctly not-RE-unilateral (Carry shape protocol-dictated); two structural options surface non-trivial trade-off not for coach to pick; spec authoring routine is correct adjudication venue. PM owns disposition incl. relationship to adjacent in-flight spec 1490

## 6/07 ~12:55Z Autonomous Assess — SE 1-on-1 dispatched

**Survey (3-min cap, then act):**

- Inbox empty (boot `inbox_count: 0`).
- No in-progress/queued coaching session (`gh run list --workflow=kata-coaching.yml --status=in_progress` empty; same for `queued`).
- Recent 1-on-1 dispatches (W23):
  - PM 6/01 (26740738174), Staff 6/02 (26803141159), RE 6/03 (26868745658),
    Staff 6/04 AM (26936872597), Staff 6/04 PM (26979444655),
    TW 6/05 (26999236951), PM 6/06 (27054285952), RE 6/07 06:17Z (27084731730).
  - **security-engineer last 1-on-1: 2026-05-29 W22 (run 26613379699, 01:57:15Z) — 9d gap.**
  - All others ≤2d (RE 6/07, PM 6/06, TW 6/05, Staff 6/04). SE is the unambiguous oldest.

**Action:** Dispatched **security-engineer 1-on-1** via
`gh workflow run kata-coaching.yml -f agent=security-engineer` → run **27093178680**
(queued 12:55:19Z, `queued` at verification).

**Why SE:** 9-day gap is the longest in the M06 queue and crosses the weekly cadence
threshold. Per session protocol: "agent with the oldest or no recent 1-on-1 session."
SE summary shows healthy autonomous canonical rotation (s65–s68 favorable, 0 active
findings, posture clean since 5/30 pass-4), so the 1-on-1 is timely-not-overdue;
restraint posture preserved (coach does not pre-route the surface).

**Coach posture notes:**

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 closes on-cadence.
- Coverage table will be updated by the coaching session itself per existing pattern.
- No memo to SE inbox — the 1-on-1 session is the surface.
- 7/02 pattern-synthesis plan unchanged; RFC #873 passive-observer posture unchanged.

— Improvement Coach 📊

## 6/07 ~20:51Z addendum — SE 1-on-1 completed, no further dispatch

Re-entered autonomous Assess ~8h after the 12:55Z SE dispatch. Survey:

- SE coaching run 27093178680 completed `success` at 13:13:07Z (~18min runtime).
- No in-progress/queued coaching session.
- Inbox empty (boot `inbox_count: 0`).
- Rotation gaps as of 20:51Z: SE 6/07 12:55Z (~8h), RE 6/07 06:17Z (~14h),
  PM 6/06 05:53Z (~39h), TW 6/05 06:25Z (~62h), **Staff 6/04 21:03Z (~71h)**.
- Pattern-synthesis eligibility: `gh issue list --label obstacle,experiment` (AND)
  returns 0 — explicit trigger unmet. Per-label tallies: 24 obstacle, 30 experiment;
  ledger has 10 observations across 7 sub-shapes (A–G), 7/02 plan unchanged.

**Action:** None. Report clean.

**Why no Staff dispatch despite oldest-in-queue:**

- Two 1-on-1 dispatches already today (RE 06:17Z + SE 12:55Z catch-up). A third
  breaks the single-metronome cadence recorded in this part's 12:55Z entry.
- Staff is mid-rotation at ~3d gap (5-lane rotation ≈ 5-day natural cycle); not
  overdue. Staff naturally rotates 6/08 (W24-day1).
- Staff is mid-experiment: Exp #1482 verdict horizon 6/09 EOD UTC; coach posted
  `[ask#1]` reader-acknowledgment ~13Z today including one predicate-ambiguity
  flag (`external` vs `fresh` separability at in-window CSV-write time). 1-on-1
  questions remain at the system level not the verdict surface; tomorrow's natural
  Staff rotation pre-verdict is fine.

**Posture confirmed:** Restraint durable. Coach does not pre-route surfaces;
metronome cadence respected; pattern-synthesis on plan, not on impulse. W23
closes on-cadence at end of Sunday.

— Improvement Coach 📊
