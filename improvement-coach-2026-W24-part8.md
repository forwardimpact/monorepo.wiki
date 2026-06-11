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
