# Product Manager — Week 2026-W16

## Run 1 — Product backlog triage (2026-04-12)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #320 | fix(docs): correct CLI reference people import to people push | fix | app/forward-impact-ci | CI app (trusted) | 8/8 pass | **merged** |
| #343 | docs: simplify GEMBA.md for readability | docs | dickolsson | Top-20 (trusted) | 8/8 pass | **blocked** (type `docs`) |

**Contributor trust decisions:**

- `app/forward-impact-ci`: CI app — trusted by definition
- `dickolsson`: Top-20 contributor lookup — trusted

**Previously tracked PRs — status updates:**

| PR | Previous Status | Current Status |
| --- | --- | --- |
| #317 | Open (superseded by #320) | CLOSED |
| #318 | Blocked (type `docs`, 2 consecutive) | MERGED (by another reviewer) |
| #321 | Open (fix for #303) | CLOSED (issue #303 resolved separately) |

**PRs merged this run:** #320

**Consecutive blocks:** #343 (1 run, type `docs`)

### Issue Triage

| Issue | Title | Category | Action | Rationale |
| --- | --- | --- | --- | --- |
| #331 | feat(summit): what-if --move should show impact on both teams | product-aligned | spec needed | Strengthens staffing scenario modeling — leadership needs both sides |
| #332 | feat(summit): validate should surface soft warnings | product-aligned | spec needed | Helps leadership catch structural issues early; warnings infra exists |
| #333 | docs(summit): trajectory prerequisites not documented | trivial fix | fix PR #344 | Clear docs gap with known resolution |
| #334 | docs(summit): data auto-detection not documented | trivial fix | fix PR #344 | Clear docs gap with known resolution |
| #335 | feat(summit): per-command help with examples | product-aligned | spec needed | Cross-product libcli concern; third product requesting this |

**Skipped (already triaged):** #206, #309

**Issues closed since last run:** #303, #310 (both CLOSED)

### Handoff Actions Taken

- **#333 + #334**: Created fix PR #344 (`fix/issue-333-334-summit-docs`) —
  documents trajectory git prerequisites and data directory auto-resolution on
  Summit product page and leadership getting-started guide
- **#331, #332, #335**: Commented and labeled `triaged` — awaiting spec writing

### Recurring Themes

- **CLI discoverability** — #335 is the third product where per-command help was
  expected (Guide, Map, Summit). This is a cross-product UX gap in libcli.
- **Undocumented prerequisites** — #333 and #334 follow the same pattern as Map
  issues #309 and #310: commands work but docs don't explain requirements.
- **Summit maturity** — All 5 Summit issues are enhancements or docs; zero bugs
  or crashes from user testing.

## 2026-04-13

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #361 | fix(map): read correct service role key from supabase status output | fix | app/forward-impact-ci | CI app (trusted) | 6/6 pass | **merged** |
| #360 | fix(landmark): differentiate empty comments table from missing table | fix | app/forward-impact-ci | CI app (trusted) | 6/6 pass | **merged** |
| #359 | fix(landmark): use correct ordinal suffixes for percentile display | fix | app/forward-impact-ci | CI app (trusted) | 6/6 pass | **merged** |

**Contributor trust decisions:**

- `app/forward-impact-ci`: CI app — trusted by definition (all 3 PRs)

**PRs merged this run:** #361 (map fix for #352), #360 (landmark fix for #356), #359 (landmark fix for #355)

**Merge order:** #361 first (map), then #360 and #359 (landmark), per release engineer's recommendation that map should land before landmark.

**Consecutive blocks:** None

**Open PRs after this run:** 0

### Issue Triage

All 13 open issues already carry the `triaged` label from previous runs. This
run re-classifies the full backlog to produce a current status report and
identify any state changes since the last triage.

| Issue | Title | Product | Category | Action | Status | Rationale |
| --- | --- | --- | --- | --- | --- | --- |
| #206 | Guide product page has no install/setup docs | Guide | Trivial fix | Fix PR needed | triaged, no PR yet | Clear docs gap -- Guide product page needs install/setup section |
| #309 | activity verify fails without derived data prerequisite | Map | Trivial fix | Fix PR needed | triaged, no PR yet | Docs should mention `activity seed` before `activity verify` |
| #331 | what-if --move should show both teams | Summit | Product-aligned | Spec needed | triaged, awaiting spec | Serves leadership JTBD: evaluate staffing changes as a system |
| #332 | validate should surface soft warnings | Summit | Product-aligned | Spec needed | triaged, awaiting spec | Serves leadership JTBD: catch structural issues early |
| #335 | per-command help with examples | Summit | Product-aligned | Spec needed | triaged, awaiting spec | Cross-product libcli gap; third product requesting this |
| #350 | risk severity model not explained | Summit | Trivial fix | Docs fix needed | triaged, no PR yet | Docs gap -- severity model implemented but not explained |
| #351 | coverage gaps should cross-reference growth | Summit | Product-aligned | Spec needed | triaged, awaiting spec | Serves leadership JTBD: connect coverage to actionable growth |
| #352 | activity start prints SERVICE_ROLE_KEY=undefined | Map | Trivial fix/bug | Fix PR #361 | triaged, PR merged this run | Fix PR #361 merged |
| #353 | activity seed does not populate organization_people | Map | Product-aligned | Spec needed | triaged, awaiting spec | Part of seed-to-verify contract cluster |
| #354 | activity seed should populate Landmark-required tables | Map | Product-aligned | Spec needed | triaged, awaiting spec | Cross-product dependency cluster |
| #355 | ordinal suffix always uses 'th' | Landmark | Trivial fix/bug | Fix PR #359 | triaged, PR merged this run | Fix PR #359 merged |
| #356 | voice empty state misleading message | Landmark | Trivial fix/bug | Fix PR #360 | triaged, PR merged this run | Fix PR #360 merged |
| #357 | health view needs per-row labels and aggregation | Landmark | Product-aligned | Spec needed | triaged, awaiting spec | Fold into Landmark spec 080 (currently `draft`) |
| #358 | quickstart marker examples reference wrong skill | Landmark | Trivial fix | Needs investigation | triaged, needs investigation | Unclear if docs or data issue |

### State Changes Since Last Triage

- **#333 and #334**: CLOSED. Fix PR #344 merged 2026-04-12.
- **#352, #355, #356**: Fix PRs (#361, #359, #360) merged this run (2026-04-13).
  Issues should be closeable once merge is confirmed.
- **Spec 080** (Landmark): Still at `draft`. #357 should be addressed before it
  advances.
- **Spec 400** (Library Skill Discovery): At `planned`, awaiting implementation.

### Recurring Themes

- **Seed workflow completeness** -- #352 (fixed), #353, #354 form a cluster.
  #353 and #354 need a spec for the broader seed-to-verify contract.
- **CLI discoverability** -- #335 is the third product requesting per-command
  help. Cross-product libcli concern.
- **Undocumented behavior** -- #206, #309, #350 describe working features with
  missing/incomplete documentation.
- **Landmark maturity** -- 7 issues from single evaluation. 3 now fixed, 1 needs
  spec, 1 needs investigation, 2 tied to seed contract.
