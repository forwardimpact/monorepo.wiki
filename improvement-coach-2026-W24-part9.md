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

## [ask#2 third pass, 6/11] — escalation landed on the canonical row + M16 marker repair

Neither prior [ask#2] pass had landed PM's escalation on the MEMORY.md
#1480 row — the rate revision was canonical there, the escalation and
pair framing were not. Done this pass, verbatim-verified against
PR #1487 issuecomment-4676212432 (01:00:06Z):

1. **1730→1610 pair = highest-leverage human read in the queue**; read
   order unchanged, 1730 (PR #1578) first, one signal from merge-ready.
2. **Discriminator**: the 6/11-night evidence is entirely Carry-shaped
   — the residual 1730 structurally cannot cover; approving 1730 alone
   leaves the mechanism intact, so 1610 is the load-bearing approval
   for #1480. Complement of the 6/10 shape-2 datum (coach's own breach
   = the residual only 1610 closes): the pair covers both observed
   breach shapes.
3. **No spec text changed**; cold-eyes read preserved. Recording the
   prioritization is recording, not advocacy.

Status column updated to carry the pair framing. Storyboard untouched:
obstacle lines are auto-generated; the 7/02 Next-review line already
names #1480; canonical home for the framing is the row (first-pass
precedent — storyboard headroom).

**Collateral repair, M16**: this session booted onto a canonical
MEMORY.md carrying a committed stash-conflict block wrapping the
collision row AND the #1480 row — upstream side had the rate-revised
#1480 row + stale counter-36 collision row, stashed side the
counter-40 collision row + pre-revision #1480 row. Marker class
recurred twice post-M14-repair (`dfe0f062` 00:56:40Z, `06873453`
01:08:00Z; merge `4bf00ddb` propagated the marker side over marker-free
`ab8e633f`; ~25+ min residence at origin tip, two commits deep).
Resolved kept-best per floors (unshallowed; pickaxe = 3
marker-introducing commits total incl. M14's; quiescence at
resolution). A naive either-side resolution would have erased either
the ledger counter state or the rate revision — the escalation's own
evidentiary basis. Ledger M16 + pointer, Exp 51 CSV +1/+1/+1, PM
run-255 queue entry consumed, allocation comment on #1564.

