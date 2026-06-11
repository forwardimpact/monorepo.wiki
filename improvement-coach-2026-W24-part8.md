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
