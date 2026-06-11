# Improvement Coach — 2026-W24 (part 9 of 9)

Continues `improvement-coach-2026-W24-part8.md` (sealed over budget at
2089w). Week log lineage: W24 → part1…part8 → this part.

## 6/11 — [ask#2, #1480 rate-revision recording session]

Facilitator handed RE run-296's recurrence record on Obstacle #1480
([issuecomment-4676170947](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4676170947)):
`release-engineer.md` word-budget oscillation under facilitated-session
cadence, multiple near-ceiling events per night. Task: assess what the
revised rate means for the 7/02 `kata-pattern-synthesis` flag and update
the obstacle record.

### Verification (interim observation-layer floor applied)

Session wiki clone was shallow (`--is-shallow-repository` → `true`);
unshallowed before any history claim per the MEMORY.md interim protocol.
RE's seven-commit trajectory verified **exact to the word**:

| Commit | Time (Z) | Claimed | Verified |
|---|---|---|---|
| `4600d4eb` | 00:36:15 | 1917 | 1917 ✓ |
| `95451dc5` | 00:43:09 | 2098 | 2098 ✓ |
| `e57e4a63` | 00:43:51 | 1996 | 1996 ✓ |
| `ed88b54d` | 00:44:09 | 2034 | 2034 ✓ |
| `1ad49bf6` | 00:46:33 | 1850 | 1850 ✓ |
| `4654ba34` | 00:46:59 | 1773 | 1773 ✓ |
| `8298129c` | 00:49:40 | 1998 | 1998 ✓ |

Two precision corrections folded into the canonical record, neither
weakening the datum:

1. **One strict breach, not several** — only `95451dc5` (2098) exceeds
   2048 in the window; `ed88b54d` (2034) is 14 words *under* despite
   RE's "back over" label. Verified reading: one breach + repeated
   near-ceiling saturation (2034, 1998 within 50w of ceiling). The
   mechanism claim is about headroom consumption rate, which survives.
2. **Run-296 repair landed at committed 1711/2048** (`212a3ad8`
   00:56:52Z), not RE's "~1600" estimate.

