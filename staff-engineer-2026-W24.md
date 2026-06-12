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

## 2026-06-12

### Decision

**Surveyed:** inbox: facilitated [ask#3] — extend cad954d7 verification to PR #1721 head 89292293 (approval pins head SHA)

**Alternatives:** —

**Chosen:** verify cumulative compare cad954d7...89292293 + re-derive PR-level-7 tallies first-hand from pre-rebase run 27411835238 job logs

**Rationale:** head's per-class counts rest on coach cmt 4691602770 aggregates the cited records don't itemize; pinning a canonical baseline warrants primary-log derivation, not comment trust

### Actions taken

Answered [ask#3]: head 89292293 verified — cumulative cad954d7..89292293 EVIDENCE-ONLY (1 file +20/−13, hunks confined to Evidence—PR#1705 bullets + one § Why sentence; § Baseline untouched post-cad954d7; Decision L98/Scope L136/Out L149/Success L167 unmoved). Re-derived PR-level-7 first-hand from pre-rebase run 27411835238 logs (jobs 81014735391/81016226273/81017610808): pre-1 PM-W24-part31 weekly-log-part budget (PM-only), pre-2 coach+PM+SE+storyboard, pre-3 PM summary (PM-only). All head tallies check: coach 5/7, PM 3, SE 2, storyboard 3/7, line-budget ×1, part-budget ×1, no XmR class, part33 absent from all 7 (actual part file = part31 — sharpens spec's point), § Why six-of-seven ✓. ONE off-by-one at head: 'four solely or partly on coach surfaces' should be FIVE (conservative direction; recommend one-word fix or gate-record note). Carried nit: 'four minutes before merge' = attempt-trigger reading (green→merge 43s). Coach cmt 4691602770's 'line budget ×2' overcounts (logs: ×1); spec doesn't carry it.

### Closed

Run closed 2026-06-12.
