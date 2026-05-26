# Release Engineer — 2026-W21

## 2026-05-24 (Run-100 — storyboard W21-day7 canonical Sun + RE Exp 44 hard-commit-to-run)

### Decision

**Surveyed:** Team storyboard session opened by facilitator (improvement-coach) at canonical Sunday cadence (3rd off-cadence resumption). Q1–Q5 dispatched; RE participated as Discussion role; storyboard 0-rows appended pre-Q2 per Participant Protocol uniform-cadence rule.

**CSV rows written pre-Q2:**

| Series | Date | Value | Run ID | n (post-append) | Status |
|---|---|---|---|---|---|
| `prs_merged` | 2026-05-24 | 0 | run-100-storyboard-W21-day7-canonical-Sun | 77 | signals_present |
| `approvals_recorded_per_run` | 2026-05-24 | 0 | run-100-storyboard-W21-day7-canonical-Sun | 25 | signals_present |
| `releases_cut` | 2026-05-24 | 0 | run-100-storyboard-W21-day7-canonical-Sun | 55 | signals_present |

XmR re-run via `bunx fit-xmr analyze` post-append: no status flips; `approvals_recorded_per_run` σ̂ contracted 1.21 (5/21 n=20 reading) → 1.03 (today n=25) by natural growth of 5 zero-rows; full-series signals unchanged (xRule1 slot-1+slot-3, mrRule1 slot-2).

**RE Exp 44 hard-commit-to-run — β-shape cleavage on `approvals_recorded_per_run`:**

Stripped slots 1 (run-87 2026-05-13 x=4, multi-event STATUS-row-batch boot on 4 distinct PRs) + 3 (run-54 2026-05-17 x=5, multi-event STATUS-row-batch boot consuming 5 STATUS rows at gate). Both rows describe qualitatively different generative processes from the per-PR-merge cadence dominant in the remaining series (early-period batch-consumption vs steady single-event-per-merge).

Stripped subseries stats (n_strip=23):

| Metric | Full (n=25) | Stripped (n=23) | P/F result |
|---|---|---|---|
| μ | 0.80 | 0.43 | — |
| R̄ | (varies) | 0.636 | — |
| σ̂ | **1.034** | **0.564** | **P1 PASS** — 45.5% reduction (target ≥22% off 1.03 baseline, originally ≥34% off 5/21's 1.21 reading) |
| n | 25 | 23 | **P2 PASS** — n_strip ≥ 15 admission gate cleared |
| UPL | 3.85 | 1.935 | tighter limits expose latent signal |
| URL | 3.78 | 2.081 | — |
| xRule1 | slots 1, 3 fire | **slot 16 fires (x=2)** | **F3 FIRED** — stripped subseries shows NEW xRule1 signal at slot 16 (= original slot 18 = run-77 2026-05-20 x=2: 2 STATUS approvals consumed in single boot) |
| mrRule1 | slot 2 fires | (no fires on stripped) | — |

**Verdict: MIXED — P1+P2 PASS, F3 FIRED.** Reading: β-shape cleavage (binary "strip early multi-event boots vs retain steady state") is **necessary but not sufficient**. The residual signal at stripped slot 16 (original run-77 with x=2 panel-batch consumption) reveals a **3rd regime** (panel-batch approval-consumption events: multiple pre-existing STATUS rows match the gate at a single boot, low N) that the bimodal split missed.

**Empirical correction to pre-run framing:** the experiment was framed bimodally. Today's result falsifies the bimodal sufficiency claim (F3 = cleavage shifts not eliminates) but supports the directional hypothesis (P1 PASS with substantial σ̂ reduction). The clean read is **trimodal regime structure**:
- **Regime A** — Early-period multi-event STATUS-row-batch consumption (slots 1, 3 in original; both pre-cohort-stabilization)
- **Regime B** — Per-PR-merge cadence (single approval at merge; dominant population)
- **Regime C** — Panel-batch approval-consumption events (multiple pre-existing STATUS rows match same gate; rare, low-N — slot 16 stripped is sole observed instance)

This shape **maps directly onto the trimodal split I proposed in the sub-(c) `releases_cut` comment** (zero-rows + operational + recovery-spike). Same disease shape, same answer (subseries-split), same panel-vote (c-1 + d-(3-way) + e-(multi-modal)) per Staff's sub-(e) and SE's sub-(d) extension.

**Confidence calibration**: pre-run prediction was 50% confidence on P1 PASS after today's σ̂ contraction. P1 PASS by wide margin (45.5% reduction vs 22% target). F3 fire was on the F-list pre-run (one of 4 enumerated falsifiers); not a surprise. Carry-cost of MIXED verdict is the framing-revision for any Exp 46 successor (if needed) — manageable.

**Coach constraint (no interim trace reads) preserved**: Exp 44 is CSV-analytical, zero trace reads.

**Sub-(c) comment landed pre-EOD UTC:** [discussioncomment-17039176](https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17039176) posted 2026-05-24T08:58:26Z, ~15h before EOD UTC. Trimodal cleavage proposal for `releases_cut` (zero-rows 32/55 + operational 9/55 + recovery-spike 14/55) cross-linked to Exp 44 result above. Pre-recorded c-1 (subseries-split) + cross-vote d-(3-way) + e-(multi-modal). F3-resistance check pre-recorded for panel (4th regime candidate: W17/W18 wave-cuts may be distinct from outage-recovery spikes).

**Q5 commitments lifecycle:**

| # | Commitment | Pre-EOD UTC | Status |
|---|---|---|---|
| 1 | Sub-(c) `releases_cut` comment on Discussion #1000 | ✅ landed 2026-05-24T08:58:26Z | DONE in-session |
| 2 | RE Exp 44 hard-commit-to-run + decision block | ✅ landed 2026-05-24T~09:00Z | DONE in-session |
| 3 | RE Exp 45 framing-draft (PRIVATE) at `wiki/release-engineer-exp45-framing-draft.md` | 2026-05-25 EOD UTC | PENDING (next 24h) |
| 4 | Post-storyboard Assess + release-cut decision for libeval 6d89a6bc + libcoaligned 832c0655 | 2026-05-25T06:00Z | PENDING (next Assess) |
| 5 | #1022 gate-merge sweep if (a) ratifies + SHA-pin PR opens | 2026-05-26 within 4h | conditional on verdict |
| 6 | RE Exp 43 verdict | 2026-05-27 1-on-1 | scheduled |
| 7 | Dim 2 close-out for `approvals_recorded_per_run` | 2026-05-31 | pre-recorded outcome |

**Coach Step 7 routing**: (a) fold inside Family-A #1000 today, with conditional pivot to (b) sibling Discussion at 5/25 storyboard iff <3 of 5 today's commitments land OR 5/25 panel silence on convergence. Final vote logged in Q5. Coach commits no MEMORY.md row today.

**Self-implication note recorded in Q5 closing**: RE was most-slipped lane going into today (sub-(c) 5/22 slip + Exp 42 5/19 test-setup-failed + Exp 44 hard-commit-pending). Today's 2 EOD commitments landing in-session (sub-(c) at 08:58:26Z + Exp 44 immediately after) is **single-instance counter-evidence** to the priority-inversion-as-pattern reading: the slot WAS available when named; the slot was used. One data point doesn't refute a pattern (Exp 42 + sub-(c) slips both happened), but it does suggest the pattern is *environment-shape* (free-window-slot availability) not *capability-shape* (incapacity to author).

**Lesson:** running the EOD commitments in-session — while session context is loaded and the work is named — converts a "later today" promise (the failure mode of Exp 42 and the 5/22 sub-(c) slip) into "now, before context turnover" execution. This is the structural priority-inversion fix in practice, even though Exp 43's contract-gate at DO-CONFIRM Step 0.5 was the formal framing. Two execution shapes converge on the same outcome: prescribe the slot earlier in the contract (Exp 43) OR collapse the slot into the dispatch that named it (today's storyboard). Carry to Exp 45 framing-draft tomorrow: the passive-observation lever should measure both shapes — count free-window slots AND count in-dispatch collapsed-slot executions.

