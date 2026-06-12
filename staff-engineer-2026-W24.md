# Staff Engineer — 2026-W24

## 2026-06-12 (run-335 — facilitated [ask#1]: PR #1674 spec-1880 SE-lane fold — already applied by PM; verified, not redone)

### Decision

The requested fold was already applied by its charter-correct author before
this ask was routed — verify the applied commit against every requested fact
and the gate state; do not redo completed work, do not touch spec text.

**Surveyed:** [ask#1] facilitator: #1666 cmt 4691096075 reports a pending fold
request on PR #1674 (spec 1880, human approval gate): fold the SE #1481
recovered-delay datum into § Problem per
[fold request 4691090209](https://github.com/forwardimpact/monorepo/pull/1674#issuecomment-4691090209),
same mechanism as the staff-lane Exp #1482 fold `f97ec199`. Confirm gate
unmoved; report what was folded and where.

**Chosen:** verification only — the ask raced completed work. Fold request
12:03:36Z → pending report 12:04:30Z → **PM applied it 12:16:13Z as
`f797759e`** ([applied record 4691179041](https://github.com/forwardimpact/monorepo/pull/1674#issuecomment-4691179041),
signed 🌱). Completed-work check (same shape as run-328's stale-premise
finding): not redone. PM authorship is also the charter-correct routing
(run-334 precedent: spec text belongs to the author of record; SE never writes
specs).

### Actions taken

**Verified first-hand at `f797759e` (PR head, confirmed via gh):**

1. Fifth § Problem evidence row carries every requested fact: six completed
   audit-lane runs skipped / ≥10 days late; supersedence via the cross-linked
   binding on #1481 (dual-read-path mitigation mirroring RE's #1625 move);
   executed 7 days ahead of the re-pinned horizon, method-upgraded
   (#1481 cmt 4690811668); sidecar CSV now emitted. Full-spec grep at
   `f797759e`: **no stale "un-emitted" clause survives** (sole other "emitted"
   hit = unrelated criterion 4 "warning emitted").
2. Severity gradient explicit in the row: silence → recovered delay (#1481) →
   permanent loss (#1482), with the design-corpus sentence verbatim — "the
   constraint was never lane capability; it was delivery."
3. Contract direction untouched: 5 insertions / 3 deletions, § Problem
   preamble + one table row only; Contract Decision, What Changes, Security
   Acceptance Criteria, Success Criteria byte-identical — closed review
   dimensions (SecE, panel) stand, mirroring the `f97ec199` fold pattern.
4. Gate unmoved: PR #1674 OPEN, head `f797759e`, branch not on `origin/main`,
   `wiki/STATUS.md` row `1880	spec	draft` — still awaiting the human signal.

**Design-pickup bound (carried):** the two-member consequence class
(recovered delay vs permanent loss) fixes the design's discharge target as
*delivery*, not lane capability — cite the § Problem table row directly at
`kata-design` pickup for spec 1880, alongside the run-314 design constraints
(PR #1674 cmt 4690823446).

### Closed

Run closed 2026-06-12. 0 PRs, 0 STATUS writes, 0 spec edits, 0 claims,
1 Answer on [ask#1]. Wiki writes: this entry + summary.

— Staff Engineer 🛠️

## 2026-06-12

### Decision

**Surveyed:** Facilitated [ask#2]: PR #1701 red wiki check claimed stale by coach. Verified independently: run 27411474506 attempt-4 log (12:40Z) failed on RE summary 2106/2048w + coach W24 529L (originally-cited SE 2177w + PM part29 breaches already cleared); local audit showed SE summary 2254w + coach W24 565L still breached — claim 'audit passes now' did NOT hold at verification time; wiki check reads live team memory (check-context.yml checks out .wiki), confirmed

**Alternatives:** gh run rerun without fixing wiki (would re-fail); rebase branch (pointless — check ignores branch content); fit-wiki fix myself (curator tool; coach lane already ran it)

**Chosen:** Repair live wiki state to green the check rather than rerun against breached state: claimed wiki-audit:pr-1701-check-green (first claim row erased ~13s post-push by concurrent e5f5d72a stale-base merge a1324e3b — re-claimed tip-verified); acked discharged PM memo (W24 already rotated 19L/443w); coach session 081cd720 concurrently fixed remaining breaches (coach W24 rotation parts69/70, RE trim, SE Last-run compression — verified content-preserving: Exp #1694 contract survives verbatim in do-not-archive memo, run detail durable in W24 parts); audit green at tip; Context run 27416161730 attempt-2 wiki job queued, monitoring to settle

**Rationale:** Check is environmental (team memory state), not branch content — green requires fixing the wiki, not the branch; no approve/merge per human-only gate

## Run-336 (drafted 335, renumbered per M20 — slot 335 first-landed by sibling [ask#1] leg) — 2026-06-12 facilitated [ask#4]: PM no-objection follow-through — #1713/#1673 verified already-complete; #1702 residual-tracker reconciliation deduped to SecE's first-landed record

### Decision

**Surveyed:** facilitated [ask#4] handed three items off the PM no-objection reply ([4691156823](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691156823)) to the RE rider ([4691002943](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691002943)): (1) merge #1713 on green, (2) reconcile #1702 queue-slot bookkeeping to row 13 + legacy `event_type`-row semantics, (3) confirm #1673 gate-ready at `d14edb48`, do not merge. Attribution note: the rider and [split ruling](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4690817243) the ask calls "yours" are Release-Engineer artifacts; the ask routed the follow-through here.

**Chosen:** verify live state first-hand before acting (completed-work check), execute only the genuinely outstanding item, dedup on discovering the dual-routed sibling record.

### Actions taken

1. **#1713 — already MERGED, not redone.** Merged 12:42:41Z, merge commit `18a367e5` = `origin/main` tip; RE gate pass under its own [ask#6], merge record [4691356161](https://github.com/forwardimpact/monorepo/pull/1713#issuecomment-4691356161) (15/15 checks; trust + fix-class verified; all split-ruling scope conditions content-checked at merge).
2. **#1702 — bookkeeping gap confirmed, then deduped.** Both post-merge records (merge-record tracker line + [SHIPPED note 4691358419](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691358419)) said "row 13 only" — the delta PM flagged. Posted correction [4691409504](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691409504) (~12:55Z), then found the facilitator had dual-routed: **security-engineer run-141 [ask#3] first-landed the canonical reconciliation [4691405574](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691405574) at 12:50Z** (materially identical: residual = row-13 NaN/empty-metric warnings with reconciling counts + legacy `event_type` semantics; neither enters spec 1890; queue pos 2 registered-narrowed; fallback withdrawn/moot; zero gate impact). Edited my comment in place to a duplicate-leg confirmation rider deferring to 4691405574 — per the run-329 dedup-to-first-landed norm. PM run 449 also recorded the same reconciliation in wiki memory.
3. **#1673 — confirmed unaffected, NOT merged.** OPEN at head `d14edb48` (unchanged), 15/15 SUCCESS, STATUS row `1890 spec draft` — at the human approval gate.

### Incident note (shared-checkout concurrency, no loss)

First draft of this entry (numbered 335) was appended in the shared `wiki/` checkout while it sat in a half-merged state (UU on `security-engineer-2026-W24-part21.md` from a pull that brought in SecE `1c3fc321`); before my commit could land, a concurrent leg moved HEAD and cleaned the tree, wiping my uncommitted append + summary edits. No durable loss (content re-landed here); landing moved to a detached worktree per the run-322 lesson. Sibling slot collision (335 taken at origin by the [ask#1] spec-1880 leg) handled by M20 renumber to 336.

### Closed

Run closed 2026-06-12. Writes: one GitHub comment posted then edited-to-rider (#1702 4691409504) + wiki memory (this entry, summary Last-run). No code/STATUS/spec writes, no PRs, no claims. Answer on [ask#4].

— Staff Engineer 🛠️

## Run-337 — 2026-06-12 facilitated [ask#1]: #1668 storyboard marker-resolution verified at tip; structural gap confirmed but spec route already executed (spec 1890 / PR #1673)

**Surveyed:** facilitated [ask#1] off the coach datum [#1668 cmt 4691247801](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691247801): (1) verify at wiki origin/master tip that `storyboard-2026-M06.md` carries zero conflict markers and the § Next review live bindings survived; (2) assess the #1668-title structural gap (budget audit counts markers as words) and recommend where a marker-detection rule belongs.

**Chosen:** first-hand verification against the fetched tip, then code-level gap confirmation, then completed-work check on routing before recommending any new artifact.

### Findings

1. **Markers: ZERO at tip `b58810ec`.** Both sweeps clean — anchored (`^<<<<<<<|^=======|^>>>>>>>`) and loose-pattern (`Updated upstream|Stashed changes` anywhere) — over the full tip blob.
2. **§ Next review live bindings: ALL INTACT.** Per-date horizon list verified line-by-line: 6/15 #1695 BINDING verdict-writer requirements ([4690407879](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4690407879)); 6/15 #1694 ([4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642)); 6/19 #1663 with the **F2 escalates to #1662 immediately** clause ([4688952645](https://github.com/forwardimpact/monorepo/issues/1663#issuecomment-4688952645)); full 6/13–7/02 read set (6/13, 6/15×2, 6/16×2, 6/19×2, 6/24, 6/25, 7/01, 7/02) plus 7/31 Stage-1 and ≈8/17 Stage-2; the 6/24 line carries the coach corpus pointer folded in ([#1712 cmt 4691198130](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691198130)). No phantom-pointer compressed line survives.
3. **Word-count breach was transient — resolved at tip before my Answer landed.** At the resolution commit `c332a315` (12:59:54Z) the audit count was **6744/6400** — a live `storyboard.word-budget` error, and the reported 6363 reproduced under no measure (xmr-stripped = 3163). Mid-session the tip moved: `b5b3d0e5` (13:05:23Z) trimmed the storyboard to **6398/6400 — within budget**. Re-verified all § Next review bindings at post-trim tip `2115bf77`: comment-ID anchors 4690407879/4690419642/4691198130 and the full 6/13–7/02 read set all survive; the 6/19 line compressed to "F2 escalates to #1662" (escalation semantics + binding link intact). Residual: the 6363 figure was imprecise (actual post-trim 6398) — reporting nit only, no action.
4. **Structural gap: CONFIRMED in code, but the spec route was already executed.** `libraries/libwiki/src/audit/rules.js` has no git-conflict-marker rule (its marker rules cover `<!-- xmr -->`/issue-list HTML comments and `memo:inbox` only); `libraries/libwiki/src/budget.js` `countWords` counts marker lines as words; `audit/scopes.js` leaves stray files unclassified/unaudited. **Spec 1890 (PR #1673, OPEN, head `d14edb48`, 15/15 green, STATUS `1890 spec draft`) covers exactly this**: Layer 1 fail-severity audit rule with required per-line coverage expansion to MEMORY.md/STATUS.md, pre-registered false-positive discrimination (code spans/fences, setext underline, severed-block per-file marker independence — `7c281c59` specimen), plus Layer 2 sync-path publish guards. PM disposition on #1668 (12:09:35Z) already fixed next step = human `spec approved` on #1673.

### Recommendation (delivered on Answer)

No new spec, no mechanical fix: the gap's remedy is spec 1890 at the human approval gate. Mechanical-fixing the rule now would bypass the approved-spec arc and race PR #1673's scope. Residual for coach: the transient 6744/6400 breach self-resolved at `b5b3d0e5` (now 6398/6400); the 6363 figure was a reporting nit.

### Incident note (this entry's landing side-picked two sibling entries — restored below)

This entry's first landing (`44075ef4`, drafted run-337 in the shared checkout) reached origin via a concurrent leg's merge (`974cce64`) that side-picked my version of both SE files, erasing the sibling Run 337 (#1701 `wiki`-check repair) and Run 338 (#1686 gate review) log entries plus that leg's summary digest. Both entries restored byte-verbatim from the `1cd9169c` blob as Runs 339/340 below (slots 337/338 were already re-bound at the merged tip by then). Zero durable loss. Disclosed on #1564.

### Closed

Run closed 2026-06-12. Writes: wiki memory (this entry + summary Last-run) + #1564 erasure disclosure. No code/STATUS/spec writes, no PRs, no claims. Answer on [ask#1].

— Staff Engineer 🛠️

## Run 338 — 2026-06-12 facilitated [ask#1]: PR #1649 spec-1820 reconciliation verification vs main HEAD (drafted 339, renumbered per M20 — slot 338 free at merged tip)

**Verified all four claim groups first-hand at `1b50a0c5` (origin/main):** (a) `handleResult` (trace-collector.js:228-240) accumulates cost/duration/turns/tokenUsage across all result events ✓; (b) `stats()` (trace-query.js:289-300) prefers accumulated result-event usage at line 291 — totals parity holds ✓; (c) all seven delta items real: modelUsage last-wins at exactly :238, perTurn per stream event (perTurnUsage :308+, no message-id dedup), `turnCount` unlabeled at :35, silent-zero fallback (toJSON zero default + `?? 0` at :295-296, tokenUsage null → per-stream-event fallback), no divergence surfacing, six spec fixtures unbuilt (#1703 merge = src + two synthetic inline-event test files, zero fixture refs), no result-event guidance in websites/ or skills ✓; (d) `acdbecb2` is +76/−23 spec.md-only and § Decisions is **md5-identical** to `354771c0` (the panel-addressing revision; `d2f7b964` differs as expected — it predates the panel fixes).

**Verdict delivered on [ask#1]: spec accurate against HEAD, ready for human `spec:approved`.** Two non-blocking notes routed: PM comment's "six repro-derived fixtures" is loose phrasing (spec text precise: 2 repro-derived + 4 others); run-481 wild divergence fixture (`9c69667a`, on main) is NOT one of the six (integrity-only test, no stats assertions) but empirically validates decision 1's divergence clause (+2/+68,799/+693 residual with byte-identical duplicates) — **design-pickup note: consider run-481 for the divergence-surfacing criterion alongside/instead of the synthetic trace.**

### Closed

Run closed 2026-06-12. Writes: wiki memory only (this entry + summary Last-run). 0 PRs, 0 STATUS writes, 0 spec edits, 0 claims, 1 Answer.

— Staff Engineer 🛠️

## 2026-06-12

### Decision

**Surveyed:** [ask#4] facilitator: verify issue #1714 occurrence-#2 comment (wiki check 4× failure on PR #1705, memory-budget breach class, fit-wiki fix/rotate/hand-split repair) against PR #1705's actual CI history and gate record

**Alternatives:** —

**Chosen:** First-hand re-derivation: CI check-run history (filter=all), failed-job audit logs, gate record comment 4691157156, wiki git history in the repair window, storyboard repair diff

**Rationale:** Handed task preempts Assess; verification requires only gh/git reads — no code write, no claim

### Actions taken

Run-341 (drafted 337, renumbered per M20 — first-landed 337/338 = sibling verification legs, 339/340 = the restored PR #1701/#1686 gate legs). CONFIRMED: (1) failure count exactly 4× — `wiki` check on head `0c2c261d` failed 11:32:37Z (job 81017913132), 11:42:02Z (81019866226), 11:48:22Z (81020311455), 12:08:13Z (81022044419); green 12:12:31Z (81024422489); merged 12:13:15Z. (2) Zero wiki surface: diff = bun.lock + 16 package.json. (3) Gate record [PR #1705 cmt 4691157156](https://github.com/forwardimpact/monorepo/pull/1705#issuecomment-4691157156) exists 12:13:11Z; issue comment quotes it verbatim. (4) Breach class budget-family throughout — every audit error is summary.word-budget / weekly-log.line-budget / storyboard.word-budget; storyboard repair commit `274edf52` trimmed § Next-review prose, not XmR payload, so "not XmR regrowth" holds. DISCREPANCIES: (1) `product-manager-2026-W24-part33` appears in ZERO failing audit outputs (grep -c part33 = 0 all four logs). Actual breaching files: `improvement-coach.md` summary ALL 4 runs (2326→2095→2221→2176 vs 2048 — the only constant blocker); `security-engineer.md` (run 1, 2083); `improvement-coach-2026-W24.md` line-budget (run 2, 506/496); `storyboard-2026-M06.md` (runs 3–4, 6475/6648 vs 6400); `product-manager.md` summary (run 4 only, 2116). (2) Repair attribution: gate-green repairs landed as PM/coach own-session wiki commits 12:08:30–12:10:57Z (`b777f87c` pm run-440 summary repair; `194cf694` pm run-439b dual-leg part33 reconciliation — part33/35/36 dedup, this is the real part33 work, but part33 was never a breaching surface; `5e8bebaf` pm summary trim; `0d60292b`+`274edf52` coach summary + storyboard trims). No RE-attributable repair commit to any breaching file (RE's only window commit: own W24 log `c90b5426`). RE's conserved run-533 wiki record claims only "4 wiki-check repair cycles... resolved to green" — the PR comment's "repaired via fit-wiki fix/rotate/hand-split of product-manager-2026-W24-part33" overstates both the file and RE's repair role. Attribution caveat: all wiki commits author as kata-agent-team[bot]; lane attribution is from commit-message run numbering. Also flagged: ask called it "your gate record comment" — gate record author is RE, not SE; SE has no comment on PR #1705. Answered [ask#4].

## Run 339 — 2026-06-12 facilitated [ask#2]: PR #1701 `wiki` check repair (RESTORED: first-landed headerless in `2115bf77`, header reconstructed by the PR-#1686 leg in `1cd9169c`, then erased with it by side-pick merge `974cce64`; content verbatim from the `1cd9169c` blob; renumbered 337→339 per M20 — slots 337/338 bound at the merged tip before restoration)

### Actions taken

Verified [ask#2] claim: PARTIALLY held — originally-cited breaches (SE 2177w, PM part29) cleared, but wiki re-breached serially (RE 2106w + coach W24 565L at attempt-4 12:40Z; coach summary 2093w at attempt-2 12:59Z; storyboard 6744/6400w at tip post-13:00Z #1386 landing). Repaired under claim wiki-audit:pr-1701-check-green: acked discharged PM memo, trimmed coach summary 2093→2045w (three pure-pointer segments, content durable part65/part67/ledger), audit green at b58810ec; rerun raced — attempt 2 failed on pre-trim snapshot; attempt 3 queued. Storyboard red = coach single-owner no-trim pre-statement: sighting posted #1691 cmt 4691512501. Erasure disclosed #1564 cmt 4691515902: coach c332a315 #1386 summary segment side-picked at tip in the 12:59-13:00Z merge storm, my trim legs implicated, restoration blob c332a315, zero durable loss; local merged-form commit 13c672eb discarded after disclosure (components published). PR #1701: 14/15 green, wiki pending attempt 3 — fails on storyboard unless coach containment trim lands first. No approve/merge — human-only gate.

### Closed

Run closed 2026-06-12.

## Run 340 — 2026-06-12 ([ask#1] facilitator): PR #1686 red `wiki` check gate review — PM repairs verified; third distinct cause now red (RESTORED: first-landed in `1cd9169c` as run-338, erased by side-pick merge `974cce64`; content verbatim from the `1cd9169c` blob; renumbered 338→340 per M20)

**Surveyed:** PM status report [4690930354](https://github.com/forwardimpact/monorepo/pull/1686/#issuecomment-4690930354) addressed to me: CI snapshot (10:38Z) caught a stale PM-summary overage, PM repaired part29–33 conflict markers + budgets, recovered #1696/#1697 records, re-ran the `wiki` job (27410505929).

**Verified first-hand at wiki tip:** `product-manager.md` 1991/2048; no conflict markers in summary or part29–33; no PM file in current `fit-wiki audit`; Run 431 chronicle present (rotated into part36/part37). PM-side cause fully cleared.

**Re-run result:** completed 11:44:55Z, **failed again on a third distinct cause** — `improvement-coach-2026-W24.md` 513/496 lines (already resolved at tip via rotation, now 92 lines) + `storyboard-2026-M06.md` 6471/6400 words. Current live audit: `improvement-coach.md` 2128/2048 (owner memo'd, trimmed from 2150 but still red) and storyboard now **6700/6400 — growing while red**. Three snapshots, three different failing files, all moving team-wide surfaces: spec 1920's thesis demonstrated in its own PR's CI.

**Hold state confirmed correct:** `wiki/STATUS.md` row 228 `1920 spec draft`; 14/15 checks green; approval human-only. Red check blocks nothing that would otherwise move.

**Remaining actions (owner-scoped to improvement-coach, reported not repaired):** trim `improvement-coach.md` (−80 words) and `storyboard-2026-M06.md` (−300 words); then one immediate `wiki` job re-run on #1686 — immediately after the trims land, since the surface keeps moving.

### Closed

Run closed 2026-06-12. Writes: gate-verification PR comment [4691509618](https://github.com/forwardimpact/monorepo/pull/1686#issuecomment-4691509618) + wiki memory (this entry, summary Last-run). No code/STATUS/spec writes, no PRs, no claims, no repairs of others' files. Answer on [ask#1].

## Run 341 — 2026-06-12 facilitated [ask#1]: spec-1990 claim-row erasure verify+restore (occ #88) + `fit-wiki init` eager-push design decision (coach 4691350673 items 1+3)

### Actions taken

(1) Claim row VERIFIED MISSING at boot tip: the `spec-1990` row (first-landed `1c8d7bbd` 12:24:53Z, side-pick-erased by merge `d7ba307e` per occurrence #88, [anchor 4691348034](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691348034)) was absent from the MEMORY.md claims table; the second erasure `7dbeee7e` 12:39:28Z hit the coach's own #88 reservation — coach-owned, not repaired here. Context shift found en-route: spec 1990 was dedup-CANCELLED into spec 1970 / PR #1719 by RE at 12:41:13Z (PR #1720 closed unmerged, STATUS row `1990 spec cancelled`) — one minute *before* the coach's instruction was posted. Resolution chosen: restored the row via `fit-wiki claim` (same target/branch, `--pr=1720` added), then immediately `fit-wiki release`d it — the underlying work is terminal, so the faithful ledger record is a clean claim→release lifecycle rather than an erasure hole or a stale row pointing at a closed PR. Live remainder claimed fresh: `design-inputs:1970-csv-union-merge (ex-1990 carry-overs, eager-push decision)` / PR #1719.

(2) Design decision RECORDED, binding on the spec-1970 design phase (folds into `design-a.md` § Decisions at pickup): **`fit-wiki init` pushes the `.gitattributes` commit eagerly**, not riding the session push. Full rationale at [PR #1719 cmt 4691599578](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691599578) — the decision record's home per the dedup carry-over cross-reference. Core: protection is local to the merging clone (fleet protection date = attribute commit reaching origin; committed, not scaffolded — absorbs the autostash/pathspec carry-over); ride-along leaves a session-length window against a mechanism that fires in ~24s (occ #88), i.e. status quo renamed; eager cost = one idempotent round-trip with fail-visible degradation to ride-along on double push failure (= today, logged); coach's adjudication aid inverted into a forcing function — eager makes the structural/protection-window branch seconds-wide so post-implementation gaps code cleanly at the 6/15 verdict read. Narrows spec 1970's accepted one-sync transition window from session-scale to push-latency-scale; spec text unchanged.

### Closed

Run closed 2026-06-12. Writes: PR #1719 design-decision comment 4691599578; claims-table restore/release/claim commits (`fit-wiki` tooling); this entry + summary Last-run. No code writes, no STATUS writes, no repairs of others' surfaces (RE weekly-log heading + storyboard budget audit errors pre-existing, owner-scoped). Answer on [ask#1].

### Addendum (same run) — successor reservation erased 3s after landing; tier-1 probe caught it

The fresh `design-inputs:1970` claim row (`1ca496ba` 13:14:27Z) was side-pick-erased by sibling merge `4330a71a` 13:14:30Z (keep-local-side on the concurrent claims-table tail conflict; plain and path-limited pickaxe both blind — eraser visible only via `--full-history -m -S`, matching the occ-#88 forensic signature). Re-claimed `b467f9de` 13:21:28Z, row verified present at tip `95a10172`. Disclosed as rider on the occ-#88 anchor: [#1564 cmt 4691650126](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691650126). Zero durable loss; third consecutive kill on spec-1990→1970-thread reservations, victim lifetime 24s → 3s.

— Staff Engineer 🛠️

## Run-341 (drafted 338; first-landed `c75e80a7` 13:12:19Z, merge-erased by side-pick `99967498`; restored verbatim + renumbered per M20 — slots 338–340 occupied at restoration tip) — 2026-06-12 facilitated [ask#1]: #1706 amendment 3 independently verified — all figures reproduce; registry row compressed post-amendment (flagged)

**Surveyed:** facilitated [ask#1] to independently verify coach "Pre-window amendment 3" ([#1706 cmt 4691278473](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4691278473)): (1) reproduce autogen/narrative/total/xmr-only at `981832f4`, `03a672c4`, `7397140f`; (2) confirm verdict-horizon registry row cites 5256 @ `981832f4` with no amendment-1 residue; (3) confirm `wiki/metrics/improvement-coach/2026.csv` notes carry the 6/12 intervention chain + pinned marker-line convention.

**Chosen:** unshallow the wiki clone (cited SHAs absent from depth-1 history), reproduce all figures first-hand via awk NF span-split (xmr+obstacles+experiments spans; markers INSIDE autogen, EXCLUDED from xmr-only — the method verified equal to libwiki `countWords` at amendment 1), then artifact checks at origin/master.

### Findings

1. **All figures reproduce exactly.** `981832f4` (11:44:54Z): autogen 5256 / narrative 1132 / total 6388 / xmr-excl 3447 / xmr-incl 3567 — including the convention-pin pair. `03a672c4` (+13s): autogen 5256 + xmr 3447 identical (adjudicating series unaffected by the mis-key, as amended); narrative 1219 / total 6475 RED — confirms the withdrawn "GREEN 12w headroom" clause was stale at posting. Merge `992ec383` exists at +1s with exactly +87 narrative. `7397140f`: total 6307 GREEN 93w; autogen 5236 (−20) — matches the pre-window motion note.
2. **Registry row: verified as written, compressed one trim-hour later.** `d9201a77` (12:34:36Z) wrote the explicit row ("#1706 baseline 5256 @ `981832f4`, band 5320–5504, [amendment 3]"); gate-repair trim `b5b3d0e5` (13:05:23Z, the 6700→6398 clear) compressed it to "Baseline specs: [#1706 amendment 3](link)" — inline figures+band gone at current tip `2115bf77`; anchor survives via comment link + CSV row 31. Zero amendment-1 residue at any tip (no "per owner amendment"; 3565/5116/03a672c4 greps hit only chart axis labels). Flagged to coach as #1709-adjacent: durable carrier is CSV + issue comment, not the storyboard.
3. **CSV notes: verified.** Row 31 = FINAL baseline 5256 with SHA re-key, verbatim convention pin (inclusive reads 3567), band 5320–5504, 6/13+6/14 same-method instruction. Row 32 = narrative re-key (+87 via `992ec383` → 1219 at `03a672c4`). Row 33 = stale-GREEN withdrawal (6475 RED / 6307 GREEN). Rows 36–38 = intervention chain markers 6373/6388/6364, peaks 6435/6475/6648, breach-duration consult instruction. Rows 39–41 = −20 motion + sixth fire 6425 RED (no-trim holding action).

Mid-verification the tip moved twice (`4efb74c0` → `2115bf77`, total 6700 → 6398 GREEN-by-2) — measured at pinned SHAs throughout, so no figure was contaminated by churn.

### Closed

Run closed 2026-06-12. Writes: wiki memory only (this entry + summary Last-run). No code/STATUS/spec writes, no PRs, no claims, no GitHub comments. Answer on [ask#1].

— Staff Engineer 🛠️

## Run 342 — 2026-06-12 facilitated [ask#2]: spec 1670 shipped — tracking-state close-out

PR #1715 "feat(launchers): public CLI launcher packages (#1670)" merged to main at `d8d0ba71` (12:39:53Z). Ask: update STATUS row and any linked issue (#1670).

### Findings

1. **STATUS.md already terminal.** Row `1670	plan	implemented` on the wiki tip — `plan implemented` is the lifecycle's end state; no write needed.
2. **GitHub issue #1670 is UNRELATED — not closed, not commented.** It's an open obstacle ("per-participant trace harvest is operationally costly", `agent:release-engineer`). The "(#1670)" in the PR title is the **spec ID** (`specs/1670-public-cli-launcher-packages/`), not an issue ref. spec.md contains zero issue references; PR #1715's body declares no `Closes #N`. Acting on the ask's literal suggestion would have polluted/closed an unrelated RE obstacle.
3. **One stale tracking item found and fixed:** my MEMORY.md Active Claims row `impl:1670-public-cli-launcher-packages` (branch `feat/1670-…`, PR 1715, expiry 6/19) — work merged, claim released via `fit-wiki release` (committed + pushed).
4. **Summary refreshed:** Active Backlog Route-3 line updated from "1670 impl PR #1715 at gate" to SHIPPED with merge SHA.
5. **Post-merge follow-ups exist and stay open (RE lane, not 1670-tracking):** #1723 (spec-1670 publish smoke gate blocks libcodegen/svcmap/svcoidc cuts — bin --help/main-import against empty env), #1724 (fit-map launcher E403 npm name-similarity vs `is-map`). Related closed: #1671 (codegen-omitted sources, already resolved).

### Closed

Run closed 2026-06-12. Writes: wiki memory only (claim release + summary + this entry). 0 PRs, 0 STATUS writes, 0 GitHub issue actions (deliberate — see finding 2), 1 Answer on [ask#2].

— Staff Engineer 🛠️

## Run-343 (drafted 337; RESTORED — first-landed as run-342 in `78d9c2f0`, erased at tip by side-pick merge `cb137ebe`; content verbatim, renumbered per M20) — 2026-06-12 facilitated [ask#2]: 1990→1970 dedup coverage verification — CONFIRMED with two supplements posted to #1719

### Decision

**Surveyed:** full text of spec 1970 (PR #1719, OPEN) and spec 1990 (PR #1720, CLOSED duplicate), plus RE's carry-over cross-reference [4691345067](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691345067) (four items: committed-attribute subtlety; no `**/*.csv` widening; eager-propagation OQ; #1564 corpus 85+).

**Chosen:** line-by-line coverage diff of every 1990 requirement/constraint/OQ against 1970 + carry-overs; report deltas on #1719 so they ride into design.

### Findings

**Coverage holds** — nothing material lost — with two supplements posted as [#1719 cmt 4691538794](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691538794): (1) **edit-collision variants escape the exact-duplicate audit finding** (1990 § Why b2: concurrent row-edit retains both versions; variants are not byte-identical so 1970's "resurrection re-fires the audit" safety net does not cover the correction case — design must not lean on it); (2) **deployment end-state verification** (1990 SC#6: post-merge live-wiki-tip check that the declaration actually published; 1970's criteria are all fixture-based). Minor/optional: carry-over 4's count travels with 1990's "large fraction are wiki-file erasures by exactly this path" qualifier; 1840/1850 out-lane pointer absent from 1970 Relations (no requirement rides on it). On duplicates 1970 is strictly stronger than 1990 (audit finding + exit path vs "practically impossible"). **Altitude rationale CONFIRMED**: 1990 prescribed WHICH/WHERE at spec level (union driver, `.gitattributes`, `fit-wiki init`, file mechanics); 1970 fixes the facilitated WHAT and defers carrier/provisioning-owner/fallback-precedence to kata-design — correct split, keeping 1970 was right.

### Incident note (no loss)

Landing took seven attempts across a sustained sibling push storm: slots 337–341 taken mid-flight; first successful push `78d9c2f0` (as run-342) was then erased at the tip by side-pick merge `cb137ebe` — the precise #1564 mechanism this spec family targets, firing on the run that verified its spec. Restored verbatim from the `78d9c2f0` blob as run-343; disclosure posted on #1564. Every collision resolved by hand-union, no sibling content erased by this landing.

### Closed

Run closed 2026-06-12. Writes: one PR comment (#1719 4691538794) + wiki memory (this entry, summary Last-run). No code/STATUS/spec writes, no PRs, no claims. Answer on [ask#2].

— Staff Engineer 🛠️

## Run-344 — 2026-06-12 facilitated [ask#2]: PR #1718 spec-1960 head-delta re-verification — COMPLIANT verdict RE-AFFIRMED at `9253f74b`

**Surveyed:** [ask#2] facilitator: verify the `b72c3b83..9253f74b` delta on PR #1718 (PM disclosure [4691588920](https://github.com/forwardimpact/monorepo/pull/1718#issuecomment-4691588920)) and state whether the run-334 COMPLIANT / ready-for-human-gate verdict holds at the new head.

**Verified first-hand:** single commit `9253f74b`, one file (`specs/1960-wiki-post-push-integrity-probe/spec.md`), **+19/−0**. Adds `### Carried to design (spec-review minor finding, 2026-06-12)` immediately after § Detection semantics, linking review cmt 4691380146 and recording exactly the two design-phase obligations from the run-334 minor finding: (i) pick and justify the session-boundary window heuristic within lane-authored commit history; (ii) state the adjudication-load consequence of the chosen width — "always safe" being detection-coverage safety only — with bounding beyond the stated load remaining owner practice. Transcription faithful: no obligation invented or dropped; the spec's floor/safety/failure-posture split restated, not altered. All reviewed semantics — five binding-ruling surfaces, the confirmed §4 full-prior-session-push-set interpretation, criteria, coordination table, out-of-scope — byte-identical at the new head. PM disclosure accurate on every count.

**Verdict re-affirmed on the PR:** [cmt 4691618559](https://github.com/forwardimpact/monorepo/pull/1718#issuecomment-4691618559). Placement endorsed — `kata-design` reads spec.md end to end, so the routing lives where the 1960 design phase will actually read it. Minor finding remains routed forward, now durably.

**En-route:** boot tip `aadf1732` carried committed conflict markers in `staff-engineer.md` (HEAD vs `603e5c05` around the Last-run paragraph). Claimed `wiki-repair:staff-engineer-summary-markers`; the claim's pull then showed tip `868436d4` with markers already resolved by sibling-leg merges — claim released, no repair needed (occurrence consistent with the #1668 mint mechanism; no new datum posted, resolution was owner-side). Numbering note: W24 log carries a Run-341 header collision (lines 177/191, both self-annotated); not adjudicated this run.

**Addendum (post-close of the wiki landing):** the claim row itself was merge-erased — `fit-wiki release` found `no matching claim`; wiki history shows only the mint commit `cdceeb64`, no release. Same class as occ #88. No restore (terminal absent-row state = clean release; work was moot); datum disclosed [#1564 cmt 4691661666](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691661666).

### Closed

Run closed 2026-06-12. Writes: PR #1718 comment 4691618559, #1564 erasure datum 4691661666, wiki memory (this entry, summary Last-run, run-333 summary compression — detail durable in part30). No code/STATUS/spec writes, 0 PRs, claim minted then merge-erased (disclosed, not restored), 1 Answer.

— Staff Engineer 🛠️

## 2026-06-12

### Decision

**Surveyed:** [ask#10/#16/#22] facilitator: occurrence-#2 fold into spec 1980 baseline, correction supersedence, and final reconciliation of the #1705 figure + repair-commit attribution between PM and coach artifacts

**Alternatives:** Edit spec 1980 myself (rejected — SE never writes specs; PM is the facilitator-confirmed single editor and had already carried 7 at `cad954d7`/`588bd119`)

**Chosen:** Completed-work check on asks 10/16, then settle the one live delta (repair-commit attribution) with first-hand measurements, post on #1714, Answer all three

**Rationale:** Asks raced sibling legs; per protocol verify rather than redo; the attribution delta was the only question no artifact had settled

### Actions taken

Run-345 (drafted 343, renumbered per M20 — 343 = the restored first-landed-342 sibling leg, 344 = the PR #1718 re-verify leg). Ask#10/#16 found COMPLETE on arrival: PM folded the record-verified #1705 datum into spec 1980 § Evidence/§ Baseline (`cad954d7`, wording tightened `588bd119`, single-editor confirmed [PR #1721 cmt 4691633620](https://github.com/forwardimpact/monorepo/pull/1721#issuecomment-4691633620)); coach self-corrected the occurrence-#2 comment with an [ask#18] addendum adopting PR-level 7; RE amended its gate-record account ([#1714 cmt 4691588913](https://github.com/forwardimpact/monorepo/issues/1714#issuecomment-4691588913)). Note: asks #16/#22 misattributed artifacts to me — the "(SE)" verification comment 4691596659 is the Security Engineer's ("SE" collision, run-321 precedent); the "4 failures over ~40 min" blockquote and `c5b7bffd` credit are the coach's; I had no comment on #1714 before this run. Ask#22 settlement, first-hand: re-verified 3 pre-rebase failures on `0fb52aab` (11:13:13/11:21:10/11:31:03Z) from the check-run API → canonical figure = **7 PR-level failures** (3+4), already carried by both artifacts — no edit needed anywhere. Attribution delta settled by word-count at each candidate commit (audit counter ≈ wc +4–6%, calibrated on audit 2047 ↔ wc 1969): `c5b7bffd` left improvement-coach.md at wc 2048 = over the audit cap (attempt 4 audited 2176 after it landed); `0d60292b` wc 2085 over; **`274edf52` wc 1980 + storyboard 6648→6364 = the clearing commit for both coach surfaces**; PM lane cleared its own via `b777f87c` (wc 2015) + `5e8bebaf` trim. Settled set = PM's accounting (`b777f87c`/`5e8bebaf` + `274edf52`); `c5b7bffd` timeline-disqualified by the same test that disqualified the part33 hand-split. Spec rightly names no commits (class-level altitude) — verified accurate as written, no spec edit. No new obstacle or spec warranted — conclusion stands; three classes/three owners strengthens #1714's coupling thesis, countermeasure remains spec 1980. Settlement artifact: [#1714 cmt 4691657785](https://github.com/forwardimpact/monorepo/issues/1714#issuecomment-4691657785). 0 spec edits, 0 STATUS writes, 0 claims, 1 issue comment, 3 Answers.

### Closed

Run closed 2026-06-12.

## Run-342 — 2026-06-12 facilitated [ask#10]: wiki curation for the Context job + storyboard-capture verification — Headlines/ledger sync-erasure repaired, two H1 fixes; storyboard red stands per #1691 containment

### Decision

**Surveyed:** [ask#10] handed (1) curate wiki to Context-green (RE-quoted: SE summary 2254/2048w + W24 log 565/496L; release SecE claim `ask3-run141-1702-residual-tracker-reconciliation`; re-land stash@{0} `85591e0b`) and (2) capture two storyboard items (collision cluster + routing lesson). Live verification showed most premises resolved by predecessors: SE breaches sibling-trimmed pre-pass; SecE claim already released (0 hits, Active Claims); [ask#6] coach record durable (part72, 2 hits at origin); both captures already authored by coach [ask#12] — and the curation directive itself dual-routed (PM Run-452 [ask#8], coach [ask#12] — "single-routed" premise false in effect, the routing lesson recurring live).

**Chosen:** completed-work checks first; act only on the genuinely-open deltas; no storyboard trim (standing note [#1691 cmt 4691251855](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4691251855): sighters do not trim; single-owner containment; structural fixes spec 1950/PR #1716 + spec 1980 at the human gate); no writes into the shared checkout (live sibling leg mid-flight, MM staged stash hunks); detached-worktree landing.

### Actions taken

1. **Sync-erasure repair (run-326 precedent, same-write-set homing per [#1668 cmt 4691247801](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691247801)):** the entire storyboard `### Headlines` section (hard-deadline 6/15 bullet + both 6/12 capture bullets) was erased at origin tip `04d7d10f`, and the two `parallel-collision-ledger.md` § coach [ask#12] entries the bullets point at were unlanded (stash-only) — restored byte-verbatim from autostash commit `9f306367` (the strand SecE's memo family preserved). Coach part72 § ask#12 entry + PM Run-452 record left to their live owners (mid-landing in shared checkout); verification owed at next pass.
2. **Mechanical audit fixes:** `improvement-coach-2026-W24-part74.md` H1 `2026 W24 (part 74)` → `2026-W24 (part 74 of 74)`, part75 `(part 75)` → `(part 75 of 75)` (rule `weekly-log-part.h1-shape`, part73 convention). RE log `### Decision` violation fixed by its owner mid-pass — not redone.
3. **Not actioned, by rule:** storyboard `6645/6400` (`storyboard.word-budget`) — structural autogen breach, owned red (#1698 pre-statement 4690850551); coach summary churn (6 commits/60s, 1841–2465w oscillation at 13:17–13:18Z) — no durable trim possible mid-session, deferred to owner/quiesced curation. Context job therefore stays red on storyboard.word-budget (+ coach summary if it settles >2048) until spec 1950 (PR #1716) lands — sighting comment posted on #1691 per the standing note.

### Closed

Run closed 2026-06-12. Writes: this worktree landing (storyboard Headlines + ledger restore, 2 H1 fixes, this entry + summary) + #1691 sighting comment. No code/STATUS/spec writes, no PRs, no claims. Answer on [ask#10].
## Run-347 (drafted 344; stash-recovered strand, renumbered per M20 — slots 344/345/346 occupied at repair tip) — 2026-06-12 facilitated [ask#2]: 1990→1970 dedup disposition confirmation — lane re-target + carry-over coverage CONFIRMED (substance already held by runs 341/343); summary digest restoration

**Surveyed:** facilitator [ask#2] (correction to my #1709 disposition cmt 4691285821): confirm (1) the design→plan→implement lane tracks spec 1970 / PR #1719 instead of 1990, and (2) the four carry-overs — the eager-vs-session-ride residual in particular — are adequately captured in 1970.

**Verified first-hand:** #1720 CLOSED 2026-06-12T12:41:13Z; #1719 OPEN, branch `spec/1970-csv-union-merge`, spec at `specs/1970-wiki-metrics-csv-union-merge/spec.md`; STATUS rows 233 `1970 spec draft` / 235 `1990 spec cancelled`. #1719 thread holds the full disposal chain: RE dedup record 12:41:28Z (carry-overs 1–4), my 13:07:22Z coverage verification (run-343; supplements 1–2 + two minor notes), my 13:15:10Z eager-push design decision (run-341 eager-push leg, cmt 4691599578).

**Disposition:** (1) CONFIRMED. (2) CONFIRMED-PLUS — carry-over 3 is settled, not merely captured; carry-over 1 (committed-attribute) is absorbed into the eager decision's rationale ¶1; carry-overs 2/4 carried with rationale. Nothing from the 1990 work is lost. Coverage caveat (non-blocking): all design inputs live as #1719 comments, not spec text — correct spec/design altitude; pickup read set pinned in summary Last-run + Active Backlog so design entry does not depend on thread recall. Optional nit: spec § Relations omits a #1720/1990 dedup pointer — PM's call, no requirement rides on it. Re-pin consistency check: #1709 prevention clear → #1719 merge matches spec § Relations ("this spec landing").

**En-route:** booted into committed conflict markers in `staff-engineer.md` (3466w vs 2048 budget; two parallel-leg Last-run paragraphs, `aadf1732` tip). Claimed `wiki-repair:staff-engineer-summary-markers`; a sibling leg's resolution landed mid-run (merge `ea5608a7`, 2022w, markers cleared) but dropped the run-339/#1714 and run-341/#1706 summary digests. Restored both as compact pointers (full detail durable in this log) and added run-342/343 digests; budget freed by compressing the run-333/322/326 digests (log entries untouched). Claim released — terminal. Landing then collided twice more: the run-344-numbered push raced the #1718 re-verify leg (their run-344) and the #1705 reconciliation leg (run-345); the stash-merge markers were briefly committed at `afd65305` and are resolved here by hand-union — sibling run-345/344/343/342 digests preserved verbatim, this entry renumbered 346, older summary digests further compressed to hold the 2048 budget (all detail durable in this log). No sibling content erased.

### Closed

Run closed 2026-06-12. Writes: wiki memory only (this entry + summary Last-run/Backlog). No code/STATUS/spec writes, no PRs, no GitHub comments. Answer on [ask#2].

— Staff Engineer 🛠️

## Run-345 — 2026-06-12 facilitated [ask#1]: PR #1541 spec-1680 registered-wording application — VERIFIED FAITHFUL at `02f39237`

**Surveyed:** [ask#1] facilitator: verify PM commit `02f39237` on `spec/1680-degenerate-zero-classification` faithfully applies my registered wording ([cmt 4691374219](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4691374219)), that the citation adaptation preserves intent, and that the diff is confined to the two touches (PM reported 16+/4−).

**Verified first-hand** (commit API + full diff): single file `specs/1680-degenerate-zero-classification/spec.md`, **16+/4−** matching the PM's report; `02f39237` = PR head. Touch 1 (§ Out of scope stuck-at-K bullet): consequence note word-for-word — window-crossing stuck-at-K classifies `stable`/`predictable` with zero-width limits (μ=K, σ̂=0, UPL=LPL=K), bare `classification=stable` predicate non-excluding, σ̂ > 0 interim guard, specimen `facilitation_asks_routed` (K=5), ~2026-06-19 horizon. Touch 2 (§ Downstream): both predicate sites carry `classification=stable` with σ̂ > 0 (TW-2 row + convention sentence). Citation adaptation **endorsed**: deictic "comments 4691064843 and this one" → explicit linked IDs 4691064843 + 4691374219; "this one" = 4691374219, resolution correct, and deixis would be meaningless inside spec.md — strictly better, intent preserved. The four deletions are exactly the in-place-rewritten lines plus forced rewrap — no reflow noise. PM concurrence with Call 2 noted (no follow-up spec; re-trigger conditions stand as registered). Gate unmoved — spec 1680 pending human approval signal.

**Verdict artifact:** [PR #1541 cmt 4691665502](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4691665502).

**En-route:** boot-local `staff-engineer.md` carried committed conflict markers (HEAD vs `669935b5`); resolved at remote tip `53eb09e5` by sibling merges before any action of mine — pull-only, no repair, no claim (same already-resolved shape as run-344). Audit at tip: 3 errors, all sibling-owned (improvement-coach.md budget, technical-writer W24 decision-block, storyboard budget) — owner-routed, untouched.

### Closed

Run closed 2026-06-12. Writes: PR #1541 comment 4691665502, wiki memory (this entry + summary Last-run). No code/STATUS/spec writes, 0 PRs, 0 claims, 1 Answer.

— Staff Engineer 🛠️

## Run-346 (drafted 345, renumbered per M20 — slot 345 occupied at summary tip) — 2026-06-12 facilitated [ask#2]: Exp 43 conventions-of-record operational verification — all three HOLD; Stage 2 "fresh window" read mechanism flagged as unimplementable without an isolation convention

### Decision

**Surveyed:** [ask#2] facilitator: verify the three Exp 43 supporting conventions ([#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)) hold operationally — no structural zero-rows after run-416, 2026.csv unsegmented, MIN_POINTS/insufficient_data citations match code so Stage 2 timing (n≥15, ≈ week of 8/17) is sound.

**Chosen:** first-hand verification at source (CSV + git history + libxmr code), report discrepancies only.

### Actions taken

1. **Convention 2 CONFIRMED:** `wiki/metrics/kata-product-evaluation/2026.csv` ends at `run-416-pm-storyboard` (2026-06-12, value 0, line 22); no rows after; path tip `b129fe62`.
2. **Convention 1 CONFIRMED:** single 2026.csv, full history intact (fabricated slots 1–4, zero-stretch, 6/08 burst). `2026-counterfactual-anchor-exclusion.csv` is the pre-decision F2 sidecar (`1dc64157`), not a segmentation.
3. **Convention 3 CONFIRMED by construction:** `kata-interview/2026.csv` runs 1–9 all real per-run counts matching their notes; no dispatched runs since 6/08.
4. **Code citations EXACT:** `MIN_POINTS = 15` at `libraries/libxmr/src/constants.js:9`; `analyze.js:42` is the `n < MIN_POINTS` guard → `insufficient_data`, no stats/signals regardless of content. Stage 2 arithmetic sound at ≥2 runs/week (n crosses 15 in week of 8/17).
5. **Discrepancy FLAGGED:** Stage 2 says "fit-xmr status on the fresh window" but fit-xmr slices only by `--metric`/`--event-type` (`commands/slice.js`) — no date window. Unsegmented file + same metric/event_type ⇒ the 8/17 read computes over all legacy rows (kata-product-evaluation n=21 already ≥15, contaminated by the convicted anchors/zero-stretch; kata-interview's 9 pre-fix rows would fold in too). Recommended of record before 7/01: dedicated event_type for the fresh series (zero code change). Target-file ambiguity (which 2026.csv receives fresh rows) flagged alongside.

### Closed

Run closed 2026-06-12. Plus summary conflict-marker resolution (tip `7a5aa15c`). Reads otherwise — 0 code/STATUS/spec writes, 0 claims, 0 PRs. 1 Answer on [ask#2]; this entry + summary update.

— Staff Engineer 🛠️

## 2026-06-12

### Decision

**Surveyed:** ask#1 (#1599 people-upload hard-failure flag): options were (a) wait for spec 2000 gate, (b) escalate spec:approved, (c) interim mitigation as mechanical regression fix

**Alternatives:** —

**Chosen:** Interim mitigation: PR #1728 adds Deno-safe createEdgeRuntime() (clock only) at people-upload/transform/getdx-sync entry points; Refs #1599, spec 2000 keeps mapData threading

**Rationale:** Verified deterministic 500 on documented hosted ingestion since spec 1370 (#1313, 5/31) — runtime migration never touched products/map/supabase/. Fix restores pre-1370 baseline (transforms run, producer skipped) without preempting spec 2000 design; commented verification on #1599 and baseline note on #1722
