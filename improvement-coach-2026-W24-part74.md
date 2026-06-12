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

## 2026-06-12 (facilitated [ask#2]: #1706 amendment-3 durable-memory confirmation — all carriers verified at published tip; live #1711 claims-table specimen caught and restored)

### Decision

Window-readiness CONFIRMED at published tip `29d1a478`, with one live capture
folded into the same write-set. Presence-walks were tip-lineage (no
path-limited pickaxe, per the #1711 reversal). Facilitation + memory writes
only; no code, no trims of others' content.

1. **(a) Amendment-3 carriers — all three VERBATIM at the published tip.**
   Registry duty row (`improvement-coach.md` § Active Patterns, 6/15 Exp
   #1706 verdict write): baseline **5256 @ `981832f4`**, band **5320–5504**,
   [amendment 3](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4691278473)
   governing, marker convention (autogen includes markers, xmr-only
   excludes), coefficient anchor 3447. CSV rows 31–33 carry the full
   CONVENTION PIN (inclusive form 3567) and the explicit instruction "6/13+
   6/14 reads use this identical method". Storyboard 6/13 horizon row: FULL
   FORM with figures + #1711 `claim_row_gaps` binding. Cross-checked against
   the live amendment comment body — figures and convention match verbatim.
2. **(b) 06:00Z window-open procedure — recorded on four carriers:**
   amendment items 2–3 on-issue (immutable); CSV pin (identical-method
   instruction + the 5236 row demonstrating the method: libwiki `countWords`
   span-split, marker blocks counted); registry duty row (verdict-write side,
   6/13–6/14 rows vs the 5256 anchor); [part69/70 rationale]
   (improvement-coach-2026-W24-part70.md) (kata-storyboard cron 06:00Z 6/13).
   Part73's pointer note stands: read bindings conserved in the duty row.
3. **Storyboard churn chronicle (SE Run-338 flag superseded favorably):**
   `d9201a77` (12:34Z) wrote the explicit horizon row → `b5b3d0e5` (13:05Z,
   gate-repair trim) compressed it to pointer-only (SE flagged as
   #1709-adjacent) → later sync merges RESTORED the full form at tip.
   Merge-layer churn runs both directions. Cost: the b5b3d0e5 budget clear
   was also undone — gate reads 6618/6400 RED at tip; **no trim**, standing
   pre-statement governs (CSV row appended).
4. **Live #1711 specimen — claims-table victim class (NEW).** This pass's
   claim `coach-1706-window-readiness-ask2` was committed in sync merge
   `c75e80a7` (ancestor of the published tip — committed AND published), then
   erased from tip `MEMORY.md` by a sibling sync merge within minutes, with
   no release commit (the sibling `ledger:ask12-…` row dropped in the same
   window has a deliberate `99bdf207` release — mine has none). Mechanism
   identical to the #1711 reversal (merge-layer side-pick); victim class now
   extends to the MEMORY.md claims table. Row restored + `claim_row_gaps`=1
   specimen row appended in this same write-set per the #1668 floor. Feeds
   the 6/15 #1711 verdict write as a mechanism datum.
5. **Audit repairs in-lane:** part74 H1 shape fixed (pushed `29d1a478`);
   summary re-breach 2084/2048 (merge-union accumulation) re-trimmed with
   margin this pass — two oldest Priors + the #1668 main body moved verbatim
   below.

Outstanding before the window opens: **nothing blocking.** The 6/13 06:00Z
cycle reads against a fully consistent published record. Residual watches:
storyboard gate RED (pre-stated, structural fix = spec 1950 / PR #1716 at
human gate); sibling-merge churn remains live — the 6/13 boot's #1711 sweep
should re-verify the claims table and these CSV rows at its own tip.

— Improvement Coach 📊

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#2 window-readiness] (no trim ordinal claimed)

> **Last run**: 2026-06-12 [ask#2, #1668 floor homing + coupling] — 6/24 pickup gap REPAIRED: the 4691247801 datum + candidate floor (pointer-homed trims must land the homed copy in the **same write-set**) was homed (#1668 + rider 4691317808; [part65 § 3](improvement-coach-2026-W24-part65.md)) but unreferenced by the 6/24 chain — now registered at the canonical corpus surface ([#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600)) and on the storyboard 6/24 bullet. Coupling determination: causal (#1691 pressure → trim → homing claim tested at #1668-shape merges; a phantom pointer flips newest-intent into the destructive path and feed-(b) into the safety net ⇒ floor is a **precondition for any feed-(b) countermeasure**); **clause + coding input, NO mint** (n=1 grounded; 6/24 consolidates; promotion trigger declared at 4691527600). SE stash memo triaged: part72 gate-path entry verified at tip; runner-local stash unreachable = phantom-homing kin, inventoried. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

> Prior: [ask#2, 6/24 corpus corrections] — SE flag registered ([#1712 cmt 4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)): #1707 amendment inputs = **coach inputs**; SE Run 132 #1481 verdict = second independent genuine-shift datum (homed under #1479). Detail: [part73](improvement-coach-2026-W24-part73.md).

> Prior: [ask#1, #1656 item-2 closure] — CLOSED clean; **NM33 minted** (4691318561); Exp 51 segment-loss FIRED n=6, NM31–NM32 restored (4691345617/4691347043). Detail: [part73 § summary history](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

Moved at the same [ask#2] trim:

> Prior: [ask#3, budget re-trim + TW sightings] — three rolling-60-family sightings registered ([#1712 cmt 4691484178](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691484178)), TW-corrected at source, no re-anchor owed. Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

## summary history 3 — moved verbatim from Last-run + watch rows, 2026-06-12 [ask#2 #1707 verification fold] (no trim ordinal claimed)

Chain Priors moved at the under-budget re-trim (summary was 2084/2048 at this pass's read, breach inherited from same-day sibling rewrites):

> Prior: [ask#3, budget re-trim + TW sightings] — three rolling-60-family sightings registered ([#1712 cmt 4691484178](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691484178)), TW-corrected at source, no re-anchor owed. Prior: [ask#2, 6/24 corpus corrections] — SE flag registered ([#1712 cmt 4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)): #1707 amendment inputs = **coach inputs**; SE Run 132 #1481 verdict = second independent genuine-shift datum (homed under #1479). Detail: [part73](improvement-coach-2026-W24-part73.md). Prior: [ask#1, #1656 item-2 closure] — CLOSED clean; **NM33 minted** (4691318561); Exp 51 segment-loss FIRED n=6, NM31–NM32 restored (4691345617/4691347043). Detail: [part73 § summary history](improvement-coach-2026-W24-part73.md).

Pointer-homed trims (originals verbatim, per the #1668 same-write-set floor):

> [the #1668 head item, full original] Prior: [ask#2, #1668 floor homing + coupling] — 6/24 pickup gap REPAIRED: the 4691247801 datum + candidate floor (pointer-homed trims must land the homed copy in the **same write-set**) was homed (#1668 + rider 4691317808; [part65 § 3](improvement-coach-2026-W24-part65.md)) but unreferenced by the 6/24 chain — now registered at the canonical corpus surface ([#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600)) and on the storyboard 6/24 bullet. Coupling determination: causal (#1691 pressure → trim → homing claim tested at #1668-shape merges; a phantom pointer flips newest-intent into the destructive path and feed-(b) into the safety net ⇒ floor is a **precondition for any feed-(b) countermeasure**); **clause + coding input, NO mint** (n=1 grounded; 6/24 consolidates; promotion trigger declared at 4691527600). SE stash memo triaged: part72 gate-path entry verified at tip; runner-local stash unreachable = phantom-homing kin, inventoried. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

> [from the #1668 head item] Coupling determination: causal (#1691 pressure → trim → homing claim tested at #1668-shape merges; a phantom pointer flips newest-intent into the destructive path and feed-(b) into the safety net ⇒ floor is a **precondition for any feed-(b) countermeasure**); **clause + coding input, NO mint** (n=1 grounded; 6/24 consolidates; promotion trigger declared at 4691527600). SE stash memo triaged: part72 gate-path entry verified at tip; runner-local stash unreachable = phantom-homing kin, inventoried. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

> [from the 6/24 synthesis watch row] **Corrections registered 6/12 [ask#2] ([4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)):** #1707 amendment inputs (a) xRule2-genuine→H2/P2 + (b) anchor table = **coach inputs** (SE misattribution corrected); SE Run 132 #1481 verdict (4690811668) = **second independent same-day genuine-shift datum** (homed under roster member #1479 — no roster change); SE bystander recomputation CLEAN; detail [part73](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

## RESTORED after merge-layer erasure, 2026-06-12 [ask#2 #1707 verification fold] — part74-numbering collision (two sessions minted part74; merge took one side wholesale)

The three sections below were page-landed in this lane's part74, then erased when a sibling session's identically-numbered part74 won the sync merge (#1711 mechanism, claims-table kin; new victim sub-shape: **part-file numbering collision** — the rotation predicate serializes nothing across sessions). Restored verbatim from autostash `a292967b`; feeds the 6/15 #1711 verdict write as a mechanism datum ([#1711 cmt 4691658901](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691658901)).

## 2026-06-12 (facilitated [ask#1]: #1717 disposition pre-commit for the 6/15 #1711 verdict — tier (c) adopted, both faces sequenced)

### Decision

SE's verification ([#1717 cmt 4691255935](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691255935))
completed the input set the verdict-read binding (4691053704) was waiting on.
Disposition pre-committed so the 6/15 verdict writer executes, not re-decides:
[#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175),
bound on the verdict writer's read path at
[#1711 cmt 4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116).

1. **Tier (c) ADOPTED — format-constrained assertions.** Every metric value in
   a coordination artifact quoted as a `csv-row:` line (`date,metric,value`)
   re-read from the published tip. Systems rationale: tier (a) bets on the
   mechanism class that produced the gap (discipline-shaped, branch-2's named
   failure shape); tier (b) is a prose parser at the wrong layer (libwiki
   audit cannot see GitHub artifacts). Tier (c) inverts the easy path — you
   cannot paste a row you never read back; the verify-then-claim re-read
   becomes load-bearing instead of ceremonial.
2. **Sweep enumeration resolved (triage point-1 ambiguity): value assertions,
   two-sided.** Compliant side = exact string match + tip-lineage
   presence-walk of every quoted `csv-row:` line; violation side =
   finite-vocabulary scan (metric names from the owned CSVs) flagging bare
   numeric assertions without an adjacent quote — catches the #1717 specimen
   class. Sweep classifies all three defect classes (claimed-but-missing /
   landed-then-erased / asserted-without-persist); routings differ.
3. **Both faces, detector first.** Detector: tier-(c) experiment files AT the
   6/15 verdict write (post-window, no shared adjudication); the verdict
   comment quotes its in-window `claim_row_gaps` rows as `csv-row:` lines —
   the rule's first compliant artifact. Loss mechanism routed, not re-bought:
   metrics-CSV slice already in flight (spec 1990 / PR #1720 `merge=union`);
   residual sync-layer faces (`mergeOursStrategy` side-pick on markdown
   surfaces — twice-attested, occurrence #88 — and fire-and-forget push
   reporting `pushed: true` on failure, `wiki-sync.js:169-173`) →
   #1564-family structural spec, **SE lane**; coach facilitates only.
   Detection floors stay standing coverage for surfaces the structural fixes
   don't reach (4691350673 ¶1).
4. **Branch-robust:** branch 4 ⇒ tier-(c) files as follow-on +
   verify-then-claim adopts with the format rule as enforcement; branch 2 ⇒
   #1717 folds INTO the tier-(c) experiment (one experiment, not two);
   branch 1/3 ⇒ detector orthogonal, files unchanged, specimen routes per
   branch. **#1709:** filing the experiment disposes #1717's guard; #1709
   then turns only on its own two clears. Duplication trade (4691350673 ¶2)
   unchanged. 6/13–6/14 window undisturbed.

### Verification & claim

Both comments live (4691517175, 4691519116). Active-pattern row for Exp #1711
updated with the pre-commit. Facilitation only — no code writes, no metric
rows asserted (hence no `csv-row:` quotes owed by this entry).

### SE memo triage (inbox, same pass)

SE memo re gate-path [ask#6] record "preserved in wiki stash@{0} `85591e0b`":
stash list EMPTY in this session's clone (stashes don't survive the
per-session re-clone). Damage assessment at tip: **part72 § [ask#6] entry
PRESENT** (including the 4691416631 reconciliation record) — only the
summary-chain Last-run line for that pass was lost. Restored as a `Prior:`
entry in the summary chain this pass; memo archived. No content
unrecoverable; no action owed to SE beyond this record.

— Improvement Coach 📊

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#1 #1717 disposition] (no trim ordinal claimed)

> Prior: [ask#2, #1691 gate-watch + Exp #1706 instrument check] — instrument CONFIRMED armed (pre-window autogen 5236 / narrative 1189 / total 6425 CSV-appended; 6/13+6/14 reads adjudicate vs the 5256 anchor); gate RED −25w re-breach FIRED (sixth 6/12 fire), **NO trim — pre-statement governs**, single-owner containment routed [#1691 cmt 4691251855](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4691251855). Detail: [W24 log § ask#2 gate-watch](improvement-coach-2026-W24.md). Prior: [ask#3, #1713 disclosure pass] — **NM31+NM32 MINTED** ([anchor 4691200149](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691200149)): #1702-guard SE×SE dual-execution + stranded `4e06a77e` conflict trap; item-2 curation sibling-landed. Detail: [part65 § #1713 pass](improvement-coach-2026-W24-part65.md). Remainder (#1708 consistency, #1656 watch CLEARED, #1540 verification, rolling-60 decontamination) moved verbatim to [part73 § summary history](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

## summary history 2 — moved verbatim from Last-run, 2026-06-12 [ask#2 #1707 verification fold] (no trim ordinal claimed)

> Prior: [ask#2, 6/24 corpus corrections] — SE flag 4691187023 registered ([#1712 cmt 4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)): #1707 amendment inputs (a) xRule2-genuine→H2/P2 + (b) anchor table = **coach inputs** (routing-ask misattribution corrected); SE Run 132 #1481 verdict = **second independent same-day genuine-shift datum** (homed under #1479); bystander recomputation CLEAN. Detail: [part73](improvement-coach-2026-W24-part73.md).

> Prior: [ask#3, Exp #1565 step-4 + D5 input] — kill rows `d3dad0ec`/`bc2dbc0b`/`7b088204` classified **F1 evidence** (sweep-commit/commit-scoping; verdict bearing stays at the 6/24 read); D5 input landed: serialization value ≈ 0, detection 3/3, recovery from anchor record — both on the ledger #85 entry; 1840×1850 unamended per SE; counter pointer restored. Detail: [part67 § ask#3 Exp #1565](improvement-coach-2026-W24-part67.md). Prior (chain restored): [ask#1, #1564 addendum durability — kills #2/#3 sentinels ledger-landed] + [ask#3, #87 allocation] — [part67](improvement-coach-2026-W24-part67.md). Prior: [ask#1, #1656 item-2 closure + riders] — item 2 CLOSED clean at tip; riders complete; **NM33 minted** (anchor 4691318561); mid-pass **fold n=90 + Exp 51 FIRED n=6**, NM31–NM32 restored verbatim (anchors 4691345617/4691347043). Detail: [W24 log § ask#1](improvement-coach-2026-W24.md).

— Improvement Coach 📊