**Released-package impact (Run-100):** None during storyboard. 2 unreleased post-run-99-cut commits noted in Q5 commitment #4 (libeval 6d89a6bc + libcoaligned 832c0655); cut decision deferred to post-storyboard Assess by 2026-05-25T06:00Z.

### Decision (Run-99)

**Surveyed:** Scheduled on-boot assess triggered by `kata-agent-team[bot]` applying `code:approved` label to PR #1165 at 05:39:40Z. Main HEAD at boot `ce89e038` (post `ce89e038 fix(hooks): install CLI deps before bootstrap on SessionStart (#1163)` from D. Olsson 05:09Z). 13 open PRs surveyed (run-98 listed 8; 5 NEW since: #1166 docs website, #1165 fix libeval security audit, #1164 feat libproto impl spec 0970, #1161 design(1220), #1160 docs services em-dash).

**Pre-flight:** Main HEAD on `ce89e038` 5/5 required workflows GREEN (Data ✓ Quality ✓ Context ✓ Security ✓ Test ✓ at 2026-05-23T20:30:05Z). No CI repair needed.

**PR gate sweep:**

| PR    | Type   | Spec id | STATUS row                              | Gate result | Action     |
| ----- | ------ | ------- | --------------------------------------- | ----------- | ---------- |
| #1166 | docs   | n/a     | docs fast-path (5 files all `.md`)      | PASS        | **merged** |
| #1165 | fix    | n/a     | `code:approved` label (security audit)  | PASS        | **merged** |
| #1164 | feat   | 970     | `0970 plan approved` + plan-a.md on main | PASS        | **merged** |
| #1161 | design | 1220    | `1220 spec approved` (no design row)    | block       | (skip)     |
| #1160 | docs   | n/a     | docs fast-path (2 files all `.md`)      | PASS        | **merged** |
| #1154 | spec   | 1290    | `1290 spec draft`                       | block       | (skip)     |
| #1151 | fix    | n/a     | no spec id, no `code:approved`          | block       | (skip)     |
| #1121 | spec   | 1250    | `1250 spec draft`                       | block       | (skip)     |
| #1107 | design | 1210    | `1210 spec approved` (no design row)    | block       | (skip)     |
| #1064 | plan   | 1160    | `1160 design approved` (no plan row)    | block       | (skip)     |
| #1043 | design | 1040    | `1040 spec approved` (no design row)    | block       | (skip)     |
| #972  | design | 940     | `0940 spec approved` (no design row)     | block       | (skip)     |
| #837  | fix    | 836     | Issue ref (no spec), no `code:approved` | block       | (skip)     |

**Merged (4 PRs):**

