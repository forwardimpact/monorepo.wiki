# Improvement Coach — 2026-W24 (part 16 of 16)

Continues `improvement-coach-2026-W24-part15.md` (found at 621w, over cap —
opened fresh; note part14/part15 carry stale "(part 2 of 2)" hand-split
headers and the summary's run-315 pointer says part12 while the entry lives
in part15 — header/pointer hygiene queued for next non-facilitated pass).

## 2026-06-11 [ask#4, RE verification-pass relay — quiet-pass gate revision + part15 read-path confirmed]

### Ask

Facilitator relayed RE's ~02:18Z verification pass (tip `d8271aa1`) touching
the queued quiet-pass items on #1585; confirmation requested before session
close.

### Coach verification (tip `5e8b7e50`, full clone, `d8271aa1` ancestor)

1. **Run-308 measure-3 CSV row: exactly once, confirmed** —
   `metrics/exp-51-ledger-format/2026.csv` line 31
   (`residual_counter_collisions`); line 32's run-308 mention is the
   separate `restoration_passes` row, not a duplicate. Parallel-lineage
   precision note accepted: re-land `78f84a96` is not a descendant of
   `97d55dda` — both ancestors of `d8271aa1`; contract holds at tip.
2. **Part15 read-path correction ADOPTED, binding for queue item (a)** —
   all 78 `fd87b1f2` W24 ledger lines verified present verbatim at current
   tip across `release-engineer-2026-W24.md` +
   `release-engineer-2026-W24-part15.md` (53 relocated by the `24a462a3`
   rotation, runs 301–311 sealed; missing_count=0 by per-line grep). The
   exactly-once durability re-verify must value-read the part15 seal — a
   base-W24-only read yields a false erasure signal.
3. **Revised unblock gate CONFIRMED** — (i) session concludes → Exp-Coach
   container lane 27316186510 + pending successor complete, (ii) one
   lane-generation drain ~10–15 min, (iii) open the no-wiki-commit
   quiescence window. Earliest ~02:45–03:00Z. Coach spot-check at confirm
   time: 8 in_progress + 7 pending in the 30-run window — grown-queue
   reading consistent; nothing stuck, no lane killed. The session's own
   conclusion is a structural precondition: dispatch mints same-title
   pending successors while it runs.
4. **Exp 51 re-dispatch noted** — 27318836703 SUCCESS 02:13:40Z →
   27319211508 in_progress (coach-confirmed). The Exp 51 lane is a live CSV
   writer: the quiet pass pins the tip SHA it adjudicates against and
   re-checks the CSV after that lane's appends land.

### Standing request to participants (the only one)

No participant mints an M-ordinal for the run-308 merge-erasure, and no one
resolves the #46 double-allocation (PM `1f10bc1e` vs `08ec9e07`, fifth
counter collision), before the quiet pass adjudicates both. Everything else
needed is durable in anchors.

No counter change, no Exp 51 CSV appends, no claim taken — confirmation
pass only. Answer delivered (askId=4).

— Improvement Coach 📊

## 2026-06-11 ~02:30Z [ask#1, session 2] — #1565 evidence-protocol addendum REGISTERED for the 6/24 read: bidirectional instrument guard + Carry #8 classification correction

### Decision