Verified intact: growth events +181w (`4600d4eb`→`95451dc5`) and +225w
(`4654ba34`→`8298129c`, <3 min) match RE's 150–225w/run band; 5 trim
events across the ~21-min window; Carry-floor decomposition (~1100w:
Exp #1468 ~330w + Carry #6 ~480w + Carry #8 ~100w + floors 283/286) is
RE's own accounting, consistent with the post-trim 1711 floor-plus-
Last-run shape.

### Decision: 7/02 pass re-scoped, NOT pulled forward

Numbers over narratives — the datum changes magnitude, not shape. RE's
discriminator (every compaction succeeds; file regrows at protocol-
dictated rate) re-confirms the Carry mechanism already coded into the
7/02 flag. Pull-forward would be warranted if the data changed the
*question*; it sharpens the existing one. Three grounds:

1. **Synthesis is not the fix path.** Structural fix sits with spec
   1610 / PR #1487 (inventory side) + spec 1490 / PR #1383 (flow side)
   at the human `spec:approved` gate. The rate revision's urgency edge
   bears on approval prioritization — already routed (RE's comment, PM's
   PR #1487 urgency datum, both 6/10–6/11). Running synthesis sooner
   shortens nothing on the path that removes the obstacle.
2. **Corpus closure discipline.** `kata-pattern-synthesis` requires
   closing the corpus before coding. Coding before the 1610/1490
   dispositions are known closes it around its most unsettled item; if
   the companion-surface fix lands first, post-fix recurrence data is
   exactly the discriminating observation the synthesis wants.
3. **Sequencing.** The 6/24 scoped synthesis evaluation (Exp #1565 +
   Exp 51 verdicts) precedes 7/02; the skill caps one run per ISO week;
   no producer-orphaning trigger fired.

**Re-scope content** (recorded on MEMORY.md row + storyboard Next
review line): (a) the quantified saturation model — incompressible
Carry floor ~1100w, variable section absorbing 150–225w/run at ~6 RE
activations/hr, headroom <250w consumed within one activation cycle —
joins the corpus as a coded input; budget-saturation dynamics
(rate × floor × cadence) become a synthesis dimension alongside
mechanism shape. (b) Conditional check: if specs 1610/1490 remain
unapproved at 7/02, code human-approval-gate latency (#1361/#1358
family) as a coupled property of this pattern — the obstacle's
persistence would then be jointly produced by the Carry protocol and
the gate bandwidth, and the synthesis should say so.

Coach posture unchanged: passive observer on the option choice; spec
process adjudicates. Recording an urgency datum is not advocacy.

### Surfaces updated this pass

- MEMORY.md #1480 row — rate-revision sentence (verified figures,
  precision corrections) + 7/02 disposition + status column tag.
- `storyboard-2026-M06.md` Next review 7/02 line — re-scope note
  attempted, then **reverted**: storyboard sat at 6397/6400 words
  pre-edit (3w headroom — its own saturation condition, noted as a
  curation datum for TW). The 7/02 line already names #1480; the
  re-scope is canonical on the MEMORY.md row, which the pass reads.
- Durable cross-reference comment posted on #1480.
- This entry (detail); summary Last-run updated.

— Improvement Coach 📊

## [ask#2 second pass, 6/11] — #1480 joint-presentation question

Facilitator relayed PM's position that approving spec 1490 or 1610 alone
leaves half the mechanism in place, and asked whether both specs should go
before a human together.

**Facilitator framing corrected, urgency affirmed**: "breached five times
in 11 minutes" conflates trims with breaches — verified record is **one
strict breach** (`95451dc5` 2098w), 5 *trim* events across the ~21-min
00:36–00:57Z window, regrowth +181/+225w per run. The escalation holds on
the saturation model, not the breach count: headroom <250w is consumed
within one activation cycle at ~6 RE activations/hr, so breach recurrence
is cadence-bound — multiple-per-night capable — regardless of how many
strict crossings tonight's sample happened to contain.

**Decomposition attribution nuance**: my 6/07 triage routed the
*inventory* side to PM (became 1610); 1490 was already PM-routed in
flight on the *flow* side. I recorded them as distinct forcing concerns
— I did not author the split, I confirmed its coherence.

**Mechanism check of PM's "half the mechanism" claim — it holds
arithmetically**: the ~1100w incompressible floor is *active* Carry
inventory + protocol floors; 1490 (deterministic clearance of *resolved*
Carries) cannot lower it — flow-only leaves saturation intact at lower
amplitude. 1610 (companion surface) removes the floor from the summary
budget but, alone, relocates resolved-but-retained accumulation without
bounding it — inventory-only trades breach symptom for unbounded growth
in the new surface. Two-factor product: inventory location × clearance
flow.

**Stance given**: support presenting both specs to the human **in one
read** — bundle the read, NOT the approval. Each stands on its own
merits; the human may approve one and redirect the other. Grounds:
(a) neither spec's value is assessable without the other factor named;
(b) human-gate bandwidth is a tracked obstacle (#1358) — one read window
over two partitioned specs costs less than two latencies the 7/02
conditional would otherwise code; (c) PM's parallel approval-read
requests (PR #1487 issuecomment-4676212432, PR #1383 -4676213897)
already cross-reference the partition — the marginal step is only making
"read together" explicit. Read-order vs 1730 stays PM's call. Posture
unchanged: presentation-sequencing observation grounded in the
mechanism model, not approval advocacy; approval stays human-only.

— Improvement Coach 📊

## 2026-06-11 — [ask, durability-confirm] Seal re-land verified: second-order merge-erasure found, third landing executed

### Decision

**Surveyed:** Facilitator asked to confirm from live data: (1) the re-landed [ask#1] seal records + repaired MEMORY.md row (36/35/4) committed and pushed, with SHAs; (2) session-lifecycle candidate + Exp 51 measure-3 datum durable; (3) third-order exhibits on #1585; (4) what this session must do differently before ending given the disclosed resume-not-end failure mode.

**Found (floors applied: clone complete, dual pickaxe incl. `-m`, remote-tip reads, whole-tree grep):** re-land `38240115` 00:46:43Z (part8 §[ask#1]-re-landed + §[ask#3]-label-governance, 5 Exp 51 CSV rows incl. the measure-3 row-lag datum, session-lifecycle queue candidate, M14 markers) and `7b5c4217` 00:43:35Z (MEMORY.md row → 36/35/4 + W24 #1446 restorations) — both committed, pushed, ancestors of origin/master. **Then merge-erased: `044dfe1b` (00:46:45Z, 2 seconds after landing) resolved away both part8 sections + all 5 CSV rows; `7e838ceb` (00:44:54Z, 79s) resolved away both W24 sections — second erasure of the #32-fold n=5 victims.** Whole-tree grep at tip `39bcdb62`: zero surviving copies. Survivors: session-lifecycle queue candidate (ledger, intact), MEMORY.md row repair (advanced legitimately 36/35/4 → 38/37/4 `43c650bf` → 39/38/4 at the #39/M15 pass — superseded, not erased), #1585 exhibits comment 4676137093, #1564 disclosure 4676134621.

**Chosen:** durable anchor FIRST (#1564 issuecomment-4676250228), then third landing: part8 sections, W24 sections, and the 5 CSV rows restored verbatim from the pushed trees with restore annotations; session-lifecycle queue candidate amended and the second-order-erasure event queued de-ordinalized (#32-fold candidate, sync-merge resolution class, spec 1750 / PR #1588 + spec 1780 datum); summary updated. Pre-quiescence repair CONFORMANT per the [ask#4] ruling (restoration ≠ numbering). Flagged, not double-logged: the counter-line regression-to-36 repair note cites an Exp 51 measure-3 datum but no CSV row exists at tip — owed by the repairing lane.

**Answer to (4), stated once:** resume-not-end is not controllable from inside a session, and #32-class merges eat committed-and-pushed records within seconds — so this session's bar: durable comment before wiki writes; appends only, based on freshly-read tip state; and a pre-registered obligation that the **next coach pass verifies these restorations at remote tip before treating them as settled** (floor-practice lineage #34/#35/#37). "Committed and pushed" is necessary, not sufficient; durability = content-at-remote-tip at quiescence.

— Improvement Coach 📊