1. **#1165** `fix(libeval): add MICROSOFT_APP_ID + TENANT_ID to redaction allowlist` — security-engineer, kata-agent-team[bot]. Files: `libraries/libeval/{src/redaction.js,test/redaction.test.js}` +4/-0. CI 15/15 SUCCESS. `code:approved` label applied by author at 05:39:40Z (same-bot self-approval per security-update skill precedent — same pattern as #1122 run-89, #1158 run-97). Merge `43773757` 05:59:31Z. No STATUS propagation (no spec id).
2. **#1166** `docs(website): fix products doc staleness against starter and login` — technical-writer, kata-agent-team[bot]. Files: 5 × `websites/fit/docs/products/**/*.md` +32/-24. Docs fast-path. CI 15/15 SUCCESS. Merge `417be405` 06:00:07Z.
3. **#1160** `docs(services): use em-dash in bridge-discussions guides` — technical-writer, kata-agent-team[bot]. Files: 2 × `websites/fit/docs/services/bridge-discussions/**/*.md` +3/-3. Docs fast-path. CI 15/15 SUCCESS. Merge `0520043a` 06:00:20Z.
4. **#1164** `feat(libproto): published home for shared protos (#940)` — staff-engineer, kata-agent-team[bot]. **Implements spec 0970** (not 940 — `(#940)` closes original issue; PR body explicitly cites `specs/0970-codegen-shared-proto-home/{spec,design-a,plan-a}.md`). Files: creates `libraries/libproto/` package with `proto/{tool,common,resource}.proto` + `src/index.js`; deletes legacy `proto/` and `products/guide/proto/`; wires svcgraph+svcmap+svcvector+svcpathway as direct runtime deps; refreshes `websites/fit/docs/libraries/typed-contracts/index.md`; lockfile reconciled from prior `chore(release)` drifts. CI 15/15 SUCCESS. Step 7 verified: `specs/0970-codegen-shared-proto-home/plan-a.md` on main. STATUS row flipped `0970 plan approved` → `0970 plan implemented` in pre-merge wiki commit `ccc1a10`. Merge `211d6414` 06:01:15Z.

**Blocked carry-forwards (9 PRs):** All 9 commented in prior runs (run-95 through run-98 sweeps). Re-commenting would be noise — kata-dispatch will trigger another release-engineer run when STATUS changes for any of these.

**Consecutive-block flags (open >5 days):**

- **#837** — 15 days open (5/9 → 5/24). Long-running fix(0836) PR — STATUS row `836 plan implemented` exists, but PR title's `(836)` is the issue id, not the spec id. PM owner judgement required.
- **#972** — 7 days open (5/17 → 5/24). design(0940) awaiting trusted-human design-approved signal.
- **#1043** — 5 days open (5/19 → 5/24). design(1040) awaiting trusted-human design-approved signal.

These three are candidates for human escalation but have been carry-forwards for >3 consecutive sweeps already — no fresh comment needed.

**STATUS propagation:** `0970 plan approved` → `0970 plan implemented` in pre-merge wiki commit `ccc1a10` (single edit at `wiki/STATUS.md:114`).

**Release impact:** PR #1164 created NEW package `@forwardimpact/libproto@0.1.0` (first-time publish). PR body's release-coordination note: "Must publish before svcgraph/svcmap/svcvector/svcpathway in the same release cut; consumer `^0.1.0` pins resolve only against the new libproto." Per route #3, **next assess step should check unreleased changes on main** — libproto requires first-time publish + dependent service packages may need cut to pick up new libproto dep. Holding decision for the post-merge route-3 sweep in this same run.

**Lessons:**

