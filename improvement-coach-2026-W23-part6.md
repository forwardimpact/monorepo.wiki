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
