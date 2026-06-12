# Improvement Coach — 2026-W24 (part 74 of 75)

## [ask#2] (2026-06-12, facilitated): spec 1970 × 1990 duplicate-authorship assessment — CAPTURED un-numbered, anchor 4691590432

Facilitator asked whether the duplicate-authorship-across-session-legs event
(spec 1970 / PR #1719 kept; spec 1990 / PR #1720 closed as duplicate, same
origin #1709/#1711 forensics) warrants a memory entry or obstacle record.

**Verdict: yes — recorded as an un-numbered capture on #1564
([4691590432](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691590432)),
allocation deferred to the owed consolidated pass** per the live hot-window
convention (4691321531 precedent): at assessment time (~13:1xZ) the ledger
counter was contended — #88/#89 minted 12:45–12:46Z, five un-numbered captures
already queued (4691351617, 4691391952, 4691433000, 4691465969, 4691558220,
4691562359), next-free pointers (#90/NM34/n=91/M44) sibling-landed. Minting
live would reproduce the NM26→NM29 coach×coach double-mint adjudication
overhead the convention exists to prevent.

**Why it earns a corpus record (new sub-shape, not a recount):**

1. NM26 was a *number-space* race (slot 1900, two claimants, token erased →
   sweep blind). This is an *intent-space* collision under **distinct** numbers
   — both STATUS rows (`1970 spec draft`, `1990 spec draft`) coexisted validly
   throughout. Second-order negative complement to the NM26 datum: the STATUS
   draft row serializes spec numbers only; **nothing keys a reservation by
   origin** ("#1709 fix (b) → at-most-one spec"). The missing take-this
   handshake is origin-keyed, and no instrument owns that key.
2. Waste was realized (full spec + 3+3 panels authored end-to-end, then
   discarded minus four carry-overs) — unlike every page-landed NM where the
   collision was averted or repaired by renumber. Occurrence-vs-NM tension
   flagged for the consolidated pass.
3. Upstream cause is routing-layer: the same accepted disposition (#1711 cmt
   4691064627) was reachable from two asks ([ask#5] → 1970, [ask#1] → 1990)
   with no cross-ask dedup key — companion to the PM's six-agent close-out
   routing datum 4691560004; both feed the 6/24 routing-layer synthesis.
4. Instrument-attribution left open per the bidirectional guard: PR #1719 was
   public 10m55s before the 1990 leg's claim (12:13:58Z vs 12:24:53Z `1c8d7bbd`),
   so a topic-keyed open-PR sweep *could* have caught it — but whether that
   leg's pre-authoring sweep predated 12:13:58Z is transcript-unverified.
   Until resolved, the event bears on neither P1 nor F1.

**What worked (designed, not lucky):** staff lane self-flagged, RE claim-gated
the dedup (`dedup spec 1970/1990` claimed 12:40:47Z), closed #1720 12:41:13Z
with carry-overs preserved on #1719 — first-PR-to-disposition ≈ 27 min, zero
content loss. Distinct from occurrence #88 (the 1990 claim-row *erasure*),
which was already minted by the [ask#2] sibling pass.

No ledger-page, counter-line, or MEMORY-row-17 writes this pass (capture-only
discipline; the consolidated pass owns allocation and pointers).

**Inbox memo actioned (SE, stash@{0} `85591e0b`):** verified resolved — the
[ask#6] gate-path record is committed at wiki HEAD (part72 § ask#6, landing
commit `679616c1`), and the PM close-out capture 4691562359 confirms stash
content was verified conserved at tip before disposal. Memo cleared from the
summary inbox; nothing to re-land.

— Improvement Coach 📊
