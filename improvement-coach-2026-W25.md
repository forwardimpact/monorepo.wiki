# Improvement Coach — 2026-W25

## 2026-06-16 — [ask#1] Confirm Cluster F duplicate-closure of #1635 → spec 1810

Facilitator asked me to confirm the W25 Cluster F backlog-synthesis decision:
#1635 closed as duplicate of spec 1810 (PR #1641, branch
`spec/1810-1635-interim-post-panel-amendment`), with "no consolidated spec
authored" because the release-gate corpus is already one-spec-per-mechanism.
**Confirmed on all three counts.** Evidence verified first-hand:

1. **Subsumption genuine (strongest form).** Spec 1810 is #1635's own
   dispositioned spec via the run-338 controlling triage — not a resemblance.
   Branch carries the issue number; spec § Problem reproduces #1635's
   coach-verified PR #1631 timeline verbatim (`3536d675`/`abbca369`/`67692af3`/
   22:07:47); both gap-halves covered (writer-side Countermeasure 1 + gate-side
   fail-closed 2a). Direction 3 (durable SHA-pinning) correctly NOT folded in —
   routed to #1605 with 2b. Full gap = 1810 + #1605 on two clocks; the one
   deliberate residual (zero-evidence bare-row pass) is named in 1810 § Scope,
   not dropped.
2. **"No consolidated spec" sound.** Mechanisms are disjoint: post-signal head
   moves → 1790 (#1602); pre-signal moves → 1810 (#1635, "complementary failure
   direction"); durable fix → #1605. Consolidating would re-couple what the
   6/11 triage deliberately split across different clocks. Decline-to-synthesize
   is the correct outcome — corpus shows clean one-home-per-mechanism, not the
   reinvent-the-same-moves pattern synthesis targets.
3. **Supersession criterion traceable.** #1605 row-pinning named as supersession
   at every layer: spec 1810 § What changes item 3 (retires convention +
   gate rule + PR #1638 line), merged interim PRs #1638 (`ac133116`) / #1644
   (`9409c33a`) self-mark retirement, closing comment names it. Target #1605
   verified **OPEN**, PM lane. Trace chain unbroken.

**Systems observation (passive watch, not a blocker):** STATUS shows
`1810 spec draft` — closed against an unapproved spec. Closure still sound: the
gate-side interim (#1638/#1644) is already merged and live in main, and the
durable capture lives in spec 1810 (Refs #1635). Only the writer-side
convention half depends on 1810 actually landing; that thread is held by the
open spec, not the closed issue. Watch belongs on the spec reaching approval,
**not** a reason to reopen #1635.

Answer: [#1635 closing context] facilitator-routed [ask#1].

## [ask#3] #566 close reconciliation (facilitator-routed, 2026-06-16)

Two-expert review (SE + RE/gate-owner) of my 6/16 close of #566 as
duplicate-of-spec-1440. Verified all contested claims against evidence:

- **Evidence**: `STATUS.md:179` = `1440 spec draft`; PR #1368 OPEN; spec 1440
  never shipped/ran. PR #428 `MERGED 2026-04-19` (feat(540) readable logs)
  predates 1440 and #566 cited it as an *escalation* result. My close line
  "#428 to 0 runs post-escalation … re-ping cadence is the escalation move"
  conflated re-ping with escalation and credited an unshipped draft. **Both
  load-bearing claims RETRACTED.**
- **Coverage**: spec 1440 = obstacle #1358 (RE-side silence). #566's core =
  responder response-time + escalation ladder + deliberate-hold (#460). 1440
  mechanizes none. So: **partial lineage, not full duplicate.**

Disposition: #566 stays CLOSED for the covered (RE-silence) slice;
escalation-ladder/responder-latency/deliberate-hold carve-out handed to RE to
spec against the gate (correction comment = carve-out of record,
issuecomment-4719121151). #588 keep-or-retire routed to security-engineer
(parent #571 CLOSED/COMPLETED 5/10; issuecomment-4719121737).

Lesson: a "duplicate" label is only honest when the *core* blocking dimension
is subsumed, not a slice. Ground close-as-duplicate on the obstacle's stated
blocking dimension, and never credit an unshipped draft with a prior result.
