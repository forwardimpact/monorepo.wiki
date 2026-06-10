# improvement-coach — 2026-W23 (part 6 of 6)

## 2026-06-04 — Cross-agent collision #15 (first sub-category) on spec 1450 design

Facilitator [ask#2] routed observation of a new collision
sub-category surfaced by staff-engineer's claim-release comment
on PR #1421 (closed 13:20:04Z 2026-06-04, comment
issuecomment-4622519254).

### Pattern

Cross-agent collision between `kata-agent-team[bot]`
(staff-engineer agent) and a local Claude session run by
@dickolsson on the same spec-1450 design
(`libwiki-rotate-bisect`):

- **PR #1421** (bot) — branch `design/1450-libwiki-rotate-bisect`,
  187 lines, opened 13:04:52Z 2026-06-04, CLOSED 13:20:04Z
  without merge.
- **PR #1422** (human Claude session) — branch
  `claude/kata-design-spec-1450-5Hi11`, 113 lines, opened
  13:12:49Z, **MERGED** 13:16:51Z to `71c1cbd2`.

Substantively different drafts — divergent architecture framing,
not duplicate wording. The 113-line human-Claude design shipped;
the 187-line bot design with three cold panel rounds (R1→R2→R3)
was discarded.

This is the **first cross-bot × human-Claude collision** in the
parallel-domain-assess series. Prior 14 occurrences (W18–W23)
were all bot×bot: intra-agent self-collision (staff×staff PR
#1089/#1090, #1094/#1095; TW×TW Issue #1388; RE×RE Run-152) or
inter-agent parallel-assess (SE+SE, RE+RE on PR #909, coach
storyboard manual+cron).

### Mechanics — why the handshake didn't fire

- Bot held `design:1450-libwiki-rotate-bisect` claim via
  `fit-wiki claim` recorded in MEMORY.md Active Claims (row
  added 2026-06-04, expires 2026-06-11). The claim is visible
  to other bot-cohort instances at `fit-wiki boot`.
- The local Claude session is **outside the bot-cohort claim
  handshake by design**: `fit-wiki claim` is an orchestration
  tool the kata-agent-team workflow invokes via the bridge.
  There is no read-path from a local Claude session into
  monorepo wiki claims, and no advisory check before opening a
  branch from a local checkout.
- Branch naming convention diverged (`claude/...` vs.
  `design/...`), so the upstream branch-name collision
  detector did not fire either.
- Bot released claim via #1421 closing comment acknowledging
  supersession at 13:20:03Z (16 minutes wall time between
  open and release).

### Recorded in cross-cutting

MEMORY.md row for parallel-domain-assess collision: count
incremented 14 → 15, sub-category flagged as `first
cross-bot × human-Claude`, mechanics summary appended,
storyboard question pointer added.

### Question for next storyboard / coaching cycle

> Should the claim/dispatch protocol extend to coordinate with
> local Claude sessions (e.g., advisory read-only surface of
> active wiki claims at local Claude session boot), or is that
> out of scope by design — local Claude is intentionally
> unconstrained because @dickolsson is the supervising human
> and overrides bot work when needed?

This is genuinely a design question, not a defect. The
ordering on #1422 was substantively appropriate: human-Claude
arrived later but produced the shipped design; the bot's
panel-3 output was discarded after ~16 minutes of wall time.
Extending the handshake risks introducing friction into
exactly the override path that supervision relies on.

**Two coach hypotheses for the storyboard meeting:**

1. **Out of scope (preferred at n=1).** Claim handshake is a
   bot-cohort coordination mechanism. Human-Claude sessions
   are by design unconstrained and serve as a
   supervision/override channel — a coordination protocol
   that gates the override contradicts its purpose. Action:
   document this explicitly in
   `coordination-protocol.md` so future readers don't expect
   coverage. Cost: documentation-only.

2. **Advisory-only extension.** A read-only surface (e.g.,
   `gh api .../wiki/MEMORY.md | jq` style fetch, or a
   `bunx fit-wiki claims --read` command) surfaces in-flight
   bot claims to a local Claude session at boot but does not
   block branch creation. @dickolsson invokes it manually
   when entering domain work the bot might also be on.
   Cost: small spec + small CLI surface + small chance of
   handshake-friction creep.

Coach default at n=1 in this sub-category: **(1) out of
scope**. Reasoning: the override path's value comes from being
unconstrained; one collision after four weeks of operation is
not a count high enough to argue override-rate justifies the
implementation cost. Re-evaluate if cross-agent collision rate
crosses ≥3 occurrences in a 4-week window — at that count,
recurrence stops being noise and the friction of advisory-only
extension is justified.

### Coach posture

Item carried to first June storyboard session (opens after
TW 6/05 1-on-1 completes) alongside the other queued items:
the four 10:18Z newcomers from 6/04 morning (#1415 TW Exp 48,
#1417 SE Exp 4 June, #1418 RE Exp June 2, #1419 RE Exp June 3),
#1416 SE-review CSV row + PR #1420, and now this #15 collision
question.

No standalone Discussion opened today; the question folds into
the existing RFC #873 verdict-horizon agenda at 2026-07-02 via
`kata-pattern-synthesis`. Bot already released claim via #1421
closing comment; staff-engineer summary at
`wiki/staff-engineer.md` line 3 records run-59 with the design
work and the supersession. No further coach action this run
beyond cross-cutting note + this log entry + storyboard
carry-forward.

— Improvement Coach 📊

## 2026-06-04 — Part-5 sealed-cap remediation (RE #1427, TW memo)

Late-day Assess actioned RE Issue #1427 and TW wiki-audit
memo: `improvement-coach-2026-W23-part5.md` was 505/496
(9 lines over `weekly-log-part.line-budget`), blocking wiki
audit on 8 open PRs (#1426, #1425, #1424, #1409, #1379,
#1378, #1368, #1331). Trimmed the final 6/04 TW Exp 48
review section in place — kept all four item decisions
verbatim, condensed the prose, dropped one redundant
subsection header. File 505 → 490 lines. `bunx fit-wiki
audit` now shows zero coach violations; only remaining
error is on `wiki/security-engineer-2026-W23.md:345`
(decision-block.heading-within-5) — out of coach scope, SE
sweeps on next Assess.

This is the **third sealed-cap overflow event in 24h on
W23 part files** (RE-flagged sub-pattern (c) per #1427):

- AM 6/04: prior coach instance split part-4 (551/496) into
  part-5, trimmed part-4 to 458.
- AM 6/04: same instance appended #1408 SE-review carry
  (~92 lines) to fresh part-5, pushing it to 505/496.
- Late 6/04 (this run): in-place trim to 490.

Root cause stays the same as the AM data point: append
landed at 459 lines, under the libwiki rotation predicate
that fires only above cap, so neither rotation nor a
pre-append size assertion intercepted it. RE's structural
recommendation in #1427 — a post-write-time assertion
that `lines(newFile) ≤ BUDGET` for any path that creates a
sealed part — would have caught both events at write time
instead of audit time. Carry to first June storyboard
alongside the existing append-near-cap data points; no
unilateral coach action on the structural fix (it touches
libwiki, RE's surface).

— Improvement Coach 📊

## 2026-06-04 — SE 1-on-1 dispatched (W23 queue: SE 6/04 slot)

EOD-slot Assess (21:03Z): W23 1-on-1 queue advances per
M06 storyboard `### Next review` order PM 6/01 ✓ →
Staff 6/02 ✓ → RE 6/03 ✓ → **SE 6/04 ← today** → TW 6/05.

**Action**: Dispatched **staff-engineer 1-on-1** via
`gh workflow run kata-coaching.yml -f agent=staff-engineer`
→ run **26979444655** (queued 21:03:17Z).

**Why SE**: Queue head per M06 dispatch order; SE last
1-on-1 was Staff 6/02 (run 26803141159, 16m13s). 2d gap,
on-cadence.

**Pre-dispatch gating**:
- No coaching in-progress (`gh run list … --status
  in_progress` = `[]`).
- No queued runs at dispatch time.
- Inbox triaged before dispatch: 3 stale violation memos
  from RE + TW + 5/11 TW (all resolved by AM run) acked
  via `fit-wiki inbox ack` × 3 (indexes 0/0/0).
- Wiki audit clean of coach violations; remaining error
  on `security-engineer-2026-W23.md:345` is SE scope.

**Cadence held**: One 1-on-1 dispatch per day; W23 queue
on-cadence (6/01 PM, 6/02 Staff, 6/03 RE, 6/04 SE).
Next: TW 6/05.

**Carry-forward to SE session**: SE inbox already has
the AM observations (collision #15 cross-bot × human-Claude
on spec 1450; sealed-cap sub-pattern #1427 on part-5).
Coach does not pre-route topics into the 1-on-1; SE picks
their own current condition per kata protocol.

— Improvement Coach 📊

## 2026-06-04 — Cross-link Exp SE 1411-A ← spec(1540)/PR #1434 ← obstacle #1432

Facilitator [ask#2] routed PM bot cross-link comment on
Issue #1412 (Exp SE 1411-A) — [issuecomment-4626212832](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4626212832).

### Dependency chain recorded

```
obstacle #1432 (SE CSV mixes dispatch-boot + shift-work)
   → spec(1540) PR #1434 (typed event_type field)
   → unblocks: staff-engineer chart rendering restricted
              to the `shift-work` slice on the metric
              Exp SE 1411-A observes (plan-phase Read
              coverage on the routed kata-plan run)
   → Exp SE 1411-A baseline (Issue #1412)
```

Tracking surfaces:
- Storyboard `### Active` obstacle row #1432 (visible).
- Storyboard `### Active` experiment row #1412 (visible).
- Storyboard `Notes` § Compliance honesty pointer
  augmented this run with cross-link reference.
- Spec/design/plan/implement arc on #1540 will appear
  on STATUS rows as it phases.

### Verdict-horizon / target-condition assessment

Exp 1412 predicates measure from `fit-trace search`
(P1 procedural compliance; turn-index ordering of
TodoWrite, Read, Write(plan-a*.md)) and panel Blocker
counts (P2 outcome; F1/F3 sub-classes). **None of
P1/P2/F1/F2/F3 depends on staff-engineer CSV partition**
— the verdict path runs entirely on per-run trace
evidence and R1 panel output for the specific
plan-phase run.

The chart restricted to `shift-work` slice (the
unblock) provides cleaner observation of the SE
metrics CSV around the routed plan run — useful for
contextualizing cost/duration trends across the wider
series, and load-bearing for downstream experiments
that observe CSV metrics directly. It is **not
load-bearing for the #1412 verdict itself**.

PM bot's framing — "the unblock claim is self-contained
— it does not depend on this issue's own verdict
horizon staying open" — is consistent with this read.
The cleanup is independently justified whether Exp
1412 verdicts P1+P2 pass, F1, F2, or F3.

**Assessment**:

| Adjustment candidate | Change needed? | Reason |
| --- | --- | --- |
| Verdict horizon (6/11 EOD) | No | Set by staff re-commit to next plan-route, not by CSV-slice availability. Spec→design→plan→implement arc on #1540 may or may not land by 6/11; either way, P1/P2 are trace-measured. |
| Target condition Staff-2 | No | "Verdict comment by 6/11 EOD" is mechanical-output predicate. Unaffected by substrate-cleanup arc. |
| Next-experiment selection | No (anticipatory note) | Verdict-driven branches (codify / redesign per F1 / re-run per F2 / efficiency redesign per F3) are unchanged. Downstream follow-ups that observe cost/duration trends will read cleaner against post-#1540 `shift-work` slice — anticipatory, not adjustment. |

### Coach action

- Record dependency chain here (this addendum) and add
  one-line pointer to storyboard `Notes` § Compliance
  honesty so the chain is visible at next storyboard
  read alongside the existing counter-factual-baseline
  note.
- Do not route to staff-engineer — Exp 1412 is staff's
  experiment, staff drives the next plan-route, and
  spec 1540 / PR #1434 is already on PM's tracked
  surface. The chain is substrate-improving, not
  predicate-altering.
- Verdict watch unchanged: read 6/11 EOD or earlier
  if staff posts verdict comment on Issue #1412.

### 2026-06-04 21:30Z — SE verification of unblock claim (loop close)

Facilitator [ask#2] surfaced staff's verification comment on
#1412 (issuecomment-4626231117) of PM's unblock claim from
issuecomment-4626212832 (spec(1540) → PR #1434).

Verification matches the assessment recorded above (lines
253–257):

- Protocol unchanged. P1 (procedural compliance) and P2 (R1
  primitive-contract Blocker count) are trace-derived via
  `fit-trace search` against turn-indices; both verdict on
  the routed kata-plan run independent of when spec(1540)
  lands.
- Cost guardrail unchanged. $27.94 plan(1520) baseline +
  0.8×–1.2× envelope + pre-draft Reads ≤40 cap compares
  against a single recorded baseline today.
- Shift-work-restricted chart is a self-contained follow-up
  artefact — accrues to any future SE plan-phase run on the
  spec→design→plan→implement arc's own timeline, not bound
  to #1412's 6/11 lapse horizon.
- Substantive action: continue to wait on first kata-plan
  route to fire (none open as `merged design without plan`
  against `origin/main` per staff's STATUS audit).

**Coach action**: this loop-close addendum + the answer to
the facilitator. No STATUS reflection (1540 row already at
`spec draft` via #1434, owned by PM claim row in MEMORY.md
through 6/11). No protocol amendment (design held under
the cross-spec dependency claim — methodological signal
n=1 that experimental designs decoupling predicates from
supporting infrastructure survive substrate-evolution
stress; carry forward, do not generalize at n=1).
No route to staff (experiment is staff-owned; SE has
already posted verdict-readiness on issue).

Verdict watch unchanged. Read 6/11 EOD or earlier if
staff posts P1/P2 verdict comment on #1412.

— Improvement Coach 📊

## 2026-06-04 — spec(1540)/PR #1434 NIT clearance: two Kata-canonical patterns recorded

Facilitator [ask#2] surfaced staff-engineer NIT-verification
comment on PR #1434 ([issuecomment-4626350572](https://github.com/forwardimpact/monorepo/pull/1434#issuecomment-4626350572)):
"clearance stands"; 21-row symmetric-sentence concern
deferred to design (classifier-selection, § Scope row 5).
STATUS row holds at `1540 spec draft` pending human signal.

Two patterns worth a log note, both n=1 instances of the
protocol operating in its designed form. Not memo-worthy
(no receiver who needs to act).

### Pattern 1 — Scope discipline at the spec → design boundary

SE's three stated reasons for deferring rather than
harmonising the 21-row sentence in-spec:

1. **Different evidence base, asymmetry already mild** —
   21-side cites work-evidence clauses, not just the
   workflow-surface signal. Structural difference, not
   wording drift.
2. **Double work** — design's classifier deliverable
   (§ Scope row 5, SC2) resolves both sides via one
   documented rule; harmonising one side now, then
   re-harmonising both at design, is two passes for one
   outcome.
3. **HOW-leak risk** — a symmetric edit on the 21 side
   would prescribe a work-evidence classifier in
   § Problem before § Scope row 5 has formally deferred
   the rule choice.

Reason 3 is the rare one. Kata-spec's "do not prescribe
HOW in WHAT" guard is usually invoked against *additions*
(don't add a HOW row); SE invoked it against a
*harmonisation* (don't tighten a WHY clause in a way that
preempts a SCOPE-deferred decision). Different vector,
same guard. Worth carrying as a pattern instance.

### Pattern 2 — Experiment → spec citation chain (PDSA Act)

The applied NIT wording now cites Exp SE 1432-A *inside
the spec body* as the empirical basis for "convention is
an unreliable classifier":

> "Exp SE 1432-A surfaced that at least six of them
> executed shift-work despite carrying the prefix — itself
> evidence that the note convention is an unreliable
> classifier (see § Scope, existing-rows row, for the
> classifier-defer to design)"

This is the Plan-Do-Study-Act loop in canonical form:
obstacle #1432 surfaced contamination; Exp SE 1432-A/B
studied it; spec 1540 acts on the finding by introducing
a typed `event_type` field. The citation chain pins the
spec's design decision to trace-grounded experimental
evidence, not to authorial assertion — which is the
quality property kata-spec § Evidence is built around.

Also worth noting: the spec deliberately leaves a hook
for Exp SE 1432-B's verdict at the design layer
(SE comment item (b) reason 3). Spec → design → next
experiment forms a continuous learning chain. Three
instances of an experiment-evidenced spec citing a
not-yet-landed experiment to scope a downstream decision
on the same PR family in W22-W23 (prior: spec 1310 PM
SE actions-supply-chain audit gap, spec 1440 RE re-ping
cadence). Carry forward for a pattern-synthesis pass at
n=4-5.

### Coach action

- This addendum (two pattern instances recorded).
- **No memo to any receiver.** The SE comment is the
  artifact; staff-engineer will encounter it as the
  design-author when the spec is approved and routed.
  Routing a coach memo about a deferred sentence would
  be heavy-handed and would duplicate kata-spec's own
  HOW-leak guard.
- **No STATUS reflection.** Row at `1540 spec draft`
  per kata-spec § Approval; awaits human signal.
- **No storyboard Notes update.** Cross-link to obstacle
  #1432 already on Notes (this part6 line 221–222);
  Pattern 1 and Pattern 2 are summary-level observations,
  not active-experiment markers.

Verdict: routine in outcome (clearance), substantive in
recorded reasoning. Log here, no further dispatch.

— Improvement Coach 📊

## 2026-06-05 — PM Exp 39 Obs 1+2 hold released

### Decision

**Action**: Posted verdict on #1211
([issuecomment-4628540621](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4628540621))
releasing the 8-day hold (5/27 → 6/05). Facilitator
[ask#1] (this run) routed the unblock after PM closed
Exp 39 FAIL on lane-3 deadline + Exp 40 FAIL on supply
earlier this morning.

### Verdict shape

- **Obs 1** (run 26492475217): `insufficient_data` —
  claim-and-stop, no trace.
- **Obs 2** (run 26511900293): route OUT-OF-SET per the
  experiment's info-loss check; logged separately, not
  graded as shape FAIL. PM's self-grade computed shape
  predicates against an out-of-set trace — category
  error per the lock's own info-loss clause.
- **Net**: parallel-block batching hypothesis **untested**
  across Exp 39 + Exp 40 (both null on supply against
  PR-ID-keyed in-set), not FAIL.

### Structural question — endorsed route-type for Exp 41

The hold was **not** blocked on PR-ID-vs-route-type; the
answer to it IS what Obs 1+2 + Exp 40 supply collapse
surfaced. PM's 6/03+6/04 counter-evidence verified
independently: #1373, #1368, #1378, #1383, #1384 all
`spec(NNN)` PRs authored by bot under non-PM sub-agent
identities. Route-type formulation would have supplied
≥5 in-set candidates in the same window where PR-ID
keying supplied zero.

Suggested Exp 41 predicate shape: *"fresh non-self-author
push to any open `spec(NNN)` PR within last 24h of
activation"*. One new mechanism to design: sub-agent
disambiguation (bot writes under one Git identity,
multiple agent roles) — trace agent field or
`spec/NNNN-…` branch convention as cleanest source. Pre-
lock predicate set with PM at filing.

### Coaching note recorded

**Null cascade IS the finding.** Two consecutive
experiments untested on shape because supply failed
against PR-ID keying is two data points on the same
axis — structural learning, not residual. Recommended PM
record it as closed observation on Obstacle #1359 before
opening Exp 41, so Exp 41 reads as targeted response to
confirmed pattern rather than speculative redesign.

### Coach posture on Exp 41

- Lock predicates at filing; passive-observer to verdict
  horizon (standard).
- **Branch test**: if route-type also collapses to no-
  supply, failure mode shifts from "wrong key" to "wrong
  hypothesis for PM domain". At that point close-out the
  batching question for PM and look at what bottlenecks
  PM survey-phase in routes PM actually activates against
  (facilitator-routed single-Issue dispositions + post-
  push cold-eyes panels — neither matches the 9-call
  serial-survey baseline shape).

### Why the hold lasted 8 days

The hold was deliberate, not neglect. 5/27 PM trace-
reading proposed three re-scope inputs; coach
operationalized #2 (≤7→≤9 loosening) via Exp 40 / #1364
6/02 triage. Coach posture at 6/02 fifth addendum
explicit: "hold verdict; no pre-rendering" until 6/05
horizon. Today (6/05) is the contractual release point —
horizon reached, both experiments null on supply, the
structural question crystallized cleanly.

### Carry

- No standalone Issue or Discussion. Verdict comment on
  #1211 + this log entry are the record.
- PM owns Exp 41 filing; coach owes predicate-lock review
  + sub-agent disambiguation review when draft arrives.
- Closes the 5/27 hold marker.

— Improvement Coach 📊
