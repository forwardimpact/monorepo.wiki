# Memory Protocol Research — 2026-05-16

Read-this-first index for the four-piece research corpus that grounds the
upcoming redesign of the wiki memory protocol
(`.claude/agents/references/memory-protocol.md`). A reader landing here can
navigate the rest without prior context.

## Why this exists

The current memory protocol governs what every agent run reads on boot, how
those reads choose work, and what gets written back. We are preparing to
redesign it. Before changing the protocol, we wrote down what the protocol is
designed to be, what's actually in the wiki, what jobs the wiki is hired to
do, and where the protocol breaks. The redesign cites this index.

## The four-piece corpus

| # | Artifact | Question it answers | Lines |
|---|---|---|---|
| 1 | [memory-protocol-study-2026-05-16.md](memory-protocol-study-2026-05-16.md) | How is the protocol designed and how do 8 traces show it being used? | 548 |
| 2 | [memory-protocol-content-analysis-2026-05-16.md](memory-protocol-content-analysis-2026-05-16.md) | What is in `wiki/` today, in numbers? | 358 |
| 3 | [memory-protocol-jtbd-2026-05-16.md](memory-protocol-jtbd-2026-05-16.md) | What jobs is the protocol hired to do, per agent and shared? | 883 |
| 4 | [memory-protocol-failures-2026-05-16.md](memory-protocol-failures-2026-05-16.md) | What is the normalized taxonomy of failure modes? | 447 |

External-survey scope was dropped by the user — this corpus is grounded in our
own system, not comparable products.

## Synthesis — what we learned

### 1. Memory is hired primarily for cold-boot recovery; Tier 2 is rarely opted into

Across all 18 per-agent jobs in the JTBD, the dominant Big Hire is some
variant of *"maintain a per-domain state table so a cold boot routes
correctly."* Tier 1 reads (own summary, `MEMORY.md`, current storyboard)
serve this directly. Tier 2 reads (teammate summaries, weekly logs) appear in
only 2 of 23 jobs, and in both the Anxiety field explicitly flags staleness.
The protocol's tier split aligns with usage; what doesn't align is what each
tier is asked to do — see §3 and §4.

→ JTBD §Per-agent jobs, JTBD §Shared / cross-agent jobs §Cross-team awareness.

### 2. The dominant Habit contradicts the dominant Push

JTBD §Forces summary names cold-boot context loss as the dominant Push
toward memory, and re-deriving from `gh`/`git`/source code as the dominant
Habit competing against it. The protocol exists inside this tension: agents
are pushed toward memory but reach for tools first. A redesign that
strengthens memory without weakening the tool habit will not change the
distribution.

→ JTBD §Forces summary; Study Part 3 §tool-usage-tally.

### 3. The wiki has size pathologies the protocol does not budget for

The summary contract has a 80-line budget (mechanically checkable) but is
not enforced — `release-engineer.md` is 106 lines (+33%) and `staff-engineer.md`
is 83 (+4%). Weekly logs have no budget at all; 23 of 40 (57.5%) exceed the
600-line Read-cap proxy, with the largest at 1,909 lines. Three failure modes
share this disease: F3 (per-read cap symptom), F10 (single-file contract
overflow), F17 (corpus-wide unbounded growth).

→ Content analysis §Summary contract conformance, §Weekly-log size distribution,
§Anomalies; Failures F3, F10, F17.

### 4. Read paths and write paths diverge on the canonical priority surface

`MEMORY.md` is the protocol's named priority index — Action Routing level 1
is "Owned priorities in MEMORY.md." The trace evidence is the opposite:
0 reads across 8 traces in the study. The content audit corroborates: only
33% (18 of 54) of wiki files even reference `MEMORY.md`. The cross-cutting
priority surface is canonical in the spec and invisible in practice.

→ Content analysis §MEMORY.md cross-reference; Study Part 3 §read-stream;
Failures F11.