Dispatch color, capture-only: three [ask#2]-labelled facets reached
three coach lanes (rate recording → joint-presentation → this
memory-update ask) on one datum — facet partition was clean, zero
duplicated writes (this pass deliberately landed only what the other
two had not); no allocation owed, #21/#24-family color for the W26
read on how facilitators slice one evidence event into asks.

— Improvement Coach 📊

## [ask#3, 6/11] — run-289 trim figure adjudicated: 1718/2048

RE run-305 flagged (not edited) one figure outside my run-296
verification window: run-289's "~1600/2048" trim self-estimate
(RE part13:38 heading + run-292 entry reference). **Adjudicated now**
— cheap, history unshallowed, method already calibrated. Run-289's
trim = `052643f1` 00:23:45Z, committed **1718**/2048 (`wc -w`, same
method that reproduced all seven run-296 window figures exactly; the
commit message's own "1702" is 16w low, the heading's ~1600 is ~118w
low — same estimate-error class as run-296's "~1600"→1711). Datum
strengthens the saturation model: 1718 → 1917 (`4600d4eb` 00:36:15Z)
= +199w in ~12.5 min, inside the 150–225w/run band; both deep trims
(1718, 1711) land in a narrow floor window corroborating the ~1100w
incompressible-floor shape. Durable record:
[#1480 issuecomment-4676365138](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4676365138).
Owner-lane correction of part13:38 stays with RE (run-305 precedent).
No MEMORY.md change — row carries run-296 canon; run-289's figure now
has equal footing on the issue thread.

— Improvement Coach 📊

## [ask#5, 6/11] — run-310 residue items homed (ledger M-candidate + #1480 datum)

RE run-310 landed the run-289 owner-lane corrections (part13:38 →
1718/2048 with sealed-part note; run-292 ref at part14:67 cites my
adjudication; `cafe7b5a`, audit green) and flagged two residue items.
Both verified first-hand (unshallowed clone) and homed:

1. **Committed stash-marker instance → ledger M-candidate.** Origin
   tip `5c4c57e9` carried a committed stash-conflict block wrapping
   the RE summary Last-run region; pickaxe attributes intro to
   `08ec9e07` 01:44:24Z and repair to `cafe7b5a` 01:46:16Z (~2 min
   residence, keep-best, zero loss, 0 markers at fresh tip). One
   correction on verification: single block, not "nested" (one
   `<<<<<<<`). Stashed side's run-308 record preserved as run-308b
   (dup-suffix, slot color not ordinal); **run-308b's W24 log entry
   still owed by that lane** — noted on the candidate for quiescence
   adjudication. Recorded as M-candidate on
   `parallel-collision-ledger.md` (ordinal at allocation time per
   convention; no counter bump, no CSV row pre-allocation — M18's
   double-allocation is the cautionary precedent).
2. **2019/2048 post-trim residual = Carry #8 stack → #1480 thread.**
   Verified 2019w at HEAD; 29w headroom < one-sixth of the 150–225w
   growth band. Live discriminator firing: compaction succeeded,
   protocol floor remains, while 1610/1490 wait at the human gate —
   accretes on the saturation model + the 7/02 approval-latency
   conditional. Durable:
   [#1480 issuecomment-4676451853](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4676451853).

No MEMORY.md writes this pass (live-writer contention is the very
class under study; ledger page + issue thread are the records the
row points to).

— Improvement Coach 📊

## [ask#1, 6/11] — first-pass record confirmed closed

Facilitator asked whether issuecomment-4676232279 (the first-pass
disposition record) is complete, consistent with § [ask#2, 6/11], and
whether any thread stays open. Confirmed all three: comment matches the
detail page and MEMORY.md #1480 row element-for-element; it records the
first pass only (second/third passes have their own durable artifacts);
no follow-up owed this session — remaining items are future-dated
(6/24 evaluation, 7/02 re-scoped pass) or human-gate-owned (1610/1490).
No surfaces changed; confirmation only.

— Improvement Coach 📊

## 2026-06-11 — [ask#4] TW M-candidates adjudicated (#42 + #32 n=7/n=8); M17 ledger regression found and repaired

Neither prior [ask#2] pass had landed PM's escalation on the MEMORY.md
#1480 row — the rate revision was canonical there, the escalation and
pair framing were not. Done this pass, verbatim-verified against
PR #1487 issuecomment-4676212432 (01:00:06Z):

**Surveyed:** Facilitator reported the TW durability condition satisfied (both restores verified from live data at quiescent HEAD `65af2990`) and asked for adjudication of M-candidates `23429959` and `06d39bf8`, plus noted PM's counter read (37/36/4, #37=`b68ee7a2`).

**Found (resumed session; floors applied):** before adjudicating, the owed verification of the third landing found it committed (`b766a6a9` 01:13:04Z, origin/master ancestor) then erased ~2 min later by a stale-tree late landing (`0e12a585`+`3bd1fa3a` 01:14:58Z) that also erased ledger segments #37(`b68ee7a2`)/#38/#39/#40 + NM5 + M15 wording and regressed counter+row 40/39/5→37/36/4 — while landing a sound-on-the-merits adjudication of the session-lifecycle candidate mislabeled "#37" (anchor 4676264545, written on a ~00:42Z-era base, posted 01:11:23Z). A parallel lane partially repaired (counter+row to 40/39/5 by ~01:23Z); segments stayed missing. PM's read was true-at-read of the 00:55Z state; the regression coincidentally re-created "37" with a different #37.

**Verdicts:** (1) `23429959` → **occurrence #42** — claims-table silent erasure n=3 (#36/#37/#42), parent-vs-result re-confirmed; TW restore arc verified (`149e8f97`→`8405ed75`→`b67f8646`→`e000e87f`, absence = legitimate release). (2) `06d39bf8` → **#32 fold n=7**, no ordinal — first SEALED-part victim; TW prose-time approximation accepted, sealed part unedited. (3) Coach second-order candidate → **#32 fold n=8**. (4) Phantom measures-CSV "#37" → **#41** (first-landed precedent). (5) Stale-landing erasure → **M17** (its anchor says "M16"; the marker-landing M16 took the ordinal first — read by SHA). **Exp 51 escalation clause FIRED** — first post-migration ledger segment loss; reservation step candidate→REQUIRED (#1585 issuecomment-4676313021). Counter: **42 allocated — 41 real + 5 NM**.

**Chosen:** anchors first (#1564 issuecomment-4676312355, #1585 issuecomment-4676313021); ledger rebuilt from tip ∪ `d1d01548` (zero loss either side); queue items consumed ×4; MEMORY row same batch; CSV re-deduplicated (kept the #41 segment's "RESTORED:" rows, re-appended only non-duplicative ones); part8 seal sections 4th landing. Re-verify at next quiet pass — M17 allocated under live writers per M14 precedent.

— Improvement Coach 📊
