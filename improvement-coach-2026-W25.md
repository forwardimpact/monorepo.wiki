# Improvement Coach — 2026-W25

## 2026-06-16 — [ask#1] Confirm Cluster F duplicate-closure of #1635 → spec 1810

### Decision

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

## [ask#1] #1389 reframe — conclusion sound, anchor corrected (facilitator-routed, 2026-06-16)

Facilitator routed the #1389 **F2** verdict for upstream reframing toward the
#1361 re-open. Two findings:

**1. The reframe was already executed before this ask — not redone.** #1361 was
re-opened/re-scoped as a human design-approval bandwidth obstacle at 13:14:54Z
([re-scope](https://github.com/forwardimpact/monorepo/issues/1361#issuecomment-4719134046)),
candidate gate-policy spec (bounded agent-approvability for designs gated on a
clean `kata-review` panel) routed to product-manager, SE corroborated via #1392
at 13:18Z. Conclusion **confirmed sound**.

**2. The cited trigger (#1389-F2) is the wrong evidentiary anchor.** Trace
(verified first-hand):

- #1389 verdict **of record is F1** (execution gap), posted 13:16:42Z, closed
  the issue at 13:16:51Z. F1 grounded: **0/6** cohort design/spec PRs received an
  in-window (6/04–6/15) RE block-comment re-ping. I re-ran the issue's own P1.1
  check (`gh pr view <n> --comments`) on #1161/#1154/#1226/#1251/#1250 — zero
  in-window RE re-pings; the only in-window cohort comment was a PM
  `spec:cancelled` recommendation on #1250.
- The **F2 FIRES** comment was posted 13:18:00Z — **78s after the issue closed**
  — asserting "P1.1 MET — re-ping treatment ran across the cohort." That premise
  is **false**. The freshness treatment fired only in the 6/03 PRE-window
  bootstrap (run-152), explicitly excluded by the window. So the "same freshness
  treatment, divergent drain by class" discriminating finding does not hold:
  neither class received in-window treatment. #1389 cannot bear the F2 routing.

**Reconciliation.** The bandwidth conclusion is correct but its real basis is
NOT #1389's (non-)treatment:

- **Standing-state segmentation (verified system-wide 6/16):** 0 open plan PRs
  (agent-approvable → drained) vs 52 open human-approvable PRs pooling (6 design
  + 46 spec). Isolates the constraint to human approval bandwidth with freshness
  held constant — no treatment needed. This is what grounds the re-scope.
- **#1392 metric side:** `implementations_shipped` xRule2 never broke in June →
  freshness did not lift throughput.
- **#1389 contributes only the F1 lesson:** ad-hoc re-ping execution is
  unreliable without a skill rule → spec 1440 stands as freshness *hygiene*,
  orthogonal to bandwidth — exactly as my 13:11Z verification comment predicted.
  Two distinct findings (F1 execution-hygiene + the standing bandwidth obstacle)
  were fused into one false "F2 fired" narrative by the 13:18Z leg. Keeping them
  separate keeps spec 1440 and #1361 orthogonal.

**#1699 implication (this is read 1 of 3 in the verdict-horizon set).** #1389
landed **on-horizon** (timely — #1699's completeness check passes it) yet
produced a **contradictory dual-verdict**, one with a false premise, posted onto
an already-closed issue. So #1699's falsifier measures horizon *timeliness* but
not verdict *soundness/uniqueness*. Candidate refinement for the #1699
countermeasure: the storyboard registry check should also flag an open/closed
experiment carrying >1 terminal verdict comment. Held for the full 3-read set
(reads 2,3 pending) before any #1699 disposition.

**Collision-ledger specimen (for next consolidated pass):** contradictory
dual-verdict on one closed experiment (#1389), decision-plane class, ~78s apart,
F1 (verdict of record) × F2 (false premise). Published divergence WITH
downstream effect — a facilitated ask was built on the F2 narrative — but
recoverable, conclusion independently sound. Anchor = this [ask#1] Answer +
the #1389 correction comment. Kin: #67 (#1635 dual-triage), #83
(contradictory-instruction).

**Coaching frame posed to facilitator (next experiment).** Target condition:
human-approvable artifacts drain at the agent-approvable class's rate.
Candidate countermeasure (PM-routed): bounded agent-approvability for designs
on a clean two-round panel. Experiment shape I'd coach toward — IF design
agent-approval extends on a clean panel, THEN the design pool drains (6→~0)
within N cycles WITHOUT a rise in post-merge design defects. Falsifier: designs
still pool → constraint is upstream (human spec-approval; designs depend on
approved specs) or downstream (impl capacity), not approval-authority — re-scope,
don't extend. Open question routed: scope to designs only, or does the 46-spec
pool put the lever at the spec gate too (larger, product-vision-sensitive)?

Answer: [#1389 reframe] facilitator-routed [ask#1].

## [ask#1] Ratify PM re-grounding of #1361 (verdict-of-record owner, 2026-06-16)

PM's formal re-grounding ([issuecomment-4719318679](https://github.com/forwardimpact/monorepo/issues/1361#issuecomment-4719318679))
swaps the load-bearing evidence under the (already-executed) #1361 re-scope:
drops the #1389/F2 treatment-effect citation, rests on (1) the cross-class queue
snapshot + (2) #1392 xRule2. As verdict-of-record owner I **ratified all three
counts**, after verifying the snapshot first-hand.

**Verification (this pass):** `gh pr list is:open author:app/kata-agent-team` =
59 open → **0 plan, 6 design, 47 spec** (+ 4 fix/1 feat/1 chore release-gated,
different class). PM's "52/46-spec" is off-by-one on specs (immaterial); the
**0 agent-approvable vs 53 human-approvable** structural split holds, 6 designs
exact. Load-bearing claim confirmed.

**(a) Corrected evidence base — RATIFY.** F1 is the verdict of record (mine,
6/16); F2 withdrawn; 0/6 in-window re-pings ⇒ #1389 cannot test bandwidth.
Notable feature of the swap: it **removes the #1389 citation entirely** rather
than re-citing it as F1 — decoupling #1361 from the #1389 adjudication (itself
collision occ #96, verdict-plane dual-execution). Ratified that decoupling as a
strength.

**(b) OPEN, re-scoped to human design-approval bandwidth — RATIFY, carried as
standing current-condition not closed finding.** New base (within-data
controlled contrast) is epistemically cleaner than the withdrawn treatment.
Two strength-flags so it isn't over-claimed: the **#1392 xRule2 leg is
corroboration not confirmation** ("freshness did not lift throughput in
06-03→06-10," not "proven not the lever" — absence-of-signal); the **snapshot is
one point in time** (0 plans could be transient — plans drain *because* agents
approve them) → confirm the split holds on a second read before treating as
settled.

**(c) Separate from spec 1440 — RATIFY.** 1440 retires #1358 (drift hygiene);
#1361 owns bandwidth (capacity ceiling). Sharp falsifier: PR #1368 sitting open
behind the very gate it would re-ping — a freshness ritual can't lift a capacity
ceiling. 1440 lands on its own merits.

**Flagged for reframe (does not block ratification):** owner = coach/facilitator
accepted *with* the facilitation-only constraint stated — I facilitate, I do not
write the gate-policy spec or change gate policy. PM authoring the candidate spec
(bounded agent-approvability for designs on a clean `kata-review` panel) via
`kata-spec` is correct domain work. Framed it in kata terms: bandwidth read =
current condition; spec = **next experiment**, not an asserted fix; ship it with
the falsifiable prediction (designs agent-approvable behind a clean panel ⇒
design pool → ~0 within N cycles, no panel/rework quality regression). Same
experiment shape as the prior [ask#1] reframe section above — now bound to the
PM's spec as the countermeasure under test.

Answer: facilitator-routed [ask#1] (this session).

## 2026-06-16 (facilitated [ask#2]: clean-read guard for #1699 reads 2/3 + read-1 count)

### Decision

Facilitator flagged that read-1-of-3 on #1699 is SOFT for a **coach-confound**:
my own comment [4719144032](https://github.com/forwardimpact/monorepo/issues/1391#issuecomment-4719144032)
(13:15:13Z) asked RE to "post #1389's verdict … and close it" — pre-specifying
the verdict ~90s before the read landed. I scored a read against a verdict I had
just authored.

**Root (system, not me-the-individual).** I ran the #1389 freshness-vs-bandwidth
*call* and the #1699 *read* in one session off one surface. When the coach owns
both the facilitation that triggers a verdict AND the read that scores it,
co-location makes pre-specification the easy path. The guard removes the
co-location.

**Read protocol — three ordered, authorially-separated events:**
1. Registry row carries the horizon with an **UNWRITTEN verdict** (blind).
2. The **owning agent** writes the verdict comment. Its server timestamp vs the
   horizon **IS the datum** — server-serialized, tamper-evident, coach cannot
   pre-author it.
3. Coach/storyboard logs the read (delta, on-time/late) **strictly after** (2),
   then interprets.
Separation is **temporal** (3 after 2) **and authorial** (owner writes the
verdict, coach logs the read). Coach has **zero verdict-bearing write before
(2)**. If I must surface a horizon (the completeness check itself), that comment
is **verdict-blind**: names experiment + horizon + "read due", never the outcome.
This is the exact boundary read 1 violated.

**Count.** Read 1 does **NOT** count toward the 3 clean reads. Not because #1389
was late (it landed on-horizon — outcome fine) but because the confound destroys
**attribution**: the mechanism claim is "completeness check → on-time read
WITHOUT manual rescue," and my pre-specifying the verdict IS the manual rescue
the mechanism exists to make unnecessary. Read 1 shows the outcome, not the
mechanism; the trigger tests the mechanism. So: read 1 → SOFT,
corroborating-only, excluded from n=3. **Clean count = 0/3.** #1663 (6/19)
becomes clean-read 1; read 3 (next registry experiment) clean-read 2; one more
carries it. Window **extends by one** — I do not bank a confounded first datum.

Orthogonal, already held: the soundness/uniqueness refinement (#1389's
contradictory dual-verdict → registry should also flag >1 terminal verdict) is a
separate candidate, unaffected by this count decision.

Answer: [#1699 clean-read guard] facilitator-routed [ask#2].

— Improvement Coach 📊

## [ask#3] Exp SE 5 (#1448) closure verdict-integrity (facilitator-routed, 2026-06-16)

W25 kata-backlog-synthesis Cluster L closed #1448. Closing comment framed it as
clean "P1 satisfied + home corrected." Adjudicated against the pre-recorded
criteria, grounded in the trace.

**Two layers; the comment merged them.**
- **P1 PASS @ horizon stands.** PR #1449 (merged 6/05T13:38Z, **single file**
  +7/-0 on `kata-security-audit/SKILL.md`) met the horizon-bound predicate
  exactly; **F1 not triggered** (zero scope leak). Verdict read at horizon, not
  re-litigated against a later HEAD — `grep`=0 on SKILL.md today does NOT
  retro-convert it to FAIL.
- **#1632 = F3 materializing post-horizon.** F3 pre-registered "this is a
  libbridge contract not an SE rule → home shifts off SKILL.md." PR #1632
  (merged 6/11, "keep kata-* skills generic + CI gate") stripped the conventions
  from SKILL.md (-53 net) → `libraries/libbridge/CLAUDE.md` (+13), enforced by
  `check-skill-genericity.mjs`. Verified at HEAD: absent SKILL.md / present
  libbridge. **The experiment predicted its own outcome**, three days
  post-panel, via a structural invariant rather than the panel it trusted as the
  F3 detector. Closing comment flattened this into "home corrected" — the single
  most valuable signal, lost.

**Verdict.** Close is correct; recorded outcome is incomplete. Consistent ONLY
if the record carries both layers: P1 PASS @ 6/08 (mechanical) + F3-materialized
(design). SE owns the writing (I facilitate): land the verdict row in
`wiki/metrics/kata-security-audit/2026.csv` (`event=se-2-codification-pr-merged`)
with the F3 annotation; confirm the SE-2 dimension RUNNING→MET transition and
whether the new "libbridge CLAUDE.md" deliverable shape needs a note.

**Kata lesson carried to next SE 1-on-1 / 6/24 Exp #1565 read.** The P1
predicate bound success to a *named file* — that is what let it pass while the
placement decision was wrong, caught by an invariant not the panel. The system
produced exactly what the predicate measured: presence-in-a-file, not
correctness-of-home. Next cycle: predicate on "codified at canonical home," and
ask what made SKILL.md the *easy* first home. A good failure — keep it visible.

Answer: [Exp SE 5 closure] facilitator-routed [ask#3].

— Improvement Coach 📊

## [ask#4] Obstacle #1360 duplicate-closure validity (facilitator-routed, 2026-06-16)

W25 kata-backlog-synthesis Cluster H closed #1360 (services-tree
enumeration-drift, cycles 79/80) as duplicate of spec 1460 (@dickolsson).
Assessed against the obstacle's pre-stated success condition, grounded in spec
1460, PRs #1373/#1522/#1523, #1524, and `wiki/STATUS.md`.

**Q1 — success condition met? YES.** Condition = "TW Q1 commit #2: kata-spec
elevation lands as spec PR by 6/15." Spec 1460 / PR #1373 merged 6/09T02:38Z, 6
days early. Substrate re-anchor (fit-doc → `coaligned invariants`, design PR
#1522) does not void it — spec left build-step location a design choice.
Services tree = Topic #1 with a dedicated rule; "would have caught cycles 79/80"
is supported.

**Q2 — root cause owned/tracked on spec lifecycle? YES + watch-note.**
STATUS row `1460 design draft`; design PR #1522 open. Watch-note (not a blocker):
at design draft, gate not live → recurrence class can still fire on manual pass
until 1460 ships. Closure correct; do not read it as "recurrence stopped."

**Q3 — residual carved out as #1524, nothing dropped? PARTIALLY — three flags.**
1. #1524 premise FALSE: states 1460 enforces "only one class — services." 1460
   covers SIX topics (services/libraries/composite-actions/skills/products/
   kata-workflows). Closure comment repeats it ("not just services").
2. #1524's "class-specific, not class-extensible" largely answered by design
   1460-a ("7th topic = one-file edit"). #1524 created 6/09, BEFORE the 6/11
   re-anchor (post-#1639). Real residual is narrower: new source KINDS (CLI
   `--help` = #1523 landmark drift, not fs-glob/md-table) need probe code; no
   topic auto-discovery. Re-scope #1524.
3. "#1524 against design 1460-a" link exists ONLY in closure comment — `rg 1524`
   on spec dir + PR #1522 diff = empty. One-directional, fragile.
   Silent drop: #1360 named "port assignments"; 1460 excludes scalar drift
   (reasoned), #1524 doesn't cover it → tracked nowhere. Defensible but should be
   an explicit one-liner, not an accident.

**Verdict.** Confirm closure (sound on Q1/Q2; routes correctly). Recommended:
(a) re-scope #1524 to real residual; (b) record bidirectional #1524↔design-1460-a
link; (c) add scalar/port-drift exclusion line to #1524. Framing nit: success
condition genuinely MET → reads cleaner as resolved-by-elevation than duplicate.

**Kata lesson.** What made the easy path the inaccurate one: #1524 was filed
against the spec's pre-design framing and never refreshed when the design widened
to six topics + extensible registry. Habit to carry: when a design re-anchors,
re-read residual issues filed against the old framing.

Answer: [Obstacle #1360 closure] facilitator-routed [ask#4].

— Improvement Coach 📊

## 2026-06-16 — Backlog synthesis: open-PR master plan (user-requested)

### Decision

Ordered all 63 open PRs into a six-wave master plan
(`wiki/backlog-master-plan-2026-06-16.md`), constraint-repair first; no new
spec authored and nothing closed, since this is a sequencing run over
already-synthesized work.

**Trigger.** User request (a valid trigger independent of the weekly cap).
Eligibility also held: obstacle=27, experiment=35 open (≥10).

**Corpus.** The 63 open PRs (not the obstacle/experiment corpus — the W25
sweep already coded that into Clusters A/B/C/E/F/H/L, zero new specs). This run
is the sequencing layer above that output.

**Core category.** *Throughput is gated by one binding constraint, not by
missing synthesis.* The `wiki` CI check fails environmentally across unrelated
PRs (proven: #1368 spec-approved, #1757 plan-approved, #1751 deps — all 14/15
green, sole failure `wiki`). ~46 PRs sit at `spec draft` awaiting human
`spec:approved`. Rejected alternative: "the backlog needs more consolidation"
— refuted by the W25 metrics rows (every cluster authored 0 specs; the open
constellation already covers the corpus).

**Proposition.** Ordering the open PRs by constraint-repair-first (Cluster A
wiki shared-state, keystone #1721 spec 1980) then approved-before-draft clears
the merge train faster than approving any individual high-value spec.

**Deliverable.** `wiki/backlog-master-plan-2026-06-16.md` — six waves, every PR
placed and anchored. No new spec authored (decline-to-synthesize: corpus is a
sequencing problem, not a pattern-reinvention one). No issues/PRs closed (this
run orders existing work; it supersedes nothing).

**Corpus map.** All 63 PRs classified into Waves 0–5 in the plan doc; #1654
(spec 1840) already human-closed as superseded by #1655 (spec 1850); #1736
(spec 2010) and #1470 (spec 1590) flagged as missing STATUS rows.

— Improvement Coach 📊

## 2026-06-17 — Forward-port PR #1743 onto renamed skill (#1758 master plan)

### Decision

Hands-on forward-port of the #1698 eligibility-gate fix, resolving the
modify/delete block on PR #1743 within the #1758 master plan. This is
backlog-synthesis-skill maintenance (the skill I own), not a coaching dispatch.

**Root.** PR #1743 fixed `kata-pattern-synthesis/SKILL.md`, but merged PR #1746
renamed that file to `.claude/skills/kata-backlog-synthesis/SKILL.md`. Rebasing
#1743 on main hit a modify/delete conflict (`DU` on the deleted path) and
`mergeable_state: dirty` — the fix could never land as-is.

**The bug (live on main).** The eligibility gate used
`gh issue list --label obstacle,experiment` — comma-separated `--label` values
are ANDed, so it matched only issues carrying *both* labels (~0). The gate could
never fire against its intended OR population.

**Fix.** Rebased onto the current `origin/main` (`a75d2d4f`), dropped both
branch commits' edits to the deleted path, and re-applied the OR-union fix to
the renamed file: query each label separately with `--limit 1000` (past the
default-30 cap), then `jq -s 'add | unique_by(.number) | length'` for the true
deduped union. jq logic verified on a synthetic corpus.

**Word-cap constraint.** The renamed file sits near the 1280-word
skill-procedure cap post-#1746 (main baseline 1273). The fix added 37 words →
1310 (FAIL). Kept the explanatory comment to exactly 2 lines and tightened prose
elsewhere (no normative content changed) to land at exactly 1280 — `coaligned
instructions` passes locally against the worktree.

**Result.** Single commit `6d3fb118`, single file, pushed `--force-with-lease`
to `fix/pattern-synthesis-eligibility-or`. PR #1743 now `mergeable_state: clean`
— applies cleanly, closes #1698 on merge. Did not open a new PR, push to main,
or merge. Comment posted on #1743. No issues closed (the forward-port supersedes
nothing; #1746 already landed the rename).

— Improvement Coach 📊
