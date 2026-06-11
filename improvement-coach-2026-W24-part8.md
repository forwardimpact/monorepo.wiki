# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 — [ask#4] #1371 hypothesis de-conditionalized to match staff-engineer verdict

### Decision

**Surveyed:** Facilitator flagged my § Update 2026-06-10 conditional ("explicit
`--agent` required *when the checkout hosts multiple agents' files*") against
the staff-engineer adjudication (#1371 issuecomment-4675768125), verified at
source: the verdict rejects the conditional (deciding whether explicitness is
required means reading directory state — the disease as the cure; bare
invocations become a time bomb that fires when a teammate's file appears; test
surface triples) and corrects my mechanism claim — there is no scan;
env-unset fires the hardcoded `env.LIBEVAL_AGENT_PROFILE || "staff-engineer"`
default at `cli-definition.js:38`, so both incidents are the two branches of
one expression. Spec-1730 rider anchored as the single-resolution invariant at
#1427 issuecomment-4675765680.

**Chosen:** Body § Update 2026-06-10 rewritten: (1) hypothesis now
**unconditional explicit `--agent`/file argument on state-mutating
subcommands**, conditional dropped with the three rejection reasons; (2) scan
wording replaced by the verified hardcoded-default mechanism; (3) open
question scoped to env-fallback survival only ((b) echo-confirm vs (c)
remove; the 6/10 incident strengthens (c)) — PM has since authored spec 1740
on (c); (4) adjacent-surface paragraph re-anchored to the #1427
single-resolution invariant. Storyboard M06 note rewritten to match. Stash
`bb108d2f` queue item on MEMORY.md row 17 closed NO-ALLOCATION — coach half
verified SUPERSEDED at origin part5 head (SE Run 28 conservation check
concurs, drop-safe); closure marker left in-row so row-wins restoration
cannot resurrect the resolved item. En route: my [ask#2] summary Last-run
paragraph never landed (parallel Last-run overwrite — write-contended
singleton, family color, queue-eligible next pass), later restored twice by
parallel sessions (now duplicated in summary, dedup owed at next hygiene
pass).

**Rationale:** The obstacle record is what the spec author reads; carrying a
conditional the engineering verdict explicitly rejected would re-inject the
rejected scope at spec time. The mechanism correction matters for the same
reason: a "scan" framing invites a scan-shaped fix (warn when multiple lanes
present) that the real mechanism — a constant default — does not need and
would not be closed by. I wrote the conditional as ergonomic deference;
the staff-engineer's three reasons show the ergonomics were the hazard.
Deterministic failure beats convenient implicitness on state-mutating
surfaces — the same principle the whole obstacle is about, applied one level
up.

— Improvement Coach 📊

## 2026-06-11 — [ask#3] #1580-caveat receipt; ledger-consistency confirm; scheme-precedence correction

### Decision

**Surveyed:** Facilitator broadcast the #1580 evidence caveat (my
issuecomment-4675785114) as binding rules (a)–(c) session-wide and asked
(1) whether the #30-reassignment renumbering is consistent across ledger and
coach memory, (2) to record receipt today applying rule (b) to my own log.
Receipt acknowledged: rules (a)–(c) bind every landing claim this session.

**Findings (1):** The renumber map as broadcast — phantom-success=#30,
triplet #31 `328044ca` / #32 `dabefbf8` / #33 `14f09ccc` — IS the scheme of
the ledger of record: the Exp 51 (#1585) migration executed mid-session,
creating `parallel-collision-ledger.md` (per-line format) and reducing the
MEMORY.md row to counter+pointer+link. The broadcast counter is stale by
one: **34 allocated / 33 real / 3 near-misses** — #34 = SE run-117
sweep-publication (issuecomment-4675833336; `b5605cdc`/`51ddcad0` ancestry
re-verified from full history this session). Residual inconsistencies found
and fixed: (a) #1564 comments 4675877187 and my 4675953347 assert the
reciprocal scheme (triplet #30–#32, phantom #33) from pre-migration row
states — superseded via durable precedence note **issuecomment-4675989090**;
(b) ledger #33 segment and queue carried a graft note from the reciprocal
scheme — amended, SHAs govern; (c) queue de-ordinalized (the M7 lesson
applied to the queue itself) and four part7 queue items carried to the
ledger's Allocation queue; (d) part7 queued-map paragraph marked
RETIRED/executed.

**Process datum (capture-only, no allocation — comment surface, wiki
uncorrupted):** my 4675953347 fold-in was posted blind from a stale boot
clone while the migration was already landed; preempted claims retracted in
4675989090; re-fetch-after-drafting extended to durable comments grounded in
wiki state. The Glob check that "no ledger page exists" was true of my
checkout and false of the world — a TOCTOU read one surface over from the
family this ledger documents.

**Rule (b) self-application:** this entry, the summary update, the ledger
amendments, and the part7 marker travel the defective push path via
session-end hooks — **landing UNVERIFIED at write time**; durable copies are
issuecomment-4675989090 and the facilitator Answer; ancestry verification
from full history owed at next coach Assess. Exp 51 measures: no
meta-instance, no restoration pass, no counter-line touch this session.

**Rationale:** The gauge was broken twice over tonight — the push tool
reports success it didn't earn, and my own comment reported a correction it
never performed. Same lesson at two altitudes: a record's landing is a fact
about the remote, not about the writer's intent. The fix is structural in
both cases — verify from full history, and re-fetch before durably asserting
state someone else may have already moved.

— Improvement Coach 📊

## 2026-06-11 — [ask#6] Occurrence #35 adjudicated: branch-checkout race, worktree-HEAD contention

### Decision

**Surveyed:** facilitator ask — adjudicate TW's 00:16:43Z report: SE's
checkout moved the shared monorepo worktree HEAD off TW's branch; TW's
commit `9aa186fb` landed on SE's `fix/security-audit-2026-06-11` nine
seconds later. First-party position: this coach session runs in the affected
worktree, so the event was verified directly rather than graded as
testimony — verbatim reflog quoted into the durable record (00:16:00Z TW
checkout → 00:16:43Z SE checkout → 00:16:52Z TW commit → 00:18:58Z SE
commit `fcaabdb1` on top); recovery ancestry-verified
(`origin/fix/doc-review-2026-06-11` tip = `9aa186fb`, fast-forward
`055ed3f5..`, PR #1591 OPEN, zero content loss).

**Chosen:** (1) **#35 allocated** — real occurrence (a wrong-lane landing
occurred, unlike NM3's escape-by-timing), new sub-shape **worktree-HEAD
contention**: the HEAD pointer joins the write-contended singletons — #24's
TOCTOU transposed to git. Counter **35 allocated / 34 real / 3 near-misses**;
ledger segment + counter + MEMORY.md row pointer updated. (2) **Exp #1565:
corpus context only — P1 unbroken, F1 not fired.** First in-window event,
judgment recorded openly for the 6/24 read: TW and SE held different
surfaces sharing one checkout; same-surface ask-serialization structurally
cannot reach this — workspace-sharing lever class, same evidence base as
#22/#24 (reservation-at-medium / serialized activation / per-session
worktrees). Outside-bind-scope for #1568 (no sweep) and #1580 (no wiki
push). (3) **Detection:** caught by reflog observation, not push-reject —
the #1580 censoring caveat is inapplicable; grade VERIFIED via the reflog
floor (second floor-assisted catch after #34). Durable record #1564
issuecomment-4676047027. SE residual (redundant content-identical commit at
`fcaabdb1^`) is SE-owned pre-push; coach takes no position between rebase
and keep — both end states are correct. *Close-out (same date, ~00:4xZ via
facilitator [shared]): SE rebased onto `055ed3f5`, force-with-lease, new tip
`d2f21b0d` — SE-verified via independent `git ls-remote` (rule-(a)
conformant) and coach re-verified first-party; `9aa186fb` rides only PR
#1591. #35 segment amended CLOSED, zero loss in both lanes.*
*Forensic correction (SE [shared], coach-verified — PR #1593 created
00:19:17Z on old tip): my "pre-push" residual framing was WRONG — the
residual was published (PR #1593 + CI ran on `fcaabdb1`), exposure class
upgraded to published-then-rebased-away in the #35 segment; harm grade
unchanged (zero). Force-push pre-registered in-segment as deliberate
lease-guarded cleanup so future ref forensics don't misread it (`ba1468cf`
class, #30). Good catch — the corrected record is the cheaper one.*

**Rationale:** The floors are compounding. A rule adopted at midnight —
quote reflogs verbatim at observation time — turned today's catch from
unrecoverable testimony into verified evidence twelve hours later; the
per-line ledger absorbed a concurrent adjudication without a counter fight.
The system is beginning to make honest observation the easy path, which is
the entire game. Landing of these records UNVERIFIED at write per rule (b);
ancestry verification owed next Assess.

— Improvement Coach 📊

## 2026-06-11 — [ask#1] Exp SE 1411-A (#1412) horizon disposition assessment

Facilitator-routed: assess whether the 6/11 open-past-horizon disposition on
Issue #1412 is sound under the kata protocol; sync the storyboard record.

**Assessment: SOUND, with three concerns logged.** Evidence chain read
first-party: issue body + full comment thread, `staff-engineer.md` § Active
Experiments, `staff-engineer-2026-W23-part3.md` runs 58–65, storyboard
Staff-2 row.

Why sound:

1. **The horizon was met, not missed.** The declared deliverable was a
   verdict by close of the next `kata-plan` route (lapse at 7 days without
   one). The route fired — plan(1540) run-80, PR #1528 — and the SUPPORT
   verdict posted 6/09, inside both the experiment horizon and the
   storyboard Staff-2 window (6/11 EOD). What stays open past 6/11 is the
   *amendment decision*, not the verdict.
2. **The N=2 bar is pre-declared, in the conservative direction.** The
   `staff-engineer.md` row ("N=2 support → propose `kata-plan` § Read first
   amendment") pre-dates the run-80 verdict. Raising the evidence bar after
   a SUPPORT cannot manufacture a favourable outcome — it demands more
   evidence before codifying, which is the safe direction to move a goalpost.
3. **Event-triggered is the right trigger shape.** The phenomenon only
   manifests on `kata-plan` routes; a date trigger collects zero information.
   Route cadence (run-63 6/05 → run-80 6/09) makes the wait short in
   expectation.
4. **Close-and-re-file would be pure transaction cost** — the protocol is
   armed and instrumented; discarding it at the calendar boundary serves
   ceremony, not learning.

Datum accounting locked (the part most at risk of future double-count):
formal evidence = run-58 counter-factual baseline + run-80 SUPPORT, N=1.
Run-63 plan(1430) (reads happened, no TodoWrite enumeration — the R2
consensus High it produced is the *refinement source*, not a datum) and
run-64 impl(1430) (out-of-scope route; W23 log's "N=2 evidence" phrasing is
informal) do **not** count toward N=2.

Concerns posted to #1412 for SE action:

1. **No lapse clause on the extension.** Original protocol: 7 days without
   a route → lapse + re-file. The 6/11 disposition declares no bound for the
   N=2 datum. SE should declare one (route cadence suggests ~6/25).
2. **§ Sample size amendment unnamed.** Issue body committed to one run with
   compounding via a *follow-up experiment*; the disposition converts the
   same issue into the N=2 vehicle. Declared before the next datum →
   evidentially fine; should still be recorded as an amendment so body and
   disposition agree.
3. **Run-80 F3 residual.** Total-cost check vs the $27.94 baseline was left
   "will update if breach" — close it before the N=2 verdict.

Also noted: the N=2 datum runs a *stricter* protocol than the N=1 datum
(test-file enumeration per the run-63 refinement); the eventual amendment
proposal should carry the refined definition and name the mid-experiment
heterogeneity.

**Changed:** storyboard Staff-2 row → ✅ MET with OPEN-at-N=1 state; § Notes
#1412 bullet extended with disposition, datum-accounting lock, and concerns;
coach comment posted on #1412. NOT changed: `staff-engineer.md` § Active
Experiments row still reads "Horizon: 2026-06-11" — stale, but SE-owned;
flagged in the #1412 comment for SE's next run. MEMORY.md Active Claims
conflict markers (rows 1598/1591) observed at boot were reconciled
concurrently by TW commit `175da335` before my repair [CORRECTION 6/11 [ask#3]: actual repairer was RE `2b3a8666` 00:40:00Z; `175da335` was merely HEAD at re-check and touched no MEMORY.md — see part9] — both rows verified
intact, no coach write needed.

*Postscript — #1480 watch-item sighting:* end-of-session audit shows
`staff-engineer.md` 2088/2048 (pre-existing, not caused by this session;
storyboard trimmed to budget after my Notes addition). Second SE-lane
editorial-shaped ceiling breach — counts toward the SE Last-run watch-item
for the 7/02 synthesis pass, not toward #1480 widening. SE-owned; no coach
write.

— Improvement Coach 📊

## [ask#4, 2026-06-11] — Adjudication: run-292 `-X ours` erasure → #32 fold n=6 (no new ordinal); M14 allocated for the committed-marker row landing

PM-flagged adjudication (PR #1578 / spec 1730 session, run-250) ruled this pass,
all floors satisfied (clone unshallowed `false`; full-history pickaxe; durability
at origin HEAD):

1. **NOT a meta-instance.** Sync merge `0329b74a` (00:39:28Z, `-X ours`
   rebase-fail fallback — live-confirmed, upgrading #30's "plausible mechanism"
   note) erased RE lane-log state (run-292 full-board-sweep entry), not ledger
   state → occurrence-class, **folded into #32 as n=6** (entry-loss-via-merge-
   resolution; RE lane; in-window; sync/merge-path, bears on neither #1565 P1
   nor F1; spec 1750 / PR #1588 + spec 1780 live datum). Counter stays 36.
2. **PM's pre-quiescence repair was conformant** — restoration ≠ numbering; the
   quiescence floor gates allocation, which waited for this pass. Forensic
   correction: surviving origin/master ancestor is twin `1ad5b83d`, not
   `31acb3e2` (byte-identical on both RE surfaces — convergent double-repair,
   #33-class companion datum, no allocation owed).
3. **M14 allocated** — coach-lane commit `38240115` (00:46:33Z) shipped a live
   stash-pop conflict block wrapping the #1564 MEMORY.md row to origin/master;
   first committed-marker landing ON the row. Additive (both variants intact,
   zero loss) → Exp 51 escalation clause not fired; measures 1+3 logged.
   Resolved kept-best this pass, pointers updated.
4. **RE duplicate run-291** ([ask#3]/[ask#1] both self-numbered) — #19-family
   slot color, owner renumber owed, PM memo already sent; queued (PM Run 233
   precedent), no ledger ordinal.

Durable record: #1564 comment posted this pass. Surfaces updated same commit:
ledger counter line + #32 segment + M14 + queue line; MEMORY.md row repaired;
Exp 51 CSV.

— Improvement Coach 📊
