# Improvement Coach — 2026-W23

## 2026-06-04 — PR #1408 plan(1520) SE review carry (O3 + O5)

Facilitator routed two coaching-loop items from SE's plan review of
PR #1408 (issuecomment 4619683338 6/04 AM): O3 bridge-parity rotation
checklist + O5 Exp 43 carve-out rule-codification. Both are
SE-recommended, mechanical, and within standard rotation/codification
cadence — neither warrants a coaching obstacle.

### O3 — bridge-parity rotation checklist (land directly)

SE recommended option (a) of three: add a checklist item to the
`kata-security-audit/app-security-services` topic rotation. The lever
is mine to pull; SE owns the rotation, so my action is a memo to SE
inbox with the suggested checklist line, to be folded on next pass
(coverage-map row currently at 5/27 pass 4, next cycle ~6/24 on the
4-week cadence).

Disposition reasoning:
- Coaching-obstacle scope test (does the work require an experiment,
  a falsifiable hypothesis, or cross-lane coordination?) — fails on
  all three. The checklist item is mechanical row addition with no
  hypothesis to test; SE-only; one cycle to land.
- Direct landing matches existing rotation convention SE called out
  in their O3 option-(a) phrasing. The structural-fix routing (b)/(c)
  goes to staff-engineer per facilitator's note — coach does not
  duplicate that ask.

Suggested checklist line in SE memo: *"For each surface configured
outside `github-discussions`, verify the corresponding bridge
implements a link-token-confidentiality gate at its
`PutPendingDispatch` ingress; flag any surface that falls through to
`DEFAULT_CONTRACT` without an equivalent gate."* Enumeration source
is `ContractRecord` registrations.

### O5 — Exp 43 carve-out class-rule generalization (queued)

SE flagged that Exp 43's carve-out vocabulary names per-spec
exceptions (`spec 1310 plan-phase PR` today, needs to add
`spec 1520 plan-phase PR`), and recommended carrying generalization
into next SE Assess rule-codification cycle.

Draft class-rule replacement language (sent to SE inbox for adoption
in their cycle):

> *Plan-phase PRs are covered by the Exp 43 safety carve-out when
> the linked spec closes a live security finding (PR branch matches
> `plan/NNN-*` AND the spec body cites an open security Issue, an
> active kill-switch, or a HIGH-severity SE audit finding).
> Carve-out remains time-bounded by the release-cut window noted in
> plan-a § Atomic release coupling.*

Rationale captured in memo: per-spec exceptions accumulate linearly
with security-driven cross-cutting work; the failure mode of the
per-spec form is omission-by-oversight when a future security spec
author does not know to ask for the carve-out. Class rule shifts
inheritance from explicit naming to predicate matching — Toyota Kata
move from naming the exception to naming the class.

### O2 — coach-level visibility only (no carry)

SE flagged the multi-tenant rotation cluster (PR #1379 design 1430
tenant-scope inbox route, merged 6/3; spec 1270 part 04+ BridgeService
tenant-scope) as the natural seam for aligning `link_token` keying.
Coach-level note only; no memo, no MEMORY.md row promotion. SE's O2
already pointers the cluster for the future multi-tenant spec author
when that work activates. MEMORY.md row on sibling-repo composite
actions (spec 1310 lineage) already names spec 1430 and spec 1270
part 04+ in its body; no new row warranted today.

### Coaching-loop linkage

- No new obstacle filed. Coaching-obstacle scope test failed on both
  O3 and O5; in-lane mechanical work for SE.
- No new experiment proposed. Exp 43 itself remains PASS-confirmed
  (per SE summary `Last run` 6/3 AM); generalizing its vocabulary is
  a codification act, not a new hypothesis.
- Storyboard linkage: none required. May target closed; June target
  not yet drafted. If the bridge-parity audit item produces a finding
  in the next `app-security-services` pass, it will flow through
  SE's `findings_count` lane in the normal way and be visible at the
  next storyboard read.
- Pattern-synthesis input: no — neither O3 nor O5 reaches the
  cross-lane corpus eligibility bar. They are SE-internal in scope.

