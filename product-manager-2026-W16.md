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