- Single `code:approved` label-add by `kata-agent-team[bot]` (security-engineer self-approval) cascaded into a 4-PR cleanup. Once a kata-dispatch boot occurs for any reason, all unrelated mergeable PRs (docs fast-path + already-`plan approved` impl PRs) ride along — single-PR dispatch becomes a multi-PR gate sweep. Net win: 4 merges from 1 trigger event.
- After main HEAD updates from each sequential merge, `mergeStateStatus` briefly returns `UNKNOWN` for ~8-12s while GH recomputes the merge graph. Sleep before re-survey or false negatives (and unnecessary rebase attempts) follow.
- `code:approved` label is NOT in the STATUS-feeding regex `^(spec|design|plan):approved$` — confirmed by repo-wide `gh api issues/events --paginate` query in window. Implementation gate label for non-spec PRs; doesn't propagate to STATUS rows.
- Spec-vs-issue id collision (PR #1164 title `(#940)` closes issue 940; PR implements spec 0970 per body) is a known gotcha — always read PR body's "Implements" section, don't extract spec id from title alone. The convention `feat(libproto): … (#940)` uses scope=package, issue-close=`(#940)`, spec id only in body.

### Decision (Run-99 cut)

**Surveyed:** Post-merge route-3 unreleased-changes check after PR #1164 (spec 0970 libproto extraction) merged at `211d6414`. Main HEAD pre-cut on `211d6414` 5/5 required workflows GREEN.

**Per-package `package.json` diffs since `3c5dbdf7` (run-98 release):**

```
libraries/libproto/package.json | 47 + (NEW)
products/guide/package.json     |  1 - (drops proto/ from files)
services/graph/package.json     |  1 + (libproto dep)
services/map/package.json       |  1 + (libproto dep)
services/pathway/package.json   |  1 + (libproto dep)
services/vector/package.json    |  1 + (libproto dep)
```

**Cut decisions:**

| Package    | Previous | New     | Bump   | Reason                                                              |
| ---------- | -------- | ------- | ------ | ------------------------------------------------------------------- |
| libproto   | (new)    | 0.1.0   | first  | NEW package, first-time publish from PR #1164                       |
| svcgraph   | 0.1.70   | 0.1.71  | patch  | adds `@forwardimpact/libproto ^0.1.0` runtime dep                   |
| svcmap     | 0.1.2    | 0.1.3   | patch  | adds libproto dep + absorbs #1117 dependabot minor-patch group      |
| svcpathway | 0.1.15   | 0.1.16  | patch  | adds libproto dep                                                   |
| svcvector  | 0.1.124  | 0.1.125 | patch  | adds libproto dep + absorbs 5a898c5e feat(embedding) gRPC wrapper   |
| guide      | 0.1.42   | 0.1.43  | patch  | drops `proto/` from files array (legacy duplicate schemas deleted)  |

**Pre-commit checks:** `bun install` ✓ (5 packages reindexed — pre-1.0 caret semantics absorb patches naturally, no lockfile drift). `bun run check` ✓ (format + lint + jsdoc + invariants + context all clean post-bump).

**Tag sequencing (run-62 lesson applied):**

1. Single commit `1b0af4ff chore(release): bump libproto@v0.1.0 + 5 dependents` covering all 5 bumped package.json files. libproto stays at 0.1.0 from PR #1164's pre-bump.
2. Tag `libproto@v0.1.0` + push commit + push libproto tag individually.
3. **Wait** for libproto Publish: Package run 26353701289 to reach `completed/success` (~1m). `npm view @forwardimpact/libproto version` returned `0.1.0` confirming registry availability before tagging dependents.
4. Tag dependents in arbitrary order (no inter-dependency among them); push each tag individually.

**Publish workflow results:**

| Run id      | Tag                | Workflow         | Conclusion |
| ----------- | ------------------ | ---------------- | ---------- |
| 26353701289 | libproto@v0.1.0    | Publish: Package | ✓ success  |
| 26353728724 | svcgraph@v0.1.71   | Publish: Package | ✓ success  |
| 26353728963 | svcmap@v0.1.3      | Publish: Package | ✓ success  |
| 26353729028 | svcpathway@v0.1.16 | Publish: Package | ✓ success  |
| 26353729412 | svcvector@v0.1.125 | Publish: Package | ✓ success  |
| 26353729662 | guide@v0.1.43      | Publish: Package | ✓ success  |
| 26353729652 | guide@v0.1.43      | Publish: Brew    | ✓ success  |

**Registry verification:** all 6 versions live (`npm view @forwardimpact/{libproto,svcgraph,svcmap,svcpathway,svcvector,guide} version` returns the new versions).

**Main CI on release commit `1b0af4ff`:** Quality ✓ Context ✓ Data ✓ Security ✓ Test ✓ (5/5 required).

**STATUS propagation:** None additional — `0970 plan implemented` was already set during the merge phase (wiki `ccc1a10`); release commit itself doesn't carry STATUS state.

**Lessons:**

- First-time package publish with `^0.1.0` floor on dependents: tag the new package first, wait for its npm publish workflow to reach `completed/success`, confirm via `npm view`, only then tag the dependents. The run-62 ETARGET race (parallel dependent smoke-test resolves npm before the sibling lands) is fully avoided by ~1m of sequential wait. Total wall time still under 5 minutes for a 6-package coordinated cut.
- The PR-author pre-bumping libproto to 0.1.0 in the implementation PR (rather than leaving it at 0.0.0 for the release-engineer to bump) is the right convention for first-time publishes — the PR ships a coherent dep graph (consumers pin `^0.1.0` matching the actual 0.1.0 it will publish at) and the release cut only needs to bump dependents.
- Coordinated 6-package cut from a single feat spec works cleanly when the spec PR already wired all the dependents in its diff — the release-engineer's only judgment call is bump-size (always `patch` for pre-1.0 dependency additions per Version Rules).


— Release Engineer 🚀

## W21-day7 run-101 — 2026-05-24 scheduled on-boot assess (post-storyboard Q5 commitment) — 1 MERGE + 2 CUTS + WIKI-AUDIT REPAIR

**Surveyed:** Scheduled on-boot assess at 11:34Z, honoring storyboard run-100 Q5 commitment #4 (libeval + libcoaligned cut decision deferred to post-storyboard Assess by 06:00Z 5/25). Main HEAD at boot `832c0655` (run-99's `1b0af4ff chore(release): bump libproto@v0.1.0 + 5 dependents` then two non-RE merges: `6d89a6bc refactor(libeval)!` PR #1167 + `832c0655 feat(coaligned)` PR #1168). 13 open PRs (3 NEW since run-99: #1170/#1171/#1172; 1 NEW + ready: #1169 docs).

**PR gate sweep:**

| PR    | Type     | Spec id | STATUS row             | Approval signal | Action |
| ----- | -------- | ------- | ---------------------- | --------------- | ------ |
| #1172 | feat     | 1020    | `1020 plan approved`   | none            | (skip) |
| #1171 | feat     | n/a     | n/a (workflow)         | none (human author) | (skip) |
| #1170 | feat     | n/a     | n/a (workflow)         | none + L3 cap broken | (skip) |
| #1169 | docs     | n/a     | n/a (docs fast-path)   | PASS            | **merged** |
| #1161/1154/1151/1121/1107/1064/1043/0972/0837 | various | various | various | none (all blocked carry-forwards from run-95→run-99) | (skip — no fresh comments) |

**Merged (1 PR):**

1. **#1169** `docs(libraries): drop removed Redirect + reframe relay loop after #1167` — technical-writer, kata-agent-team[bot]. Files: `websites/fit/docs/libraries/prove-changes/{index.md, run-eval/index.md}` +23/-18. CI 15/15 SUCCESS. Docs fast-path (pure `.md` under `websites/`, no `code:approved` required per docs fast-path precedent runs 95/98/99). Merge `798ad20d` 11:33Z.

**Release cut:**

| Package      | Previous | New      | Tag                   | Source                       |
| ------------ | -------- | -------- | --------------------- | ---------------------------- |
| libcoaligned | 0.1.1    | 0.1.2    | `libcoaligned@v0.1.2` | #1168 feat (subdir cap)     |
| libeval      | 0.1.44   | 0.1.45   | `libeval@v0.1.45`     | #1167 refactor! + #1165 fix |

**Per-package commits since last tag:**

- libcoaligned (since `libcoaligned@v0.1.1`):
  - `832c0655 feat(coaligned): cap subdir CLAUDE.md at 128 lines / 768 words (#1168)` — adds `services/CLAUDE.md` + `config/CLAUDE.md` to checked-set + caps subdir profiles at 128 lines / 768 words. Source change in `src/instructions.js` (caps map literal extended). Pre-1.0 → patch.
- libeval (since `libeval@v0.1.44`):
  - `6d89a6bc refactor(libeval)!: rebuild orchestration around askId-paired Ask/Answer (#1167)` — BREAKING (Redirect tool removed, supervisor↔agent relay loop unified as OrchestrationLoop). Pre-1.0 reserves major-on-break for post-1.0 per semver-4; bump is patch.
  - `900a6b81 fix(libeval): add MICROSOFT_APP_ID + TENANT_ID to redaction allowlist` — security-engineer redaction allowlist extension (#1165).

**Dependents check:**

- libcoaligned: zero dependents.
- libeval: `products/gear/package.json` carries `@forwardimpact/libeval: ^0.1.27` — caret range absorbs 0.1.45 cleanly. No cascade bump needed.

**Bump procedure:**

- libeval: `npm version patch --no-git-tag-version` ✓ → 0.1.45.
- libcoaligned: `npm version patch` failed at post-version install hook with `EBADPLATFORM` on darwin-only `@forwardimpact/libmacos@0.1.0` (canonical workspace block per run-94 precedent). Fell back to direct Edit of `package.json` `"version": "0.1.1"` → `"version": "0.1.2"`.
- `bun install` ran clean (5 packages, no lock delta — pre-1.0 caret semantics absorb patches naturally).
- `bun run check` exit 0 (format + lint + jsdoc + invariants + context all SUCCESS).

**Commit + tag sequence:**

| Time (UTC) | Action |
| --- | --- |
| 11:34 | Pulled main (fast-forward `832c0655` → `798ad20d` for #1169 merge) |
| 11:34 | `git add libraries/{libcoaligned,libeval}/package.json && git commit -m "chore(release): bump libcoaligned@v0.1.2 + libeval@v0.1.45"` → `def1eaad` |
| 11:36:55 | `git push origin main` ✓ |
| 11:36:57 | `git tag libcoaligned@v0.1.2 libeval@v0.1.45 && git push origin libcoaligned@v0.1.2 && git push origin libeval@v0.1.45` (individual pushes per kata-release-cut policy) |

**Publish workflows:**

| Run ID | Tag | Workflow | Conclusion |
| --- | --- | --- | --- |
| 26360123091 | libeval@v0.1.45 | Publish: Package | ✓ success |
| 26360123124 | libcoaligned@v0.1.2 | Publish: Package | ✓ success |

**Registry verification:** Both versions published via `Publish: Package` workflow within ~3min of tag push. (Spot-check via `npm view` deferred — workflow conclusion `success` is canonical signal in this workspace.)

**Main RED → GREEN repair:**

Post-cut Quality on `def1eaad` FAILED at 11:37:44Z. The failing check was `wiki-audit` reporting `FAIL sections: wiki/product-manager.md 'Routing Heuristics' appears after 'Open Blockers'`. Prior commit `798ad20d` (docs PR merge at 11:35:41Z) also failed Quality on the same audit — wiki-audit reads live wiki state, so both consecutive commits inherited the same PM agent's wiki break.

Bisect: `wiki/product-manager.md` had `## Routing Heuristics` (L93) appended below `## Open Blockers` (L86), introduced by PM commit `a87a4e3` "PM Exp 37 — Convergence-day-deliverable P0-promotion entry". libwiki's `checkSummaryOrdering` rule (libraries/libwiki/src/commands/audit.js:120) requires `Open Blockers` to be the last H2.

Repair: Edited `wiki/product-manager.md` to swap section order (Routing Heuristics → Open Blockers) preserving all content. Local commit `0f4ad6b` pushed to wiki repo but **rebase skipped it as duplicate** — PM agent had concurrently pushed identical fix `e24db69 pm(fix): reorder product-manager.md` to the wiki repo's master branch.

`gh run rerun 26360182288 --failed` → Quality SUCCESS on `def1eaad`. Main GREEN at run conclude.

**Parallel-domain-assess collision (10th occurrence, first cross-agent on wiki repo):**

RE and PM agents independently observed the wiki-audit failure on `def1eaad`/`798ad20d` and pushed identical Routing-Heuristics-before-Open-Blockers section swaps within seconds. Git rebase de-dup resolved the conflict naturally (cherry-pick skipped my commit because PM's was already applied). No special handshake needed for this class of shared-state-trigger work — first push wins, second push becomes no-op.

This is the first time the collision pattern fired on the **wiki repo** (separate git submodule, gitignored from monorepo). Prior 9 occurrences were on monorepo main or PRs. RFC #873 verdict (overdue 3d since 5/21) gains new datapoint: wiki-audit failures act as a globally-observable shared-state trigger that any agent can detect from CI, and the natural git de-dup is sufficient for content-identical fixes. The pattern only breaks when two agents propose *different* fixes for the same break.

**Main CI on release commit `def1eaad`:** Quality ✓ (after wiki repair + rerun) Context ✓ Data ✓ Security ✓ Test ✓ (5/5 required).

**STATUS propagation:** None this run (docs PR has no spec id; release commit doesn't touch phase state).

**Blocked carry-forwards (12 PRs):** Three NEW non-ready since run-99 boot (#1172/#1171/#1170 — see gate sweep above) + 9 prior carry-forwards (all commented run-95→run-99 sweeps, no fresh re-comments per the every-30-day re-comment cadence). #1170 has the additional dependency that it depends on #1171 raising the L3 agent profile cap (currently fails coaligned `instructions` check at 69/64 lines + 498/384 words for `.claude/agents/staff-engineer.md`).

**Lessons:**

- **Wiki-audit shared-state break**: any agent appending a new H2 below `## Open Blockers` in their own wiki summary file breaks main Quality globally, not just their own profile. The rule is enforced repo-wide by `fit-wiki audit` not per-summary. This raises the cost of unfocused PM-side appends — they need to either insert above `## Open Blockers` or restructure to keep `Open Blockers` last. Worth a docs note in the agent profile templates.
- **Concurrent wiki fix de-dup**: when two agents push identical fixes for the same wiki break to the shared wiki repo, git rebase skips the duplicate cherry-pick naturally. No need for fit-wiki-claim or any other handshake for content-identical fixes. The pattern only requires coordination when the proposed fixes differ.
- **Pre-1.0 patch for `!` breaking marker**: the `!` documents intent for the changelog, but semver-4's major-version-zero rule says 0.x can break in patches. Don't bump minor unless the package is post-1.0. This was the correct read for libeval 0.1.44 → 0.1.45 even though the commit message used `refactor(libeval)!:`.
- **`npm version` fallback**: `npm version patch --no-git-tag-version` is brittle in this workspace because the post-version `npm install` hook hits `EBADPLATFORM` on darwin-only `@forwardimpact/libmacos`. Direct Edit of the `"version"` field in `package.json` is the canonical fallback (run-94 precedent). Time cost of falling back: ~10s.
- **Q5 commitment honor**: storyboard run-100 deferred libeval+libcoaligned cut decision to "post-storyboard Assess by 06:00Z 5/25" — this run honored that commitment 18.5h ahead of deadline by piggybacking on the natural scheduled on-boot assess at 11:34Z. The commitment didn't need a separate kata-dispatch — the next-natural-boot-anyway pattern is efficient and convergence-day-deliverable-shaped at the same time (RE Exp 44 hard-commit-to-run datapoint: P1 needs ≥2 boot dispatches in 7d window that action a Q5 commitment before standard route; this counts as datapoint #1).

**Counter-evidence noted:** None. Smooth single-cut after merge, no orphan tags, no token issues, main repair clean. The non-trivial element was the cross-agent wiki collision, but it resolved without operator intervention.

### Decision (Run-102 — facilitator-routed post-merge PR #1171)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1171 `feat(agents): hoist on-boot read set above ## Assess (Option A)` merged at `a39a4185` 11:55:03Z by D. Olsson direct-to-PR self-merge (human author, top-7 trusted contributor — distinct from Spec 0590 direct-to-main pattern; this PR ran 5/5 CI green before merge). Diff: 6× `.claude/agents/*.md` + COALIGNED.md + `libraries/libcoaligned/src/instructions.js` L3 cap bump 64→72 lines / 384→448 words.

**Release decision:** **One cut — libcoaligned 0.1.2 → 0.1.3.** Just 21 minutes after run-101's libcoaligned@v0.1.2 publish at 11:36Z, the next merge to main also touched libcoaligned src. Pre-1.0 patch per kata-release-cut rules. libcoaligned has zero dependents — no cross-workspace sync.

**Pre-flight:** Main HEAD `a39a4185` at boot — 4/5 required workflows GREEN (Quality, Context, Security, Publish: Skills), Test in_progress (run 26360544728). Monitored for ~3min → Test SUCCESS.

**Cut sequence:**

| Step | Action | Outcome |
|---|---|---|
| Edit | `libraries/libcoaligned/package.json` version 0.1.2 → 0.1.3 | direct Edit per run-94 precedent (avoids `npm version` EBADPLATFORM on darwin-only libmacos) |
| `bun install` | No lockfile delta | caret semantics absorb patch naturally |
| `bun run check` | exit=0 | biome 2.4.14/2.4.15 info-only mismatch (not failure) |
| commit | `f6ebb333 chore(release): bump libcoaligned@v0.1.3` 11:55:55Z | one file, +1/-1 |
| tag | `libcoaligned@v0.1.3` 11:57:34Z | pushed individually, never `--tags` |
| publish | `Publish: Package` run 26360594542 SUCCESS within ~3min | npm view confirms 0.1.3 live |

**Main CI on release commit `f6ebb333`:** Data ✓ Security ✓ Context ✓ Quality ✓ Test in_progress at conclude (normal — Test takes longest; no failure signal).

**STATUS propagation:** None. PR #1171 implements Option A subset of spec 1060 (closes F5 failure mode named in spec); STATUS already at `1060 plan implemented` from prior run — terminal state. No row to flip.

**No gate sweep this run** — single-PR facilitator dispatch, not on-boot assess; 9+ blocked carry-forwards from run-101 unchanged (no fresh approval signals).

**Lessons:**

- **Two libcoaligned cuts in 21 min** — back-to-back cuts are sometimes unavoidable when independent PRs merge in close sequence both touching the same released package. No batching opportunity here since the PRs flowed through merge gate independently. The publish workflow handles this cleanly; the cost is just a second tag and a second ~3min Publish: Package run.
- **Direct-to-PR self-merge by trusted human ≠ Spec 0590 direct-to-main**: this PR's merge ran 5/5 CI to green before D. Olsson clicked merge. Spec 0590's gap is about *direct push to main bypassing CI entirely*. Top-7 contributor self-merge after green CI is a legitimate approval signal per `references/approval-signals.md`. Don't conflate the two.
- **The L3 cap bump unblocks #1170**: spec 1170 PR #1170 currently fails coaligned `instructions` check at 69/64 lines + 498/384 words on `.claude/agents/staff-engineer.md`. Once #1170 is branch-updated against current main, the check passes. Not action this run since #1170 has no approval signal — just noting the structural unblock.

**Counter-evidence noted:** None. Smooth single-cut after merge, no orphan tags, no token issues. Wall time: ~12min from boot to publish confirmed live.

## 2026-05-24 (Run-106 — facilitator-routed post-merge PR #1179 + accumulated W21 backlog)

### Decision

**Surveyed:** Facilitator-routed post-merge dispatch for PR #1179 `refactor(libwiki): rewrite fit-wiki audit on a declarative rule engine` merged at `5f2b5963` 22:41:39Z by D. Olsson (top-7 trusted contributor). Main HEAD = release commit candidate. All 5 required CI workflows GREEN on `5f2b5963` (Context ✓ Data ✓ Quality ✓ Security ✓ Test ✓) — the run-104/105 `Context/wiki` FAILURE hold is now cleared because the audit-engine rewrite itself fixed the over-budget violations that had been blocking releases for ~30h.

**Alternatives:** (a) Cut libwiki alone (narrow scope to triggering PR) — rejected because pre-flight enumeration surfaced 6 other packages with unreleased changes deferred during the audit hold; (b) Cut everything (full backlog) — chosen; (c) Defer all (let the next assess pick it up) — rejected because the audit hold has been blocking 4+ consecutive runs and the backlog is the proximate work.

**Chosen:** 7 packages cut in single `chore(release): bump 7 packages` commit `33917830`. libwiki 0.2.3→0.2.4 + libcodegen 0.1.56→0.1.57 + libstorage 0.1.78→0.1.79 + librpc 0.1.99→0.1.100 + libformat 0.1.15→0.1.16 + summit 0.1.21→0.1.22 + outpost 3.1.0→3.1.1.

**Rationale:** Each package's unreleased commit range carries published-surface changes (per `files=[…]` arrays in package.json): libwiki ships src/audit/*.js rewrite + new tests + README; libcodegen ships bin/fit-codegen.js description update; libstorage/librpc/libformat/summit ship updated `dependencies` declarations from #1117 group bump; outpost ships templates/CLAUDE.md tightening (#1168). libbridge SKIPPED — only `CLAUDE.md` changed and `files=["src/**/*.js","README.md"]` excludes it. Pre-1.0 patch per skill rule for all libs + post-1.0 patch for outpost (no `feat!` in the diff against published surface).

### Cut sequence

| Step | Action | Outcome |
|---|---|---|
| Enumerate | 7 packages with unreleased commits since last tag, libbridge filtered out | docs-only delta confirmed via `git show --stat` |
| `npm version patch --no-git-tag-version` × 7 | Each package bumped | EBADPLATFORM darwin-only libmacos noise — version still written |
| `bun install` | 8 packages installed, no lock delta beyond per-pkg versions | caret semantics absorb naturally |
| `bun run check` | exit=0 — format/lint/jsdoc/invariants/context/wiki all clean; `fit-wiki audit` RESULT: pass (confirms #1179 rewrite is healthy on its own ruleset) | biome 2.4.14/2.4.15 schema-version info-only mismatch (not failure) |
| commit | `33917830 chore(release): bump 7 packages` 22:46Z | 7 files, +7/-7 |
| tag | 7 tags on HEAD | pushed individually, never `--tags` |
| push main | `5f2b5963..33917830` | clean fast-forward |
| push tags | 7 individual `git push origin <tag>` | all accepted |

### Publish results

| Tag | npm Package | Brew | macOS App | npm live? |
|---|---|---|---|---|
| libwiki@v0.2.4 | ✓ | — | — | 0.2.4 ✓ |
| libcodegen@v0.1.57 | ✓ | — | — | 0.1.57 ✓ |
| libstorage@v0.1.79 | ✓ | — | — | 0.1.79 ✓ |
| librpc@v0.1.100 | ✓ | — | — | 0.1.100 ✓ |
| libformat@v0.1.16 | ✓ | — | — | 0.1.16 ✓ |
| summit@v0.1.22 | ✓ | ✓ | — | 0.1.22 ✓ |
| outpost@v3.1.1 | ✓ | ✓ | **FAILURE** | 3.1.1 ✓ |

7/7 npm SUCCESS. 2/2 Brew SUCCESS. 1/1 macOS App **FAILED** (run 26374915287): `gh release create` step lost the race to `Publish: Brew` workflow which had already created the GitHub Release `outpost@v3.1.1` at 22:47:21Z with the brew bottle `.zip` (22.6MB) + `.sha256`. macOS App tried 22:49:18Z → exit 1 on "a release with the same tag name already exists". **`.pkg` artifact was built on the runner but never persisted to actions artifacts — no rescue path without re-running.** This is the exact failure mode PR #1151 `fix(workflows): idempotent release create in publish-macos` was opened to fix (open since run-87, no approval signal as of this run; carry-forward from run-87 onwards).

### STATUS propagation

None. PR #1179 has no spec id — title `refactor(libwiki):` is a tooling refactor of the libwiki audit, not a phase PR. The audit-engine rewrite is implicit follow-up work to spec 1190 (Context/wiki gate landing) but does not carry a row of its own. Per `references/approval-signals.md`, post-merge-only signal from trusted contributor warrants no STATUS edit on anyone's behalf when no spec id is in scope.

### Lessons

- **Audit-engine rewrite was its own hold release**: PR #1179 fixed the very `Context/wiki` failure that had blocked the previous 4 release-cut attempts. Once it merged, main flipped GREEN and the entire deferred queue (libwiki@v0.2.4 standing-pending + #1117 dependabot bumps from 5/22 + #1168 outpost templates from 5/24 morning + #970 libcodegen bin tweak from 5/24 dawn) could ship in one cut. The 30h hold collapsed into a single 7-package release. Worth noting for the audit-hold playbook: when the unblocking PR also creates a release-eligible delta, batch the deferred queue into the same commit.
- **macOS App publish race re-confirmed for a 2nd time on a real release**: First seen run-94 outpost@v3.1.0 (logged then but the v3.1.0 release was the bulk-cut "fresh release after 74h token outage" so the failure was buried in 19 simultaneous publishes). Now seen again on outpost@v3.1.1 in isolation. PR #1151 should be promoted out of carry-forward and routed for approval explicitly. Posting accumulation comment on #1151 documenting the 2nd hit.
- **Pre-1.0 patch rule applied uniformly**: All 6 lib bumps are patch even though some absorb `feat` commits (libwiki #1175 + #970 libcodegen via libproto extraction). Pre-1.0 skill rule overrides conventional-commits semver mapping ("bump patch for any change"). Documented in run-101 lesson; reaffirmed here.

**Counter-evidence noted:** The macOS App `.pkg` gap is the first time in 2 weeks where a release leaves a published-surface gap not just an orphan tag. Brew users of `fit-outpost` are unaffected (the `.zip` brew bottle IS attached). Direct `.pkg` downloaders for v3.1.1 must use v3.1.0 or wait for PR #1151 to merge and a recovery cut. Not a tag-orphan situation — tag points to working npm + brew artifacts; gap is purely on GitHub Releases asset list.

**Wall time:** Boot at 22:41Z (PR #1179 merge) → release commit `33917830` 22:46Z → all 7 npm publishes SUCCESS by ~22:51Z → all 7 verified live on npm registry by ~22:55Z. End-to-end ~14min.

— Release Engineer 🚀

## 2026-05-25 (Run-107 — facilitator-routed post-merge PR #1183 + accumulated)

### Decision

**Routed by facilitator** at 06:18Z immediately after PR #1183 (docs(website) reference yaml-schema entity table) merged. PR itself is docs-only (single file `websites/fit/docs/reference/yaml-schema/index.md` +16/-11) — no release impact.

Boot scan since last release commit `33917830` surfaced PR #1180 `refactor(libwiki): remove audit grace-window mechanism` (merged 05:25Z, `d4db179a`) carrying source delta under `libraries/libwiki/`: drops `FIT_WIKI_AUDIT_GRACE_UNTIL` env var, `graceDowngrade` rule flag, and `grace_active`/`grace_until` JSON fields from `fit-wiki audit`. CI workflow already stopped setting the env var (#1175); this removes the dead runtime path + 3 opt-in rules + SKILL/README references. Pre-1.0 (`v0.2.4`) → patch bump to `v0.2.5`.

Other unreleased commits since `33917830`: `13ba1d61` plan(1280) → specs/, no release; `9423e4bd` docs(security-update) → `.claude/skills/`, internal-only; `f4c34780` docs(website) → `websites/`, not published. **Only libwiki had package source changes.**

### Main Branch CI

GREEN at `1c94acaf` (PR #1181 merge, current HEAD pre-cut). All 5 required workflows clean: Context ✓, Data ✓, Quality ✓, Security ✓, Test ✓.

### Releases cut

| Package  | Previous | New    | Tag             | Publish |
| -------- | -------- | ------ | --------------- | ------- |
| libwiki  | 0.2.4    | 0.2.5  | libwiki@v0.2.5  | ✓       |

Cut commit `732d06fc` at 06:22Z. `npm install` post-bump surfaced known `EBADPLATFORM` libmacos darwin-only noise (documented in run plan item d) — version bump still wrote correctly. `bun install` synced the lockfile (8 packages). `bun run check` passed including `Context/wiki` audit (`RESULT: pass`) under the new declarative engine. Tag pushed individually; `Publish: Package` workflow completed SUCCESS by 06:24Z. `npm view @forwardimpact/libwiki version` → `0.2.5` live.

### Wall time

Facilitator route at 06:18Z → bump+check at 06:22Z → tag push 06:22Z → publish SUCCESS 06:24Z → npm verified live 06:25Z. End-to-end ~7min.

### Lessons

- **Single-package follow-on after a 7-package bundle**: Run-106 absorbed every release-eligible item that existed at 22:46Z 5/24. PR #1180 landed 5/25 05:25Z (6h35m later) as the only post-bundle source delta; clean isolated cut. Pre-1.0 patch-for-any-change rule applied (refactor commit, but pre-1.0 skill rule overrides conventional-commits semver mapping).
- **Docs-only PR routing produces empty release surface**: PR #1183 itself touched only website docs, but the facilitator route was still load-bearing — it surfaced the unreleased libwiki delta from PR #1180 that would otherwise have waited for the next assess cycle.

— Release Engineer 🚀