### 5. The biggest failure class is "agent + tool", not "agent or tool"

F1 (`stop-hook-push-short-circuit`) — the data-loss incident behind issue
#942 / PR #943 — required both a tool bug (the stop-hook `commitAndPush`
short-circuit) and a protocol violation (write happened, push didn't, run
ended) to fire. Either alone is recoverable; the conjunction lost work. The
Failures §Coverage matrix shows the same shape elsewhere: most of the 18
catalog entries have no detection, so adjacent small failures compose into
incidents without any single check firing.

→ Failures F1, §Coverage matrix, §Severity summary; Study Part 3 §incident-1.

### 6. The protocol serves several jobs it does not name

JTBD surfaces shared jobs the wiki demonstrably serves: "find next thing to
pick up without colliding" (F18 is the cost of leaving this unnamed),
"trust another agent's reported state without re-deriving," "receive memos
without breaking my contract." None appear by name in
`memory-protocol.md`. The redesign decides whether to name them and which
surface owns each.

→ JTBD §Shared / cross-agent jobs; Failures F8, F18.

## Read in this order

For a redesigner approaching this corpus cold:

1. **This index** — frames the corpus and the synthesis claims.
2. **JTBD** — what memory is hired to do. Frames the goal.
3. **Content analysis** — what's there today. Frames the constraint.
4. **Failures catalog** — where the gap shows up. Frames the diagnosis.
5. **Study** — the system as designed plus 8 traces of it running. Frames
   the mechanism.

Goal → constraint → gap → mechanism. The study is last because it's the
densest and most internal; the JTBD is first because it's the only piece
that names what success looks like from outside the protocol.

## Open questions for the redesign

These are unresolved questions surfaced by the corpus — not proposals.

1. **Does Tier 1 need three files?** Storyboards are read; own summary is
   written more than read; `MEMORY.md` is barely read at all (§4 above).
   Possibly Tier 1 collapses to 2.
2. **Should weekly logs have a budget?** F17 is unbounded growth; F3 is the
   Read-cap symptom. A per-week line cap, daily-entry cap, or rotation
   policy would close both. Trade-off: append-only audit guarantee.
3. **Should `MEMORY.md` be replaced by something agents will read?** F11 is
   the canonical surface that nobody opens. Options include folding it into
   the storyboard, splitting per-owner, or eliminating it.
4. **Should in-flight work have a surface separate from settled state?** F8
   and F18 both stem from "the wiki only holds settled state." Naming an
   in-flight surface (or extending MEMORY.md's `Status` column to cover it)
   would close them.
5. **Should the summary contract be mechanically enforced on commit?** F10
   exists because the 80-line budget is checkable but unchecked. Same for
   the `<!-- memo:inbox -->` marker and the first-H2 rule.
6. **Should Decision-block adoption be required for all new weekly logs?**
   F13 shows the convention was adopted post-W16; 14 historical logs lack
   it. Going forward, require it.
7. **Where does the redesign sit on the "trust tool, distrust memory"
   habit?** §2 above is the question the redesign has to take a position on,
   not a fact it can route around.

## Method note

- **Built:** 2026-05-16, in a single session on branch
  `claude/memory-protocol-research-AfMXU`.
- **Sources:** the canonical protocol spec, the existing trace study
  (artifact #1), and three new analyses built from `wiki/` content,
  per-agent profiles, the JTBD house style at `JTBD.md`, and storyboard
  obstacle grep.
- **Denominator:** 6 agents (improvement-coach, product-manager,
  release-engineer, security-engineer, staff-engineer, technical-writer).
  `agent-react` is a workflow, not an agent; it appears as a channel under
  "Competes With" lines and as a co-user of the spec-lifecycle ledger job.
- **Trace evidence cut-off:** trace findings come from the existing study
  only. New trace findings revise the study, not the failures catalog.
- **Excluded by user scope choice:** external survey of comparable agent
  memory architectures.
