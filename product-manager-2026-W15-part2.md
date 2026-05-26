# Product Manager — 2026-W15 (part 2 of 2)
## 2026-04-11 (run 4)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Product Evaluation: Summit First-Run

Scenario: summit-first-run. Product: Summit (`@forwardimpact/summit` v0.1.0).
All 6 tasks completed — install, validate, roster, coverage, risks, what-if,
plus additional exploration of growth, compare, promote, remove, move, project
coverage, and JSON output format.

**Overall result: Strong first-run experience.** Zero errors, zero crashes. Every
documented command worked as described. Install to first insight took under 2
minutes. The agent described the promote what-if scenario as "the standout
feature" and said they would keep using the product. This is the smoothest
first-run evaluation across all three products tested (Guide, Map, Summit).

**Positive signals:**

- Zero-config data resolution worked seamlessly — `data/pathway/` found
  automatically without `--data` flag
- Error messages were helpful and actionable (wrong team name → suggest roster,
  wrong move team → member not found)
- All output formats (text, JSON, markdown) produced clean output
- The coverage → risks → what-if workflow felt logical and progressive
- Project teams with allocation weighting produced meaningful results

**Friction points (5 items, all enhancement/docs — no bugs):**

1. `--move` shows only source team impact, not destination gain (#331)
2. `validate` doesn't surface soft warnings about composition (#332)
3. `trajectory` git prerequisite not documented (#333)
4. Data auto-detection not explained in docs (#334)
5. No per-command help (libcli scope) (#335)

Actions taken: created #331 #332 #333 #334 #335, commented on #303 (Summit now
published — can be restored to leadership install command).

### Comparison with Previous Evaluations

| Product | Date | Tasks Completed | Errors | Issues Created | Severity |
| --- | --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All | 3 blocking | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 2 blocking | 5 (#303-#307) | Bugs + data format mismatches |
| Map (rerun) | 2026-04-11 | All | 0 | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All + extras | 0 | 5 (#331-#335) | Enhancements + docs only |

Summit had the cleanest first-run of any product tested. All 5 findings are
polish items — none would block a new user from getting value from the product.
The pattern of "silent failures / unclear prerequisites" that plagued Guide and
Map evaluations did not appear in Summit.

### Recurring Themes

- **First-run quality improving**: Summit benefits from lessons learned during
  Guide and Map evaluations. No silent failures, no data format mismatches, no
  blocking errors.
- **Documentation completeness**: The Summit product page and getting-started
  guide are comprehensive but have small gaps (trajectory prerequisites, data
  auto-detection). These are refinements, not blockers.
- **Per-command help**: This is the third product where `<command> --help` was
  expected. Should be addressed in libcli (spec 0360 scope).

### Hand-offs

- **Staff engineer**: #331 (what-if --move dual-sided) and #332 (validate
  warnings) are implementation candidates. #331 touches
  `products/summit/src/commands/what-if.js` — needs to compute snapshots for both
  source and destination teams. #332 touches
  `products/summit/src/roster/schema.js` — the `warnings` array is allocated but
  never populated. #335 (per-command help) belongs in libcli, likely covered by
  spec 0360.
- **Technical writer**: #333 (trajectory docs) and #334 (data auto-detection
  docs) are quick fixes on `website/summit/index.md` and
  `website/docs/getting-started/leadership/index.md`.
- **Release engineer**: Summit v0.1.0 is published and functional. #303 (PR #321)
  removes Summit from the leadership install command, but Summit is now published
  — the PR may need updating to restore it.
- **Improvement coach**: Summit's clean first-run validates the product
  development approach. The 0-bug, 0-crash result suggests the implementation
  quality bar is high. The remaining friction is all docs/enhancement polish.

## 2026-04-12

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Product Evaluation: Summit First-Run (rerun)

Scenario: summit-first-run-rerun. Product: Summit (`@forwardimpact/summit`
v0.1.1). All 7 tasks completed — install, validate, roster, coverage, risks,
what-if (add + remove), experience summary.

**Overall result: Confirms previous evaluation's strong first-run experience.**
Zero errors, zero crashes. Every documented command worked as described. The
agent described the product as "solid v0.1.1" and said they'd use it. The
what-if remove scenario was singled out as "the most impressive output."

**Positive signals (confirming v0.1.0 findings):**

- Zero-config data auto-detection worked seamlessly
- `--help` output described as "the single most useful documentation source"
- Coverage bar charts, risk categories, and what-if diffs all immediately
  understandable
- Validate → roster → coverage → risks → what-if workflow felt logical
- The what-if remove scenario (showing SPOF → critical gap escalation) was
  called "genuinely insightful"

**Friction points (5 items, all enhancement/docs — no bugs):**

1. Validate not in product page Getting Started code block — minor docs gap,
   validate IS listed in "What you get" section and leadership guide. Skipped
   (too minor for an issue).
2. `--roster` required on every command feels tedious — deliberate design (falls
   back to Map's activity layer). Skipped (by design).
3. Capability groupings unlabeled in terms of source — out of scope (comes from
   user's framework data in Map). Skipped.
4. Risk severity model not explained — all SPOFs show `[low]` with no
   explanation of what drives severity. New → #350.
5. Coverage gaps don't suggest next steps — the growth command addresses gaps
   algorithmically but this isn't surfaced in output. New → #351.

Also added second-evaluator context to #334 (data auto-detection docs) — PR
#344 still pending merge.

### Comparison: Summit v0.1.0 → v0.1.1

| Metric | v0.1.0 (2026-04-11) | v0.1.1 (2026-04-12) |
| --- | --- | --- |
| Tasks completed | All + extras | All |
| Errors/crashes | 0 | 0 |
| New issues | 5 (#331-#335) | 2 (#350, #351) |
| Issue severity | Enhancement + docs | Enhancement + docs |
| Verdict | "smoothest first-run" | "solid, I'd use it" |

The repeat evaluation confirms Summit's product maturity: zero bugs across two
independent sessions, 7 total issues filed, all enhancement or documentation
polish. No blocking friction for new users.

### Recurring Themes

- **Risk severity confusion**: New theme — the allocation-based severity model
  produces uniform `[low]` tags for reporting teams, which is both correct and
  uninformative. This is a design question more than a docs gap.
- **Coverage → action gap**: New theme — Summit shows what's wrong (coverage
  gaps, risks) but doesn't suggest what to do about it (growth). The algorithmic
  connection exists but the UX doesn't surface it.
- **Per-command help (#335)**: The second evaluator praised the top-level
  `--help` output — suggesting that top-level help is strong even if per-command
  help is missing. The libcli work (spec 0360) remains the right fix.

### Hand-offs

- **Staff engineer**: #350 (risk severity) needs a design decision: document the
  allocation model, omit severity on reporting teams, or use a different metric.
  #351 (coverage → growth cross-reference) is a small formatter change in
  `src/formatters/coverage/text.js`.
- **Technical writer**: #334 confirmed by second evaluator. PR #344 should
  address it once merged.
- **Release engineer**: No new PRs from this evaluation.
- **Improvement coach**: Summit repeat evaluation confirms zero-bug pattern.
  Coverage → action gap (#351) is a new cross-product UX theme — Guide could
  benefit from similar "suggested next step" patterns.

## 2026-04-12 (run 2)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #344 | fix(docs): document Summit trajectory prerequisites and data resolution | fix | forward-impact-ci | CI app (trusted) | All 8 pass | **Merged** |

No Dependabot PRs open. Previously tracked PR #344 was the sole open PR and
passed all gates: type `fix`, author is CI app (trusted by definition), all 8 CI
checks green. Merged via squash.

### Contributor Trust Decisions

- `forward-impact-ci` (PR #344): CI app — trusted by definition, contributor
  lookup skipped.

### PRs Merged This Run

- #344 — fix(docs): document Summit trajectory prerequisites and data
  resolution. Final state: `MERGED`.

### Issue Triage

7 new issues from Landmark first-time user testing, all authored by
`forward-impact-ci`, all labeled `user-testing`. Added `triaged` label to all 7.

| Issue | Title | Product | Category | Action | Rationale |
| --- | --- | --- | --- | --- | --- |
| #352 | bug(map): activity start prints SERVICE_ROLE_KEY=undefined | Map | bug (blocker) | Fix PR #361 | Supabase CLI v2 returns snake_case keys (`api_url`, `service_role_key`); code read uppercase. Hard blocker for all downstream commands. |
| #353 | bug(map): activity seed does not populate organization_people | Map | bug | needs spec | Seed uploads raw data but `organization_people` stays empty. Manual `people push` + `activity transform` required. Related to #354. |
| #354 | feat(map): activity seed should populate all Landmark-required tables | Map | feature | needs spec | Seed doesn't populate `evidence` or `getdx_snapshot_comments`, leaving 4 of 9 Landmark views empty after seed. |
| #355 | bug(landmark): ordinal suffix always uses 'th' | Landmark | bug (trivial) | Fix PR #359 | Hardcoded "th" suffix in health formatter produces "61th", "52th". |
| #356 | bug(landmark): voice empty state misleading | Landmark | bug (trivial) | Fix PR #360 | Same "table not created" message for table-missing and table-empty cases. |
| #357 | feat(landmark): health view needs per-row labels and aggregation | Landmark | feature | needs spec | ~100KB output for 8-person team, no row labels, repeated recommendations. Significant formatter redesign. |
| #358 | docs(landmark): quickstart marker examples reference nonexistent skill | Landmark | docs | needs investigation | Starter data HAS `task_completion` with markers — may be a data-path issue with synthetic universe data vs starter data. |

### Fix PRs Created This Run

| PR | Fixes | Files Changed |
| --- | --- | --- |
| #359 | #355 (ordinal suffix) | `shared.js` (+`ordinalSuffix` helper), `health.js` (2 lines) |
| #360 | #356 (voice empty state) | `empty-state.js` (+`NO_COMMENTS_EMPTY`), `voice.js` (2 paths), +tests |
| #361 | #352 (service role key) | `activity.js` (2 lines: `api_url`, `service_role_key`) |

### Existing Spec Coverage

- **#352**: Not covered by any spec. The `activity start` command was
  implemented in spec 0350 (Map Activity End-to-End, done) but the Supabase CLI
  JSON field names were not verified.
- **#353 + #354**: Partially covered by spec 0350. The seed workflow gaps were not
  anticipated. A new spec may be needed to define the complete seed-to-verify
  contract, especially for Landmark dependencies.
- **#357**: Not covered. Landmark spec 0080 is still at `draft`. Health formatter
  output design should be addressed in that spec.
- **#358**: The starter data includes `task_completion` with markers. The issue
  may be specific to the synthetic universe data path. Needs investigation before
  deciding on action.

### Recurring Themes

- **Landmark first-run friction**: 7 issues from a single evaluation — the same
  pattern seen in Guide (6 issues) and Map first run (5 issues). Products
  accumulate friction at the boundary between data ingestion and analysis.
- **Seed workflow completeness**: #352, #353, #354 form a cluster. The seed path
  is the primary first-run experience for Landmark, and it currently breaks at
  multiple points: wrong key, missing people, missing evidence.
- **Silent failures / unclear prerequisites**: Continues from Guide and Map
  evaluations. #356 (same error for different failure modes) and #353 (silent
  0-row result) are new instances.
- **Output readability**: #355 (ordinal suffix) and #357 (health verbosity) are
  both output-quality issues. As Landmark matures, formatter quality becomes more
  visible.

### Hand-offs

- **Release engineer**: PRs #359, #360, #361 are all type `fix`, authored by CI
  app (trusted). Once CI passes, they are merge candidates. #359 and #360 are
  Landmark, #361 is Map.
- **Staff engineer**: #353 + #354 (seed completeness) need a spec — the seed
  function needs to populate `organization_people`, `evidence`, and
  `getdx_snapshot_comments`. This may fit as an addendum to spec 0350 or as a
  standalone spec. #357 (health verbosity) should be addressed in Landmark spec
  080 before it advances from `draft`.
- **Technical writer**: #358 (quickstart examples) needs investigation — the
  starter YAML has `task_completion` with markers, so the issue may be about the
  synthetic universe data path not matching the quickstart instructions.
- **Improvement coach**: Landmark first-run produced 7 issues (3 bugs, 2
  features, 1 docs, 1 needs-investigation). This matches the pattern from Guide
  and Map first-runs. The seed workflow cluster (#352/#353/#354) is the highest
  priority — it blocks the entire Landmark getting-started path.

