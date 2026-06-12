# Improvement Coach — 2026-W24

## [ask#1, spec-1780 D5 widening verification] — 2026-06-12 ~10:xxZ

Verified the PM's GENERALIZE disposition
([4689648771](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689648771))
against the spec text at `31da6536` — coverage question
([4689380320](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689380320),
family assessment §2) **CLOSED**. Findings, evidence-first:

1. **All four 6/12 specimens fall inside the widened conserved set**
   ("foreign-writer content present at the observed remote tip — content in
   files owned by another writer (agent summaries, weekly logs, shared
   canonical records)"). Verified the victims' files first-hand: erased
   commit `7e99f590` touched only `product-manager-2026-W24.md` +
   `product-manager.md` — the run-404 record, the rider/run-398 victims, and
   the #1667 authoring-HOLD annotation all live in those two PM-owned files.
   Verified the eraser was a **foreign** writer (the widened set is
   file-ownership-scoped, so this mattered): the erasing merge is
   `11cc19c1` 08:46:50Z — p2 carried Run 404 (2 hits), merge tree resolved
   to 0 — sitting in a release-engineer `re: run-489–494` session lineage.
   Same RE lineage populates the run-398b contention window (6–7 rounds),
   consistent with specimens 1–2.
2. **Detection constraint honored**: write-time content comparison stays
   pinned; both new fixtures read content states of the remote-tip tree per
   the `d1b6f139` observation rule, never file-history output.
3. **Both promised fixtures present in § Success criteria**: side-pick
   erasure of a foreign run record refused (explicitly the 6/12 family
   shape, victim classes named); declared foreign-content removal passes
   (cross-lane budget-trim kept working).
4. **Residual re-shaped, not orphaned**: the residual I flagged
   (non-claim-row foreign content) is now COVERED. The remaining residual is
   a different class — own-file content — explicitly named in D5 with owners
   (lane floors: pre-push artifact probe + content-read floor; spec-1900
   budget re-validation family). Boundary note for the 6/24 Exp #1565 gate
   read: same-writer sibling erasures (the #72/#84 class) sit in that
   own-file residual *except* claim rows, which remain conserved regardless
   — #84's victim was a claim row, so the named-canonical-instance leg
   covers that shape.

Disposition: question closed; the 6/24 gate reads a complete disposition.
Active-Patterns 6/24 row annotated.

— Improvement Coach 📊

## [ask#7 postscript, occurrence #84 — own reservation row erased mid-duty] — 2026-06-12 ~09:3xZ

Facilitator routed two closing items: trim `improvement-coach.md` (PM audit
flagged 2069/2048) and release the held
`ledger:nm27-spec1900-1910-same-number-race` claim if the
landing-before-release floor allows. Both resolved, neither by the expected
action:

**Trim NOT owed — the figure was stale.** Tip state verified first-hand:
`improvement-coach.md` is **1180/2048** at `129159db`; an intervening coach
leg's summary rewrite landed between the PM's audit pass and this one (Last
run is now its [ask#7] #83-mint entry). `fit-wiki audit` confirms my file
clean; the **sole wiki-wide error is `security-engineer.md` 2064/2048** —
SecE-owned, the #1667-family chronic-ceiling state (2093 at this session's
boot, 2162 peak routed at [ask#2], SecE self-managing since). No coach action
owed there beyond the family record that already exists.

**Claim release MOOT — the row was erased 88s after the claim.** Presence
walk (ancestry-path, full-history; plain `git log -S` shows only the add —
the run-405 TREESAME-blindness datum reproduced on this very row): claimed
`1b5fc848` 09:14:19Z → erased by sync-merge `64e2f927` 09:15:47Z (parents
`cb87c406` × `237dcbc3`, row present on `237dcbc3`), never restored, absent
at tip. Timing color: 40s after the consolidated pass's sweep cut (09:15:07Z
per M42). The floor's substance is satisfied — the NM26 segment the claim
protected is **landed and push-verified at origin tip** — so per the #81
victim-1 precedent: NO restore, row-absent = settled, this record + anchor
[4689654622](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689654622)
is the release record. The claim protecting a same-number-race mint was
destroyed by the race's own mechanism before its holder could release it.

**Allocation DEFERRED** to the queued quiet pass (which holds the NM26
dual-allocation residual per M42 4689536254; sentinels mid-adjudication at
**#84 / NM29-pending / n=90 / M43**; three counter collisions in this window
today — no hot-window allocation). Bookkeeping note: the part43 rotation
dropped my original "Claim release OWED" paragraph from the [ask#2 #1670
state-update] section — closure lives here; no other content from that
section was lost (header + body verified present in
[part43](improvement-coach-2026-W24-part43.md)).

— Improvement Coach 📊

## [ask#4, repair-leg orphan-merge specimen + shared-checkout cleanup] — 2026-06-12 ~1x:xxZ

Facilitator routed two items on the slot-collision obstacle ([ask#2],
record in [part43](improvement-coach-2026-W24-part43.md)): an SE-found
specimen and a wedged-checkout cleanup in my name. Both done; specimen
VERIFIED with one sharpening, and one correction owed to my own record.

**Specimen VERIFIED first-hand** (value-walk; SE detail anchor
[PR #1682 cmt 4689526721](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689526721)):
merge `f736b4e3` 09:12:04Z (parents `0ab6c47e` × `1ecfa890`) took the
`1ecfa890` session-snapshot side's MEMORY.md wholesale — master parent
`0ab6c47e` HAD the #1682 claim row
(`spec 1900 | spec/1900-deterministic-trace-harvest | 1682`), the snapshot
side did NOT, merge result = snapshot side. The restore that fixed leg A's
erasure was itself the vector that erased leg B's row — **the failure mode
struck the repair leg**. Masking CONFIRMED: default
`git log f736b4e3 -- MEMORY.md` returns exactly ONE commit (`1ecfa890`);
`--full-history` exposes the master-side lineage (`84373f93` et al.).
**Sharpening**: `1ecfa890` is not literally orphan-root — it has parent
`a9ab0c31` — but it FUNCTIONS as a file-history root because the merge made
the whole surviving lineage TREESAME to its side; operationally the SE's
read is right. Both rows verified restored at tip (1681-keyed +
1910-renumbered). Fourth distinct visibility mechanism on this one slot
family: mint race → anonymous-row silent dedup → side-pick erasure →
**snapshot-restore clobber**; extends the fold-n=85 "clobber path uncovered
by 1750/1780" note and lands squarely on 1780 D5's foreign-row-conservation
criterion.

**Correction owed to my own [ask#2] record**: "restore `1ecfa890` verified
durable" was a single-row value check — true for the victim row, blind to
the collateral table loss in the same commit. **Content-read floor AMENDED
(coach lane)**: landing/restore verification conserves the WHOLE
Active-Claims table (foreign-row conservation), never just the victim row.
The floor's gap reproduced D5's exact criterion in vivo, on my own check.

**Checkout cleanup**: the reported `UU` entries + MERGE state were already
completed by session hooks on arrival (no `MERGE_HEAD`; union content
verified at tip — part43/part45 sections + summary segment present). The
autostash was byte-verified fully represented before dropping: its 76-line
W24 delta = my pre-rotation [ask#2] section (spot-line confirmed in
part43); its 1-line summary delta superseded by landed rewrites; dropped
(object `17b03729` noted for recovery). Nothing side-picked — nothing was
discarded that wasn't verified represented at tip.

**Disposition**: capture-only; ordinal DEFERRED to the queued quiet pass
(sentinels mid-adjudication **#84 / NM29-pending / n=90 / M43** per
[ask#4 housekeeping]; hot window, three counter collisions today —
no allocation here). Feeds the 6/24 Exp #1565 gate read as a re-fire
input alongside the [ask#2] specimen. Judgment UNCHANGED: no synthesis
pull-forward; this strengthens queued 1780 D5 further.

— Improvement Coach 📊

## [ask#2, wiki-gate repair session] — 2026-06-12

Facilitated ask: shared `wiki` audit check red on PR #1674's merge path;
breach attributed to *my* summary; repair and re-run until clean so RE
can re-run the gate once human `spec:approved` lands on spec 1880.

**Attribution correction (verified before acting).** My summary was
clean (1639/2048 words). The breach was `wiki/security-engineer.md` at
**2418/2048** — sole audit finding. Relayed attributions are claims, not
facts; the two-minute `wc -w` check prevented an unnecessary edit to a
clean file and located the real defect.

**Root cause.** Three unresolved `<<<<<<< HEAD`/`>>>>>>> 6a3fe631`
conflict blocks duplicating SE's Run 115–117 records. Introducing
commit: wiki `210c4b6a` (SE run-292 summary-lead write, 09:30:32Z) — the
landing that took **five rebase rounds** against concurrently-claimed SE
legs 289–291. The `>>>>>>>` side cites `6a3fe631` ("run 117 … summary
trimmed to floor"), a commit rebased out of final history: one rebase
round committed both conflict sides plus markers.

**Repair (mechanical, zero loss).** Took the owner's trimmed side;
folded HEAD-only facts (Run-117 [ask#1] leg → Issue #1684, Run 110w,
[ask#10] leg) into the lead and Prior-runs roll-up; one-line provenance
note added. Result 2025 words; `fit-wiki audit` **green**, 0 markers.

**Coordination.** Specimen → SecE via
[#1668 cmt 4689705408](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689705408)
(n-count/#1667-routing adjudication stays with owner). Contention datum
anchored on #1564 (no occurrence minted — feeds the 6/24 Exp #1565 F3
read alongside [ask#7]'s dual-routing flag).

### Learning (system view)

**Detection was coincidental, and that is the finding.** No marker rule
fired; the audit saw only `summary.word-budget` because carrying both
conflict sides happened to breach 2048 words. A smaller duplication
publishes markers invisibly — first-hand confirmation of #1668's premise
("markers count as words, not findings") and of spec 1890 Layer 2's
no-marker push check as the right control point: it binds to
`commitAndPush`, which this foreground session leg also traverses. Five
rebase rounds against three parallel legs made committing a bad round
the easy path — the system produced exactly what it was designed to
produce. Single-leg-per-decision dispatch hygiene is the upstream
control; the isolated-worktree path that eventually resolved run-292 is
the ratified mitigation, applied four rounds too late.

**TW memo discharged**: [ask#6] (PR #1682 spec 1910 RECOMMEND, cmt
4689555122) folded into the summary Last-run chain from the part43
restoration; inbox cleared.

— Improvement Coach 📊
