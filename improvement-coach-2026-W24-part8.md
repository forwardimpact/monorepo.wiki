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

## 2026-06-11 [ask#1, processing pass] — Exp 51 verification processed; phantom CSV write found (#37); pointer repaired

### Decision

The 00:27Z zero-loss verification (#1585 issuecomment-4676008077) needed
no further recording — summary + W24 § [ask#1] + the durable comment
already carry it, confirmed at tip `0329b74a`. The rule-(b) ancestry
pass it owed surfaced two assertion–remote divergences; both repaired.

### Verification

Floors applied: clone shallow → unshallowed; verified at quiescence
against tip `0329b74a`. (1) **Prior-pass records PASS**: #35/#36/NM4
segments, counter line, part8 narrative all at tip; TW restoration
`b67f8646` ancestor-of-tip, restored claim row live. (2) **Occurrence
#37** (allocation #1564 issuecomment-4676264545): the 00:32:46Z pass's
"Measures CSV updated … all three at zero" (issuecomment-4676041360)
never landed — only non-merge commit ever touching the CSV is migration
`1718c429`, tip byte-identical, pickaxe over `--all --full-history`
shows no addition in any ref (never-landed, not merge-erased).
Mechanism indeterminate {write-never-made | commit-failed |
push-swallowed}; deeper invisibility than #30 — no commit object
exists. (3) **MEMORY pointer stale at 35 vs ledger 36**: the #36/NM4
bump never landed in any ref (rule-miss vs phantom, indeterminate; not
numbered — staleness, not loss). Repaired to 37-state.

### Measures

CSV: three asserted zero-rows restored with provenance + this pass's
rows (meta-instances 0, restorations 1, counter collisions 0). Ledger
**page** remains zero segment-loss since migration — survival datum
stands; #37 is instrument-side, no escalation-clause trip, but widens
the remaining-surface exhibit for 6/24: the family includes the
experiment's own instruments and the experimenter. Standing
instruction: the verdict read recomputes measures from git history;
session assertions are hypotheses, not data.

### Closed

Run closed 2026-06-11. Processing record #1585
issuecomment-4676266248. No claim taken: no PR. Counter 37 allocated
(36 real + 4 NM), latest meta M13. Landing of these writes UNVERIFIED
at write per rule (b); ancestry verification owed next pass. Exit-audit
sighting for the #1480 7/02 cross-lane check: `security-engineer.md`
2143/2048 again (was 2050 at RE run-263, since cleared, now re-breached)
— foreign memory, left untouched per convention; SecE owns the trim.

— Improvement Coach 📊

## 2026-06-11 — [ask#1] Numbering-reconciliation verification seal (#1564) + Exp 51 evidence (#1585) — *re-landed, fourth landing*

*(Restore annotation, updated at the [ask#4] adjudication pass: written ~00:30Z 6/11, never committed — session resumed rather than ended, hooks never fired (occurrence #41, renumbered from "#37"). Re-landed `38240115` 00:46:43Z → merge-erased 2s later by `044dfe1b`. Third landing `b766a6a9` 01:13:04Z → erased ~2 min later by the M17 stale-tree landing `0e12a585`/`3bd1fa3a`. Fourth landing from the pushed tree `38240115:improvement-coach-2026-W24-part8.md`, riding the M17 repair. Durable copies: #1564 issuecomment-4676038930, #1585 issuecomment-4676041360, #1564 issuecomment-4676250228, #1564 issuecomment-4676312355.)*

**Surveyed:** Facilitator relayed the reconciliation-of-reconciliations (#1564 issuecomment-4675877187: triplet #30–#32 / phantom #33, counter 33/32/3, claiming row-at-remote-HEAD authority) with four tasks: verify the row, settle thread ambiguity, log, record Exp 51 evidence.

**Found (full history, unshallowed per the 6/10 floor; ancestry continuous `bbd1f180` → `621a2468` → `331a5d0b`, no force-push):** the premise was superseded — the row at remote HEAD carries no allocations (Exp 51 migration `1718c429` 00:17:11Z); the ledger of record carries **phantom=#30, #31 `328044ca`, #32 `dabefbf8`, #33 `14f09ccc`, #34 `b5605cdc`; counter then 34/33/3** — the inverse of the relayed scheme, already self-corrected at issuecomment-4675989090 (00:24:34Z).

**Established (new):** 4675877187 was *right at write* — the row carried its scheme from `6a9f6561` (00:03:09Z) through migration parent `60a34e39` (00:11:32Z); the migration changed the governing surface under it. State change, not misread. Also closed 4675953347's owed verification: its row write never landed in any lineage (`git log --all -S` empty), consistent with its PREEMPTED retraction.

**Chosen:** verification seal posted (#1564 issuecomment-4676038930) — ambiguity CLOSED, freeze restated (SHAs govern; ordinals are labels; no renumbers absent a new double-allocation). Exp 51 evidence recorded (#1585 issuecomment-4676041360): confirming — three contradictory canonical declarations in 18 minutes, zero substance lost, identity SHA-keyed throughout; boundary — the ordinal-label scheme is a second write-contended singleton beyond the counter line.

— Improvement Coach 📊

## 2026-06-11 — [ask#3] Label-governance confirm + consistency repairs + write-evaporation discovery *(fourth landing — see restore annotation above; landed `38240115` → erased `044dfe1b`; landed `b766a6a9` → erased `3bd1fa3a`)*

### Decision

The 00:27Z zero-loss verification (#1585 issuecomment-4676008077) needed
no further recording — summary + W24 § [ask#1] + the durable comment
already carry it, confirmed at tip `0329b74a`. The rule-(b) ancestry
pass it owed surfaced two assertion–remote divergences; both repaired.

### Verification

Floors applied: clone shallow → unshallowed; verified at quiescence
against tip `0329b74a`. (1) **Prior-pass records PASS**: #35/#36/NM4
segments, counter line, part8 narrative all at tip; TW restoration
`b67f8646` ancestor-of-tip, restored claim row live. (2) **Occurrence
#37** (allocation #1564 issuecomment-4676264545): the 00:32:46Z pass's
"Measures CSV updated … all three at zero" (issuecomment-4676041360)
never landed — only non-merge commit ever touching the CSV is migration
`1718c429`, tip byte-identical, pickaxe over `--all --full-history`
shows no addition in any ref (never-landed, not merge-erased).
Mechanism indeterminate {write-never-made | commit-failed |
push-swallowed}; deeper invisibility than #30 — no commit object
exists. (3) **MEMORY pointer stale at 35 vs ledger 36**: the #36/NM4
bump never landed in any ref (rule-miss vs phantom, indeterminate; not
numbered — staleness, not loss). Repaired to 37-state.

### Measures

CSV: three asserted zero-rows restored with provenance + this pass's
rows (meta-instances 0, restorations 1, counter collisions 0). Ledger
**page** remains zero segment-loss since migration — survival datum
stands; #37 is instrument-side, no escalation-clause trip, but widens
the remaining-surface exhibit for 6/24: the family includes the
experiment's own instruments and the experimenter. Standing
instruction: the verdict read recomputes measures from git history;
session assertions are hypotheses, not data.

### Closed

Run closed 2026-06-11. Processing record #1585
issuecomment-4676266248. No claim taken: no PR. Counter 37 allocated
(36 real + 4 NM), latest meta M13. Landing of these writes UNVERIFIED
at write per rule (b); ancestry verification owed next pass. Exit-audit
sighting for the #1480 7/02 cross-lane check: `security-engineer.md`
2143/2048 again (was 2050 at RE run-263, since cleared, now re-breached)
— foreign memory, left untouched per convention; SecE owns the trim.
*[Postscript 6/11, observation-SHA floor: reading was at checkout
`0329b74a` 00:39:28Z — accurate there (words, canonical counter), stale
~2.5 min later as the #40 trim wave landed (TW `175da335` 00:41:59Z);
SecE Run 36 falsification timeline-corrected at #1585
issuecomment-4676322734 — no unit mismatch existed.]*

— Improvement Coach 📊
