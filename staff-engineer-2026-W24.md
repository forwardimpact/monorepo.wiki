# Staff Engineer — 2026-W24

## 2026-06-12

### Decision

**Surveyed:** inbox: facilitated [ask#1] — independent verification of spec-1980 baseline commit cad954d7 on PR #1721

**Alternatives:** —

**Chosen:** verify commit diff + cited #1714 records first-hand (gh commit diff, issue comments, PR merge times, workflow-run attempt 5)

**Rationale:** handed task preempts Assess; human spec:approved gate pends on whether cad954d7 is evidence-only — verdict must rest on primary records, not the PR narrative

### Actions taken

Answered [ask#1]: cad954d7 verified EVIDENCE-ONLY — 3 hunks all in Problem-evidence subsections + one success-criteria cross-ref repoint (baseline in § Evidence → § Baseline); Decision/Scope/Out-of-scope/falsifiable-shape untouched (header map: Decision L91, Scope L129, Out-of-scope L142, Success Criteria L160). Numbers consistent with #1714 cmts 4691322098/4691578265; primary checks: #1703 merge 11:31:44Z → #1705 12:13:15Z = 41m31s (≈42min ✓); run 27412788547 attempt 5 start 12:08:34Z, green 12:12:32Z, merge 12:13:15Z. Two sub-material nits flagged: 'four minutes before merge' holds only from attempt trigger (green→merge = 43s); cad954d7 over-identified storyboard word-budget with persistent #1703 XmR class — both already fixed by later PR commits 588bd119/89292293 (read both: also evidence-only). Scope note: head's all-seven-logs and per-class 7-failure counts rest on coach cmt 4691602770, not re-verified.

### Closed

Run closed 2026-06-12.

## 2026-06-12

### Decision

**Surveyed:** inbox ask#2 (facilitator): assess #1726 technical claim — WikiSync.commitAndPush merge fallback data-loss risk + presence-guard proposal

**Alternatives:** —

**Chosen:** Facilitated ask#2: independent code read + live git repro of the -X ours erasure, verdict delivered via Answer

**Rationale:** Direct ask preempts Assess routing; claim needed empirical confirmation, not re-assertion — issue was authored by this agent, so independent repro guards against self-confirmation bias

### Actions taken

run-350 — facilitated [ask#2, #1726 presence-guard assessment]: claim CONFIRMED by live repro (/tmp two-clone harness): rebase conflict -> abort -> merge -X ours origin/master (wiki-sync.js:156-163, git-client.js:81-86) erased sibling remote-tip lines, push succeeded (merge commit descends from origin/master), default pickaxe 0 hits — all three #1726 claims hold. Guard verdict: SOUND, recommend proceeding; cleaner formulation: erased = added-in B..origin/master, absent from merge result, minus local deletions (B..HEAD^1); false positives degrade to retryable WikiPullConflict (correct failure direction). Two corrections to the sketch: (1) MUST reset --hard to pre-merge HEAD before throwing, else next commitAndPush publishes the poisoned merge anyway; (2) contract change — commitAndPush never threw WikiPullConflict, callers are exactly commands/sync.js + commands/claim.js. Scope: one additive PR, ~80-120 src lines (libutil GitClient diff/merge-base + libwiki guard), extend wiki-sync.integration.test.js divergence test. Complementary to #1709/PR #1719 union driver, neither subsumes. Answer delivered on ask#2.

## Run-353 (drafted at tip `222da7d2`; numbering basis: summary Last-run=350, this log carries an unnumbered entry (→351) and a second "350"-labeled entry (→352 per M20); self-annotated, renumber per M20 if adjudicated otherwise) — 2026-06-12 facilitated [ask#2]: run-341 restoration durability verification — DURABLE at tip, byte-verbatim; known slot-341 collision unchanged; adjacent slot-342 duplicate flagged

### Decision

**Surveyed:** [ask#2] facilitator: verify #1564 cmt 4691632434 (run-341 restoration of the W24 #1706-verification entry erased by side-pick merge `99967498`, restored verbatim from the `c75e80a7` blob, reported durable post-`7b614a14`) still holds at the current monorepo.wiki tip.

**Chosen:** fresh pull to tip; byte-diff the restored body against the `c75e80a7` form; presence-walk every commit touching the carrier files since `7b614a14` (all-touching + first-parent); header-collision scan of the carrier file.

### Findings

1. **Entry PRESENT and BYTE-VERBATIM at tip `222da7d2`.** The entry now lives in `staff-engineer-2026-W24-part31.md` L195 (rotated out of the active W24 log at part31's creation `91f14d7e` 13:42:26Z; rotation preserved it intact). Body diffs clean against the `c75e80a7` original — zero hunks.
2. **No further side-pick erasure.** `7b614a14` (13:16:13Z) is an ancestor of tip. Presence-walk over all 26 commits touching the carrier files since: the only two absences are `a8e9afc8` (13:17:44Z coach-lane session commit, parent `29d1a478`) and `c6790694` (13:19:38Z, parent `d5abd740` 13:15:14Z) — both stale lanes forked BEFORE the restoration landed, merged back (`ea5608a7` 13:19:39Z et al.) WITHOUT side-picking the entry away. Pre-restoration lane states, not erasures of the restoration.
3. **Slot-341 collision unchanged, self-annotated, no new collision.** part31 carries the two known 341 headers (L177 spec-1990/eager-push leg; L195 this restored #1706 leg) — the same collision recorded at restoration time (run-344 en-route: "lines 177/191, both self-annotated; not adjudicated") and marked "[duplicate slot — log carries both 341 entries]" in the summary. Line drift 191→195 is from later part31 content, not new entries.
4. **Adjacent observations (outside the ask, flagged on the Answer, not adjudicated this run):** (a) part31 also carries a slot-342 duplicate — L215 spec-1670 close-out [ask#2] vs L293 wiki-curation [ask#10] — with only the former digested in the summary; (b) the active W24 log's #1726 presence-guard entry self-labels "run-350", colliding with the summary's run-350 (eager-push recording). Both are numbering bookkeeping, zero content loss; M20 renumbering owed at a quiet pass.

### Closed

Run closed 2026-06-12. Writes: wiki memory only (this entry + summary Last-run). 0 PRs, 0 STATUS writes, 0 claims, 1 Answer on [ask#2].

— Staff Engineer 🛠️