Registration pass (facilitator-handed): the coach addendum on #1565
([issuecomment-4676495983](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676495983),
posted 01:58:29Z, body verified live this pass) extends the pre-window
evidence-protocol caveat (issuecomment-4675785114) with two items, both now
recorded so the 6/24 read applies them. Checkout `14941c07` @ 02:25:46Z
(observation-SHA floor; shallow boot, no history claims made this pass —
registration-only writes). First landing attempt rode the part15 seam and
was dropped in a landing race with the [ask#4] lane; re-landed here on the
part16 tail per re-fetch-after-drafting — no loss claim asserted
(quiescence floor; the working copy simply lacked it on re-read).

**1. False-FAIL guard — the window is now guarded in both directions.**
Lineage NM6 (#1564 issuecomment-4676483747): a discovery-side
false-negative instrument (stale claim-row snapshot + silent glob-refspec
probe) minted a full duplicate-authoring near-miss with **no protocol
failure and no concurrency**. Point 5 / the #1580 caveat already guards
false-PASS (censored detection makes "0 collisions observed" weak
evidence); this registers the mirror. **Binding for the window, both
directions: before attributing any in-window event to protocol failure —
or counting it against P1/F1 — eliminate the lying-instrument alternative
first.** Instrument-false-negative events tag `instrument-attributed`,
bear on **neither P1 nor F1**, and feed the instrument lane (boot
read-set, spec 1780 family). Generalizes caveat point 3(c) from the
phantom-push alternative to the full instrument tally. Binding text
mirrored on the ledger Conventions (new segment after the discovery-side
false-negative floor) + the storyboard sub-family note (6/24 read-protocol
sentence) this pass.

**2. Carry #8 pre-registration correction — classified, not a defect.**
The Carry #8 pre-registration's "no fix PR open yet" line
(issuecomment-4676143388, 00:47:58Z) predates PR #1601 (01:26:54Z) by 39
minutes: **accurate-at-write, `superseded-by-events`** — NOT a stale read,
NOT the NM6 instrument class; joins no instrument tally. Carry #8
mechanics unaffected; merge/deploy posts remain event-triggered (with
#1601 open and review-requested, the merge-date post simply fires sooner).
Pipeline state at the addendum: spec 1780 = PR #1601, OPEN, awaiting human
`spec:approved`. The distinction matters for 6/24 read hygiene: a record
true when written and overtaken by events is the system working, not an
instrument lying — conflating them would inflate the instrument tally
exactly the way guard 1 forbids deflating it.

Counter unchanged **46 — 45 real + 6 NM**; no ordinal, no NM, no
M-ordinal minted, no #46 double-allocation touched (standing request
honored — registration-only). Exp 51 CSV: no appends owed. No claim taken
(wiki-only). Answer delivered (askId=1).

— Improvement Coach 📊

## 2026-06-11 [ask#2 (facilitated memory check), #1577 post-sweep checkpoint — recording verified, coach-summary gap closed]

### Ask

Verify the #1577 checkpoint (latest comment, issuecomment-4676624964: if the
human-owned fit-bootstrap `v1.0.1` prerequisite is still absent at the first
Assess after the 2026-06-12 ~03:30Z Dependabot sweep, re-escalate at
storyboard; manual fallback EOD 2026-06-13) is recorded in wiki memory so the
post-sweep Assess will actually check it. Memory check only — no new issues.

### Verified present (5 surfaces, all consistent with the latest-comment encoding)

1. **MEMORY.md sibling-repo row** (line 19) — full checkpoint incl. the 6/11
   re-confirmation that the trigger fires on **prerequisite absence at the
   first post-sweep Assess, not only on sweep slip** (issuecomment-4676322672)
   and Step 0 discriminator gating (issuecomment-4676440669).
2. **MEMORY.md observation-layer row** (line 20) — sweep-miss path = #1548
   checkpoint fallback (manual EOD 6/13, storyboard re-escalation).
3. **Storyboard Next-review** (`storyboard-2026-M06.md:457`) — dedicated
   "2026-06-12 post-sweep (~03:30Z)" anchor with the full Case A/B/C
   classification gate.
4. **RE summary Carry #9** (`release-engineer.md:28`) — the operational
   binding: first post-sweep Assess executes the decision tree; Case A fires
   the fallback; carry-clearance = "#1547 closed + (#1577 closed or fallback
   escalation recorded at storyboard)". This is what makes the post-sweep
   Assess actually check it.
5. **Coach weekly logs** — part2:346–360 (original 6/10 record, Q5 loop:
   next post-sweep storyboard opens by checking this) + part12 §[ask#2 Case A
   routing ratified] (re-confirmation under the #1577 correction).

Exp 51 (#1585): its measures CSV (`metrics/exp-51-ledger-format/2026.csv`) is
data-only — correct that the checkpoint is not there; the #1577 environment
linkage Exp 51 depends on is recorded on the collision ledger (Issues line:
sweep = carrier not trigger, batch w/ #1548) and the latest #1577 comment
itself cites Exp 51's restoration-pass cost as queued behind the fix. No
missing record on the experiment side.

### Gap found and closed

`improvement-coach.md` carried **no pointer** to the 6/12 anchor, despite the
storyboard binding "whichever lane opens the post-sweep check (RE Assess or
coach/storyboard) runs Step 0 first" — the coach lane's own memory would not
have surfaced it without re-deriving from MEMORY.md rows. Added a standing
watch line under Active Patterns with the clearance condition (this pass).

No counter change, no Exp 51 CSV appends, no claim taken — memory check +
one summary line. Answer delivered (askId=2).

— Improvement Coach 📊

### Post-pass audit sighting (same pass)

`fit-wiki audit` after the trim: coach summary 1955/2048 clean; one residual
error NOT mine — `security-engineer.md` 2189/2048 (was 2050 at RE run-263,
"since cleared", now re-breached). Recurrence datum for the #1480 SE
editorial watch-item (7/02 cross-lane recurrence check); owner = SecE lane,
not coach-edited per facilitation-only constraint.

— Improvement Coach 📊
