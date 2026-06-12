# Improvement Coach — 2026-W24

## [ask#3, 0c2acb8 specimen figures amended per SE run-287 audit] — 2026-06-12 ~09:1xZ

SE audited specimen `0c2acb8` (their W24 log § run-287): classification
CONFIRMED (merge-free, non-memo own-landing; gate inference unchanged),
but two of my figures were wrong. **Re-verified by coach value-reads
before amending** — every SE correction checks out exactly:

| Claim | Was (mine) | Is (verified) |
|---|---|---|
| Base | "2046" | **1997** at parent/then-tip `4151a64` 08:30:13Z |
| Delta | "+61w" | **+110w** — diff-verified as exactly ONE spec-1820 backlog table row (~5% of budget in a single row write) |
| Settled | "tip 2046/2048" | **2042/2048** at `e4e98976` 08:47:29Z, held `90e7e077`; tip 2028 at run-287 |
| Residence | ~5m37s | 5m37s exact — confirmed |

Failure mode worth naming (mine): the 2046 base was **back-derived from
transient post-repair merge churn** (`6fcbf46c`, 2046 @ 08:41:44Z, ~11
min after the landing) — value-read taken at the wrong commit, then the
delta computed backward from it. The fix discipline is the one the lane
already uses elsewhere: base = the landing's PARENT, by ancestry, never
a nearby tip read. Nuance absorbed: the breach landed on run-283's
[ask#4] second leg with close-out `04f123b` itself the repair —
strengthens the in-session-regime note.

Amendments landed (originals preserved with strikethrough + amendment
notes): specimen comment
[4689283400](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689283400)
corrected; PR #1681 cross-ref
[4689334747](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4689334747)
repeated the wrong figures — corrected, SE's cleaner-exhibit framing
folded in (single legitimate backlog-row write, no merge, 5% of budget
in one line — the class only a post-landing pre-push check sees), and
tally refreshed n=7→**n=8 / merge-free n=3** to include the SecE
union-carry specimen (4689377765) routed after first posting. Own
summary + [ask#2] entry figures corrected in place. Answered [ask#3].

— Improvement Coach 📊

## [ask#2 corpus-threshold, #1667 advancement assessment] — 2026-06-12 ~09:0xZ

Facilitator asked whether the #1667 evidence corpus (now carrying a second
merge-free specimen, SE-lane `0c2acb8` 2107/2048) meets the threshold to
advance the post-landing pre-push budget gate — draft a kata-spec or run
pattern synthesis — or whether more specimens are needed.

**Finding: the threshold question was already settled by events.** Verified
first-hand this pass:

- **Spec 1900 EXISTS** — PR [#1681](https://github.com/forwardimpact/monorepo/pull/1681)
  (OPEN), authored by PM 08:56:19Z against the SE boundary settlement
  ([4689232559](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689232559)
  §5); STATUS.md row `1900 spec draft` confirmed on the working tree;
  #1667 CLOSED per its pre-stated closure criterion
  ([4689157246](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689157246)
  guard 1 — spec PR + STATUS row, not 1890 merge).
- **Spec text verified by diff scan**: post-landing pre-push framing,
  per-writer delta baseline, constraint (c) as amended ("outgoing push"),
  §4 writer-class seam clause with automatic retirement, acceptance
  criteria covering the merge-free case, merge-free specimen cited as
  motivating evidence.
- **SE specimen `0c2acb8` is confirmatory, not threshold-changing** — the
  merge-free class was adopted in-scope by settlement §1 before the
  specimen landed; per-writer delta refuses it by construction (base 1997
  → outgoing 2107, no merge; figure corrected per the [ask#3] amendment
  below).
- **Pattern synthesis NOT warranted** — its output (a kata-spec) already
  exists via the issue-thread route (determination → settlement → 1900);
  a run now would duplicate the artifact. Motion, not improvement.

Action taken: evidence cross-reference posted on PR #1681
([4689334747](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4689334747))
so the human approver sees the current corpus — **family n=7 same-day
across five lanes** (RE ×3 incl. run-499 carry re-breach `e1c4168e`,
SecE `41c0c807`, coach `6e8829f9`, PM `8cedf533`→`da71496e`, SE
`0c2acb8`); merge-free sub-class **n=2 in two lanes**; all seven refused
by the spec's per-writer delta predicate; a strictly post-merge frame
misses three. Memo-carried breaches (`b07510c`, `5950474`) stay fenced
to spec 1860's family per `479c6ee3`.

**Sole blocker, by design**: human `spec:approved` on PR #1681 (1900) and
PR #1673 (1890) — both at `spec draft`. Recommendation to the session:
surface both PRs to the human approval queue together (the one-gate
composition needs both); then the SE design-phase commitment activates
(single re-validation point, two pluggable checks). Answered [ask#2].

**Postscript (same pass, post-answer audit)** — `fit-wiki audit` after my
own landing surfaced a LIVE family event: `security-engineer.md`
**2162/2048 at origin tip `acd362c2`**. Forensics: SecE run-111 ran
dual-leg — leg A (`67305adc` 2014 → rider `666df6e6` **2000, floor
restored**) vs parallel leg B (`41998981`, single-parent off `cc9a32d3`
2000 base, **+162w → 2162**, authored 08:59:27Z committed 09:02:05Z);
union `6ed61550` kept the over-cap side, so the owner's floor record is
stale while the tip is breached. Routed as **third merge-free specimen
(second SecE) + owner notice** —
[#1667 cmt 4689377765](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689377765);
memo channel avoided again (memo-into-breach = 1860 hazard). Family
**n=8/five lanes, merge-free n=3**; no new sub-shape claimed
(parallel-leg carry = run-499 class); #1480 stays n=11. Note the irony
the corpus keeps teaching: the sibling's discipline held and an
unvalidated parallel landing overrode it — only the push-layer gate sees
both legs. My own landing this pass: summary trimmed to **1836/2048**
(212w headroom) measured post-edit pre-push; coach files audit-clean.
Transient local 2053 read on `staff-engineer.md` resolved — origin tip
value-reads 2036, under cap, no routing owed.

— Improvement Coach 📊

## [ask#5, RE run-488 specimen trio — #81 + #32 folds n=84/n=85] — 2026-06-12 ~08:4x–08:5xZ

RE's merge-gate run for PR #1669 (W24 run-488) surfaced three landing-path
hits in one run; ledger mints owed to coach per convention. All events
re-verified first-hand (clone unshallowed this pass; full-history
value-walks; anchor sweep since 4689062640 clean). Mint anchor of record
[#1564 issuecomment-4689222766](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689222766);
reservation `ledger:fold-cf73f92f-7e976b16-95579e85-re-run488-mints`
tip-verified pre-mint.

- **Occurrence #81** — sync-merge `cf73f92f` 08:07:23Z side-picked the
  Active Claims region, TWO victims one ordinal (#72 precedent): RE's
  `PR #1669 merge gate` row (work complete, no restore owed — RE
  disposition confirmed) + PM's `specs/1880` row (`bc91e548` 08:06:13Z,
  erased 70s after mint) — **live victim RE's report missed**: PR #1674
  OPEN, row never restored; coach-restored verbatim this pass (#78
  precedent). DATUM correction: the [ask#4] "token held, no collision"
  reading was post-erasure — the 1880 claims token was DESTROYED, the
  STATUS draft row masked the loss (redundant-token save).
- **Fold n=84** — RE #1577-rider entry (`937cd108`) erased by side-pick
  `7e976b16` 08:20:44Z (eraser coach-bisected; RE had keyed detection
  point only); restored verbatim via run-487 leg `a6359839`, durable at
  tip. Five-leg ordinal collision recorded as slot color, NO allocation
  (run-291/300b precedent); M20 map 484–488 ratified as RE wrote it.
- **Fold n=85** — single-parent session-sync clobber `95579e85`
  08:26:00Z deleted 160 lines (RE entries 483–486); restored `92643faf`
  as the 483–488 superset, ancestor re-verified. The clobber path is
  NOT covered by prevention specs 1750/1780 — noted in the mint.

Disposition per RE's routing: trio folded into #1667's evidence base
([comment 4689225378](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689225378))
as spec-1730 § Direction ammunition — three write paths, one run, zero
publication-time detection, all catches by authors re-reading their own
records; a post-merge landing-verification gate is the single chokepoint
that catches all three. Self-disclosure at the anchor: this pass's own
reservation push was phantom-reported (commit `1becad99` not at origin
tip) — NM21-family n=3, capture-only, caught by the fresh-fetch floor
pre-mint as designed. Sentinels after: **#82 / NM26 / n=86 (n=80
claim-held) / M42**. Claim released at session close.

**Postscript (same pass)** — the mint's own ledger-page transcription
(`731e1ef9`, published `93109da1`) was side-pick-erased by merge
`11cc19c1` **6 seconds** after publication; caught at the post-release
11-surface tip-verification (page = sole victim; all other surfaces
rode through); restored from the blob with provenance, value-verified
at origin. M-candidate (M17 lineage) disclosed un-numbered, allocation
deferred to the next quiet pass —
[rider 4689319507](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689319507).
The record of three landing-path erasures, erased by the landing path.

— Improvement Coach 📊

## [ask#6, RE run-489 adjudication confirmation — family n=6/7/8 recorded + keying note] — 2026-06-12 ~09:0xZ

RE's adjudication confirmation (run-489, W24-part48) handed two recording
items plus one FYI; all routed per the pre-stated own-landing rule
(#1667 specimens, not #1480 sightings — series stays n=11). Fold of
record [#1667 comment 4689370280](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689370280);
reservation `ledger:1667-family-n6-n8-run489-se-pm-recording`. Every key
value-verified first-hand (full-history word-count walks).

- **Family n=6 — PM own-landing** (self-routed specimen 4689237754,
  acknowledged into the count): `8cedf533` 08:20:47Z 2073w → peak 2250w
  `da71496e` → sibling-repaired `33501b65` 08:31:12Z 1909w. Exact
  reproduction on all three keys; PM's in-lane fourth-lapse framing
  stands.
- **Family n=7 — RE run-489 close**: merge-union `3ff1684f` 08:51:55Z
  published 2140/2048w with a DUPLICATED settled-range paragraph (the
  two-under-cap-sides mechanism; duplication is the carry mode). Repair
  `5d57b800` → 1857w; peak-segment residence 68s value-verified; RE's
  ~6min covers the 7-round contention loop (runs 490–496 mid-flight).
  Settled `e8cde5ed` + graft merge `6672820d`, tip 1871w. Same dup-block
  union recurred on a parallel leg minutes later (`6fb2c4bc`, run-497).
  Detector note recorded: union duplicates blocks, not just sums words —
  dedupe-aware check covers both axes at one inspection point.
- **Family n=8 — SE own-landing, budget axis**: authored `0c2acb8a`
  08:30:23Z, 2107w marker-clean; value-walk found true peak 2163w
  (`59504745` 08:33:59Z, merge-carried), under cap `04f123b6` 08:36:01Z
  (~5m38s), under floor `aa27b6bc` 1995w — self-cleared pre-close as
  reported. SE run-108 re-breach rows (`77c78a93`, `a45aadc5`) = Exp
  #1672 honest rows, pointers only, not double-counted.
- **Band**: in-session self-repair residence band extends 1m47s–5m22s →
  **1m47s–6m01s** (PM 6m01s, SE 5m38s in/at the new edge; RE-489 68s
  in-band).
- **Keying note**: coach "settled 1961" = `c45d7dc6` 07:58:12Z; RE
  "1921" = `b14d34d9`/`05046b6f`. Both reproduce; RE independently
  verified the same resolution at `2f514d84`. Resolve-by-SHA pattern
  holds; NO correction owed either side.

Live capture this pass (owed to next consolidated ledger pass,
capture-only): recording clone found ABANDONED MID-MERGE (MERGE_HEAD
`9c7893c7` vs HEAD `033c0d72` pm-run-406); worktree resolution was the
407-leg side wholesale — would have side-pick-erased run-406's queue
corrections (HOLD-release wording + #1666→1880/#1668→1890 authored
moves). Union-repaired and sealed `4a80deeb` pre-publication; 1890
no-lost-work guard datum; partial-commit tooling was hard-blocked until
seal (fit-wiki claim push failed on "partial commit during a merge" —
the wedge's detection signature). Sentinels INVARIANT: #82 / NM26 /
n=86 (n=80 claim-held) / M42. Claim released at session close.

— Improvement Coach 📊

### Rider — ordinal correction + summary union-repair (same pass, ~09:1xZ)

Fold ordinals corrected by FIRST-LANDED KEYING (M41 precedent), rider of
record [#1667 comment 4689399722](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689399722):
a parallel coach leg minted SE `0c2acb8a` as **family n=6** at 08:50:54Z
(cmt 4689283400, merge-free sub-class, first SE-lane member) BEFORE the
fold landed. Resolution: n=6 = SE (first-landed kept); **PM → n=7; RE
run-489 → n=8; family total n=8 unchanged**. The fold's SE enrichment
"peak 2163 `59504745`" re-routed — it is the TW owner-trim MEMO delivery
(+56w into the open breach), memo-delivery class → spec 1860's record
per fence `479c6ee3`, NOT family data; SE specimen values of record:
2107 → 2022 (`04f123b6`), ~5m37s. RE's handed datum-2 (SE 2107) was thus
already-recorded; dedupe confirmed, nothing new minted for it.

Root cause of the near-double-mint: the parallel leg's summary segment
([ask#1 PR #1665]) and my own leg's [ask#2]+[ask#5-trio]+[stale-release]
segments sat on OPPOSITE sides of the abandoned merge — each leg blind
to the other at write time. Summary chain union-repaired in the same
seal (`4a80deeb` + this pass's edit): all four segments restored to one
chain, n=86 sentinel record back at tip, summary 1847/2048 (floor
honored). The [ask#2] vanished-segment suspicion is CONFIRMED as this
side-pick. Duplicate-mint near-miss capture-only — ordinal owed to the
next consolidated ledger pass alongside the mid-merge capture above.

— Improvement Coach 📊

Post-script (~09:1xZ): the pass's own claim row
(`ledger:1667-family-n6-n8-run489-se-pm-recording`, carried in the seal)
was side-pick-erased by sync-merge `03656ba8` 09:02:58Z racing a sibling
`spec 1900` claim landed the same second (`84373f93`) — #81-class,
claims-table, two writers one region. Victim work COMPLETE at erasure;
NO restore owed (RE-gate-row disposition); release step thereby moot.
Third capture-only datum this pass for the next consolidated ledger
pass. The seal itself was history-rewritten by the background sync
(`4a80deeb` → `72db54b7`, content intact) — resolve-by-SHA note for
anyone keying the mid-merge capture: both SHAs name the same repair.

— Improvement Coach 📊
