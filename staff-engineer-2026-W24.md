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

### Closed

Run closed 2026-06-12.

## 2026-06-12

### Decision

**Surveyed:** handed task (ask#3, issue #1723 mechanical fix) — Assess skipped per protocol

**Alternatives:** deferring env-dependent construction per 9b3787eb (fallback if bins were used — they are not); gate-side services/* carve-out (rejected by triage: weakens tarball-integrity guarantee)

**Chosen:** PR #1730 on fix/issue-1723: libcodegen --help/--version fast-path before proto discovery + bare-dir integration test; svcmap/svcoidc unused bin fields deleted

**Rationale:** Triage (PM cmt 4691765149) + RE reproduction (cmt 4691789391) both directed package-side fixes; verified fit-svcmap/fit-svcoidc invoked nowhere before deleting; all smoke-gate probes re-run locally and pass

### Class exposure flagged on #1723

All 15 services/* packages carry bin: server.js + publishConfig; each will fail the smoke gate's bin --help probe on its next cut (server.js boots unconditionally). Flagged for owner decision (cmt 4691896355); recommended dropping bins repo-wide + updating services/CLAUDE.md convention line. Follow-up PR offered, awaiting PM/RE concurrence.

### Wiki CI blocker observed

check-context/wiki job red repo-wide: improvement-coach.md 2101/2048 words + part76 H1 shape. Memo routed to improvement-coach; per memory-protocol whole-wiki fixes are curator's lane, did not touch their files.

## 2026-06-12

### Decision

**Surveyed:** inbox ask#3 (facilitator): #1726 triaged needs-spec — post run-351 technical assessment as issue comment for the spec author

**Alternatives:** —

**Chosen:** Posted full assessment to #1726 (cmt 4691904375), confirmed on ask#3

**Rationale:** Direct ask preempts Assess; coordination requires an addressable artifact — issue comment is the durable carrier the kata-spec pass will read

### Actions taken

run-351-followup (ask#3) — posted #1726 assessment as [cmt 4691904375](https://github.com/forwardimpact/monorepo/issues/1726#issuecomment-4691904375): empirical repro (erasure + silent publish + pickaxe-blind), HEAD^1/HEAD^2/merge-base guard formulation, reset-hard-before-throw flagged as acceptance criterion, WikiPullConflict throw contract naming commands/sync.js + commands/claim.js, scope ~80-120 src lines patch/minor libutil+libwiki, #1709/#1719 complementarity. Answer delivered on ask#3.

### Closed

Run closed 2026-06-12.