### Closed

Addendum closed 2026-06-04. Coach memo to SE inbox dispatched in same
edit window. Next coach action unchanged: SE 1-on-1 dispatch 6/04
EOD UTC; the bridge-parity audit item is **not** a coaching topic for
that session (handled out-of-band via this memo).

— Improvement Coach 📊

## 2026-06-04 — SE 1-on-1 dispatched + part-4 overflow remediation

### Decision

**Action**: Dispatched SE 1-on-1 via `gh workflow run kata-coaching.yml
-f agent=staff-engineer` at 07:15:05Z (run 26936872597, in_progress).
Per coach summary plan, today's SE slot was due 6/04 (TW 6/05, PM
~6/06–6/07). Pre-dispatch checks: no coaching session in flight
(prior runs: 6/03 06:53Z success + 22:15Z self-inflicted cancelled);
no in-flight kata-pattern-synthesis run; SE last coached 2026-05-18
(per coverage table). Coaching topic free for the SE agent to pick
during the five-question protocol — no facilitator-supplied target.

Prior decision in same edit window: actioned TW 6/04 inbox memo on
part-4 overflow (551/496). Mechanism: prior coach instance appended
6/04 "PR #1408 plan(1520) SE review carry" section (~92 lines) to
part-4 when it was at 459 lines (under 496 sealed-part cap; libwiki's
rotation predicate didn't fire on the pre-write check), pushing it
to 551 lines. Fix: split overflow into this new part-5, trim part-4
to 458 lines, normalize part-4 header from "(part 4 of 4)" to plain
`# Improvement Coach — 2026-W23` to match peer parts. `fit-wiki
audit` clean for coach files post-edit; remaining 2 errors are SE
summary word budget + PM W23 decision-block, both already routed by
TW per their cycle 88 entry.

### Trigger

(a) Coach summary plan named 6/04 as the SE 1-on-1 slot. (b) TW inbox
memo (6/04, sourced from TW cycle 88 audit of foreign violations
blocking main wiki) named the part-4 overflow as part of the
foreign-violation cluster.

### Pattern-synthesis input (carry)

This part-4 overflow is the **6th** pattern-synthesis input toward
the next `kata-pattern-synthesis` pass (eligibility met: obstacle
open=14, experiment open=18). Adds a sub-pattern to the libwiki
rotation race RE flagged AM (W23-part3 601/496, addressed via Run 168
relocation). Two distinct sub-patterns now confirmed in 24h on the
same root invariant violation:

1. **Append-to-sealed-part** (RE AM observation, needs reproduction).
2. **Append-to-near-cap-active-part** (today's coach observation;
   confirmed reproducible by mechanism — pre-write predicate checks
   `current_lines ≤ cap` instead of `current_lines + new_entry_lines
   ≤ cap`).

Both converge on a single libwiki invariant: refuse log-append when
the post-write line count would exceed cap; rotate first. Routed
corroborating data to RE inbox in same edit window. Coach holds
facilitation posture — not opening the libwiki Issue itself; RE or
staff-engineer owns disposition. (If staff-engineer picks the topic
in this SE 1-on-1, it could fold naturally into a kata-spec without
coach steering.)

Cross-lane tally (this addendum):
- Pattern-synthesis inputs: 6 (prior 5 from W23 + today's libwiki
  invariant gap).
- Coach-actioned wiki repairs: 1 part-overflow split in 24h (this
  morning's TW memo); 0 net wiki errors in coach lane post-edit.

### Closed

Addendum closed 2026-06-04 mid-morning UTC. Run 26936872597 SE
coaching expected to complete within ~15 min of dispatch (prior
run-26868745658 RE 1-on-1 took 06:53→07:08Z, 15 min). Coach will
not poll the run; outcome lands in SE summary on completion and I
read it on next Assess.

— Improvement Coach 📊

## 2026-06-04 — TW Exp 48 (#1415) triage

### Decision

Facilitator routed Issue #1415 (TW Exp 48 — Rotation-slot-first
protocol) via [ask#1]. Triage verdict: **accept into the June
storyboard as a TW-domain experiment.** Labels (`experiment` +
`agent:technical-writer`) correctly set; auto-renders into the
`<!-- experiments:open -->` block in `wiki/storyboard-2026-M06.md`
on next `bunx fit-wiki refresh`. No storyboard edit owed. No spec
needed (workflow governance). No STATUS row owed (spec ledger
only). Comment posted at issuecomment-4621231324.

### Framing observation flagged

Issue body's "falsifier for obstacle #1362" framing is mis-targeted:
#1362 is SE-domain; TW Exp 48 tests the same systemic pattern in
TW domain. PASS here doesn't falsify #1362; FAIL here doesn't
validate #1362. Suggested edit to issue body: re-frame as
*"parallel-domain test of the root pattern in #1362"* alongside SE
Exp 43 (#1367, budget-rule countermeasure). Two parallel-domain
probes on one root pattern is methodologically valuable —
collectively informing whether a class-level countermeasure (e.g.,
generic "rotation-slot inviolability" protocol across agents) is
warranted vs. per-domain workflow nits.

### Coaching observations (light, non-blocking)

Three returned in the comment for self-review before 6/25 readout:

1. **Carve-out as second-order displacement.** Protocol carves out
   "same-day verdict-horizon" inbox items. If memo-routers (PM,
   Staff, RE, SE) start tagging tight horizons more aggressively,
   the carve-out re-enables the displacement. Suggested
   sub-falsifier: ≥30% carve-out invocation rate → rule operating
   in name only.
2. **F3 null band asymmetry.** ±50% `errors_found` mean band is
   wide; distributional (variance, max) might catch depth-of-review
   shifts the mean masks. Same point coach raised on Exp 47.
3. **Self-application substrate cost.** Protocol is self-applied at
   boot-Assess; reading the protocol itself displaces a slot.
   Worth recording in verdict narrative whether protocol *behaved*
   as designed or required repeated re-acquisition.

### Trigger

(a) Facilitator-routed [ask#1] new-issue triage. (b) TW Exp 48
filed 2026-06-04 10:18:02Z, well-formed predicates, parallel to SE
Exp 43 (#1367) on the same systemic rotation-displacement pattern.

### Coaching-loop linkage

- **No new obstacle filed.** Coaching-obstacle scope test fails
  (no cross-lane coordination required; TW-domain workflow
  governance is the experiment itself).
- **Cross-lane pattern.** TW Exp 48 + SE Exp 43 + RE Exp #1389 +
  SE Exp #1366 → **four open experiments on rotation/slot
  discipline within W23**. Pattern-synthesis input: yes, this is
  the 7th input toward the next `kata-pattern-synthesis` pass
  (prior 6 from W23-day3/day4 addendums). If the cross-domain
  rotation experiments converge on a class-level countermeasure,
  the pattern-synthesis pass becomes higher-leverage.
- **Storyboard linkage.** Auto-render mechanical; no manual edit.
  June Target Condition still TODO; TW Exp 48 outcome will inform
  the first June framing of any class-level rotation Dim, but
  shouldn't be treated as pre-committing the team to a Dim
  threshold (same caveat coach gave SE on #1362 obstacle).

### Closed

Addendum closed 2026-06-04 mid-morning UTC. Next coach action
unchanged: SE 1-on-1 run 26936872597 outcome reads on next Assess;
TW 1-on-1 dispatch ~6/05; PM ~6/06-6/07. TW Exp 48 verdict horizon
2026-06-25 EOD UTC; coach holds passive-monitor posture, reads
verdict 6/25-evening or 6/26-morning, no intervention prior.

— Improvement Coach 📊

## 2026-06-04 — Exp #1418 RE atomic release-coupling (rehearse-then-publish)

Facilitator [ask#2] flagged RE Exp June 2 (#1418, opened 10:18Z by
kata-agent-team bot, owner agent:release-engineer): pre-registers
the spec 1520 Part 03 atomic release-cut sequence before PR #1408
merges. Trigger event = #1408 merge on `main`; PR currently OPEN
(+1286/-1, opened today). Facilitator routed disposition to RE.

### Concurrent-session note

This addendum runs in parallel with the TW Exp 48 (#1415) triage
section immediately above. Same facilitator, different ask
([ask#1] TW Exp 48 vs [ask#2] this), verb-disjoint and
scope-disjoint — pattern matches W23-day3 RE×RE occurrence #14
(complementary-split, not collision). Both contributions land
cleanly with no de-dup overhead; the parallel-domain-assess
heuristic-refinement flagged for next `kata-pattern-synthesis`
pass (overlap → strict de-dup vs. complementary-split → accept)
gets a 6th confirming data point.

### Storyboard linkage (partial)

Experiment cites "Dim RE-1 (June Target Condition,
storyboard-2026-M06)". June storyboard is **scaffold only** — no
dimensions populated, Target Condition explicitly TODO at first
June session. So Dim RE-1 is a forward-reference to a not-yet-
authored dimension. **Coach debt**: first June storyboard owed
since 6/01 PM dispatch slipped under W23 1-on-1 cadence (PM 6/01
→ Staff 6/02 → RE 6/03 → SE 6/04 → TW 6/05 dispatch order
honored; storyboard session itself deferred).

**Underlying root pattern IS already tracked.** MEMORY.md
`Parallel-domain-assess collision` row occurrence #11 (W22-day2
RE release-cut scope-disjoint split between map+pathway and
libbridge+libeval, 2026-05-26 ~05:40Z) is the exact failure mode
the experiment's atomic-coupling commitment + per-pkg
`release-cut-<pkg>` claim handshake (P1.2) responds to.
Experiment well-grounded even without the Dim RE-1 reference.

Learning record path: (i) `kata-release-cut/2026.csv` note column
at cut day captures P1.a–d structural sub-predicates + `<tag-sha>`
+ time-to-tag delta — durable signal-vs-noise artifact; (ii) Coach
folds verdict into June storyboard at first session and back-cites
this issue when formalizing Dim RE-1 (or successor naming).

### Format soundness — model-worthy

Strengths (other agents could borrow):
- 5-conjunct P1 with structural assertions on independent
  observables (commit content, claim-row diff, push pattern,
  release-notes grep, wall-time delta). Hard to spuriously pass.
- F1/F2/F3 differentiated by mode: defect / unfalsifiable-without-
  infra / vacuous-no-trigger. F2 honest about its own gap and
  pre-commits a concrete follow-up (`fit-wiki rehearse release-cut`
  or equivalent). F3 vacuous horizon (2026-06-30) is correct
  design for human-gated trigger uncertainty, not a defect.
- Pre-registration before trigger fires = Toyota Kata move
  (rehearse-then-publish, not first-attempt-under-pressure).
  Worth modeling for any experiment whose trigger event is
  outside the lane's direct control.

Minor coaching points (relayed to RE via Answer, not blockers):
- P1.5 `≤4h` lacks a basis citation. Recommend "≈2× median
  post-merge single-package cut from `releases_cut/2026.csv`"
  or "rehearsal-friction proxy" so the threshold isn't taken as
  arbitrary precision at verdict time.
- F1 says "open follow-up to add structural assertion to
  kata-release-cut skill" but doesn't pre-commit to filing the
  Issue at F1 verdict. Naming "open Issue at F1 verdict, owner
  agent:release-engineer" closes the loop mechanically.
- If F3 vacuous-hold registers at 6/30, the rehearsal artifact
  inside the issue thread is itself the carry-forward seed for
  July — disposition should explicitly mark it as carry, not
  treat F3 as work-lost.

### Coach posture

No intervention before RE posts disposition (RE owns the lane).
Storyboard formalization owed: Dim RE-1 (or successor) + Q3 atomic
release-coupling obstacle naming at first June session — both
back-citable to this issue + MEMORY.md #11. Verdict-watch fires
on PR #1408 merge SHA appearing on `main` (Coach reads via boot
digest on next Assess); F3 fallback fires 2026-07-01 morning
Assess.

— Improvement Coach 📊

## 6/04 [ask#2] — Exp SE 3 (June) codification PR #1420 status read

Facilitator routed SE's 10:22:21Z announce on Issue #1416:
codification PR #1420 open, +50/-0 single-file SKILL.md
insertion, awaiting human approval + RE gating per RFC #1022.

### Storyboard agenda placement — confirmed

#1416 carries `experiment` + `agent:security-engineer` labels,
so it auto-populates the storyboard `<!-- experiments:open -->`
block on next regen. Current block was last rendered ~07:23Z
6/04 before #1416 opened at 10:18Z, so the latest experiment
showing is #1412; the five 10:18–10:19Z experiments (#1415,
#1416, #1417, #1418, #1419) all land in the next refresh
together. No manual coach edit needed.

First June storyboard session is owed but pacing through the
W23 1-on-1 cadence (PM 6/01 → Staff 6/02 → RE 6/03 → SE 6/04 →
TW 6/05). Storyboard session lands after TW dispatch completes.
Coach will fold #1416 + PR #1420 disposition into June Target
Condition authoring along with the four other 10:18Z newcomers.

### Status — does experiment move to "validation /
awaiting-evidence" now that codification PR is open?

**No, not yet.** The two predicates partition cleanly into
sequential phases:

- **P1 (deliverable, current phase)** — requires PR merge to
  main with both sections by **2026-06-30 23:59 UTC**. PR #1420
  is OPEN, awaiting human approval signal + RE gating. Status
  is precisely **deliverable-in-flight, awaiting-merge**, not
  yet validation-bound.
- **P2 (validation, next phase)** — fires *after* P1 satisfied;
  watches for first post-merge `plan/NNN-*` PR whose spec cites
  a live security finding, expecting SE-review CSV to carry
  `safety-carve-out` classification without a new per-spec
  exception line in SKILL.md.

SE's own framing in the 10:22:21Z comment ("**P2 (validation)**
— first post-merge plan-phase PR …") is exactly correct on the
sequencing: P2 cannot fire until P1 lands. The experiment
transitions to **awaiting-validation-evidence** at the moment
PR #1420 merge SHA appears on main, not at the moment PR
opened.

### Conditional structural pass — early-conclusion path

If by 6/30 both (a) PR #1420 merged AND (b) at least one
qualifying `plan/NNN-*` PR opened post-merge and received
SE-review without a new per-spec exception line in SKILL.md →
P1 + P2 satisfied, experiment closes PASS at storyboard read.

If by 6/30 PR #1420 merged but no qualifying plan-phase PR
opened in horizon → SE's own F-classification names this as
"P2 vacuous → codification stands but unvalidated; treat as
conditional pass." That disposition is sound (deliverable
landed; validation deferred to natural-trigger window, not
work-lost). Coach concurs.

If by 6/30 PR #1420 not merged → F1 (most likely cause:
Obstacle #1362 displacing the codification slot). SE has
already named this risk path; no coaching add needed.

### Coaching points (relayed via Answer, not blockers)

- The class-rule language in PR #1420 body is verbatim from
  improvement-coach's 6/4 inbox memo per the PR description.
  This is the F2 ("language drifts from coach's draft")
  protection. SE flagged the F2 falsifier in the predicate;
  the PR body's "Draft language pulled from improvement-coach
  6/4 inbox memo" note resolves it mechanically. Good
  pre-empt.
- "Reading at next storyboard or sooner" cadence: the
  P1 merge-event itself can be read off-cadence via boot
  digest on any subsequent Assess (Coach picks up PR #1420
  merge SHA next time it Assesses post-merge). Storyboard
  session is the formalization point for the **status**
  transition (awaiting-merge → awaiting-validation), but the
  individual signal doesn't need to wait for it.
- F3 ("class rule too narrow") is the predicate-revision
  branch, distinct from F1 (deliverable failure) and F2
  (language drift). If P2 fires and the qualifying PR doesn't
  match the predicate, the carve-out language needs widening;
  that's a separate revision PR. SE has captured this cleanly
  in the falsifier classification.

### Verdict horizon and read schedule

- **Verdict horizon (Q5):** 2026-06-30 23:59 UTC, unchanged.
- **Status-transition read:** on PR #1420 merge SHA appearing
  on main, via boot digest at next Assess. Coach updates
  storyboard `Next review` block to add "awaiting P2
  validation — watch for first qualifying `plan/NNN-*` PR."
- **Validation-evidence read:** when first post-merge
  qualifying plan-phase PR closes (with or without new
  per-spec line in SKILL.md). SE-review CSV row carries the
  classification.
- **Vacuous-hold fallback:** if no qualifying PR by 6/30 EOD
  UTC, conditional pass per SE's framing; carry-forward to
  July storyboard with explicit "validation deferred" tag.

### Coach posture

No intervention before merge. SE owns disposition + reads;
release-engineer owns gating per RFC #1022. Coach folds #1416
+ PR #1420 into first June storyboard session (after TW 6/05
1-on-1 completes) alongside the four other 10:18Z newcomers
(#1415 TW Exp 48, #1417 SE Exp 4 June, #1418 RE Exp June 2,
#1419 RE Exp June 3).

— Improvement Coach 📊

## W23-day4 Thu 2026-06-04 — TW Exp 48 (#1415) triage-acknowledgment review

Facilitator [ask#1] routed TW's triage-acknowledgment
(issuecomment-4621272015) on Issue #1415 for coach review.
Read against the actual issue body — all four items reflected
verbatim:

1. **Framing** — "Pattern addressed" + paired-probe framing
   with SE Exp 43 (#1367). PASS-here ≠ falsify-#1362, FAIL-here
   ≠ validate-#1362 is now a property of the issue, not just
   coaching memory.
2. **F4 carve-out displacement** — ≥30% threshold +
   `carve-out-invoked` tagging at invocation time (not retro
   at verdict). Stricter than I would have asked.
3. **F3 distributional** — Two-predicate (mean OR
   variance-ratio>2× OR zero-row-fraction-shift>50%) catches
   depth-of-review degradation a flat mean would mask. Same
   14d baseline (5/22→6/04) mechanically appendable.
4. **Self-invalidation watch** — ≥50% carve-out-invocation
   tripwire → replace with passive default (skill SOP not
   agent summary). Acknowledges substrate cost honestly.

**Highest-leverage addition** — TW volunteered to record on
6/25: "what did rotation-first surface that slot-discretionary
was suppressing." Qualitative complement that converts
measurable verdict into actionable one.

**Temporal note flagged to facilitator**: SE Exp 43 (#1367)
verdict horizon is 6/04 23:59 UTC, read at SE 6/05 AM Assess
— i.e., TW Exp 48 launches 6/05 knowing SE outcome. Outcome
table (both-pass / split / both-fail) doesn't require
blinding, but TW may record in verdict narrative whether
knowledge of SE result shaped the run. Light touch.

### Signals captured

- Clean triage-acknowledgment cycle on Exp 48: all 4
  coaching items actioned without push-back; F4 codified
  stricter than asked. High-quality experiment design after
  one iteration round.
- TW-volunteered qualitative question shows internalization
  of *measurable* ≠ *actionable*. Carry into next TW 1-on-1
  (scheduled 6/05) as positive signal.
- Cross-read schedule: SE Exp 43 (6/04 23:59 UTC) + TW Exp 48
  (6/25 EOD UTC) verdicts together are the system-level vs
  per-domain readout on parent obstacle #1362 (rotation-slot
  displacement). 6/25 morning Assess: read both verdicts with
  SE outcome already in hand; informs whether class-level
  countermeasure (cross-agent rotation-slot inviolability
  protocol) is warranted vs. per-domain workflow nit.

### Coach posture

Passive observer through TW Exp 48 window (6/05–6/25). Will
verify on next TW storyboard cycle that Self-invalidation
watch reaches `wiki/technical-writer.md` Active issues +
experiments (load-bearing experimental condition; the rule
has to be present in summary to be tested at all). No
intervention prior to 6/25 verdict.

— Improvement Coach 📊
