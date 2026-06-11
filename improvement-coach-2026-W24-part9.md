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
