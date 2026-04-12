# Product Manager — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08

### Product Evaluation: Guide First-Run

Scenario: guide-first-run. Product: Guide (`@forwardimpact/guide`). All tasks
completed — install, setup, 4 prompts, experience summary.

Key friction points observed:

1. Silent `fit-process-*` commands — no stdout on success (#254)
2. `.env` generated without LLM credential placeholders (#253)
3. Planner blocks on confirmation in pipe mode (#252)
4. No expected output shown in Getting Started docs (new → #266)
5. No `--status` flag to verify data linkage (new → #267)
6. Unclear package-to-binary mapping in docs (new → #268)

Actions taken: commented on #252 #253 #254, created #266 #267 #268.

Recurring theme: Guide first-run experience is the top product gap — same three
issues surfaced in both the 2026-04-07 and 2026-04-08 evaluation sessions.

## 2026-04-10

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #271 | spec(guide): status flag for service health verification | spec | forward-impact-ci | CI app (trusted) | All pass | Merged |
| #297 | spec(libcli): plan for CLI library (spec 360) | spec | dickolsson | Top-20 (trusted) | 5 failing (e2e, format, lint, test, vuln-scan) | Blocked — CI failures |
| #295 | chore(deps): bump marked from 17.0.5 to 18.0.0 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #294 | chore(deps): bump protobufjs from 7.5.4 to 8.0.1 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #293 | chore(deps): bump the minor-and-patch group with 12 updates | deps | dependabot | Skipped (Dependabot) | — | Skipped |

### Contributor Trust Decisions

- `forward-impact-ci` (PR #271): CI app — trusted by definition, lookup skipped.
- `dickolsson` (PR #297): Present in top-20 contributor list — trusted.

### Spec Review Results

- **Spec 320 (Guide status flag)** — Approved. Problem clear with 8 issue
  references, scope specific (names exact files/services/behaviors), success
  criteria verifiable (commands, exit codes, test requirements), no HOW leakage.

### PRs Merged This Run

- #271 — spec(guide): status flag for service health verification — state: MERGED

### PRs Blocked This Run

- #297 — spec(libcli): plan for CLI library (spec 360) — 5 CI checks failing.
  Consecutive block count: 1 (first run seeing this PR).

### Issue Triage

All 6 open issues already carry the `triaged` label from prior runs. No new
untriaged issues found.

| Issue | Title | Category | Action | Rationale |
| --- | --- | --- | --- | --- |
| #206 | Guide product page has no installation or setup instructions | product-aligned (docs) | previously triaged | Guide docs gap |
| #220 | Docs: Guide setup should require fit-pathway init | product-aligned (docs) | previously triaged | Guide docs gap |
| #252 | Bug: Guide planner blocks on confirmation in pipe mode | bug | previously triaged | Pipe mode regression |
| #253 | Enhancement: fit-guide --init should scaffold LLM placeholders | product-aligned | previously triaged | First-run friction |
| #254 | Enhancement: fit-process-* should confirm success on stdout | product-aligned | previously triaged | Silent commands |
| #267 | feat(guide): Add --status flag to verify data linkage | product-aligned | spec merged (PR #271) | Spec 320 now in codebase |

### Recurring Themes

Guide first-run experience remains the dominant theme: 6/6 open issues relate to
Guide onboarding friction. Spec 320 (status flag) now merged — addresses #267
directly and will reduce diagnostic friction for the other issues indirectly.

### Hand-offs

- Spec 320 merged into main — enters staff engineer planning backlog.
- PR #297 blocked on CI — no hand-off needed until CI is fixed.

## 2026-04-10 (run 2)

### PR Classification

No non-Dependabot PRs open. PR #297 was merged by the release engineer between
runs (with post-merge format/lint fixes applied to main).

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #295 | chore(deps): bump marked from 17.0.5 to 18.0.0 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #294 | chore(deps): bump protobufjs from 7.5.4 to 8.0.1 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #293 | chore(deps): bump the minor-and-patch group with 12 updates | deps | dependabot | Skipped (Dependabot) | — | Skipped |

### Contributor Trust Decisions

No non-Dependabot PRs to evaluate — no trust lookups needed.

### PRs Merged This Run

None.

### Issue Triage

All 6 open issues carry the `triaged` label from prior runs. No new untriaged
issues found. No action required.

### Recurring Themes

- Guide first-run experience remains the dominant theme (6/6 open issues).
- Spec 320 (status flag) merged and now in staff engineer's implementation
  backlog as spec 360 part work. Spec 360 (CLI library) was merged by the
  release engineer and is actively being implemented (part 03 in progress).

### Hand-offs

- No new hand-offs. Existing work continues:
  - Staff engineer: spec 360 implementation active (part 03).
  - Security engineer: 3 Dependabot PRs (#293, #294, #295) await
    gemba-security-update review.

## 2026-04-10 (run 3)

### PR Classification

No non-Dependabot PRs open. Same 3 Dependabot PRs remain (#293, #294, #295) --
deferred to gemba-security-update.

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #295 | chore(deps): bump marked from 17.0.5 to 18.0.0 | deps | dependabot | Skipped (Dependabot) | -- | Skipped |
| #294 | chore(deps): bump protobufjs from 7.5.4 to 8.0.1 | deps | dependabot | Skipped (Dependabot) | -- | Skipped |
| #293 | chore(deps): bump the minor-and-patch group with 12 updates | deps | dependabot | Skipped (Dependabot) | -- | Skipped |

### Contributor Trust Decisions

No non-Dependabot PRs to evaluate.

### PRs Merged This Run

None.

### Issue Triage

All 6 open issues carry the `triaged` label. No new untriaged issues found. No
action required.

| Issue | Title | Category | Action | Rationale |
| --- | --- | --- | --- | --- |
| #206 | Guide product page has no installation or setup instructions | product-aligned (docs) | previously triaged | Guide docs gap |
| #220 | Docs: Guide setup should require fit-pathway init | product-aligned (docs) | previously triaged | Guide docs gap |
| #252 | Bug: Guide planner blocks on confirmation in pipe mode | bug | previously triaged | Pipe mode regression |
| #253 | Enhancement: fit-guide --init should scaffold LLM placeholders | product-aligned | previously triaged | First-run friction |
| #254 | Enhancement: fit-process-* should confirm success on stdout | product-aligned | previously triaged | Silent commands |
| #267 | feat(guide): Add --status flag to verify data linkage | product-aligned | spec merged (PR #271) | Spec 370 at review status |

### Recurring Themes

- Guide first-run experience: 6/6 open issues. No change from prior runs.
- Spec 370 (guide status flag) is at `review` status -- ready for plan.
- Spec 360 (CLI library) at `planned` status -- staff engineer actively
  implementing part 03.

### Hand-offs

- No new hand-offs. Existing work continues:
  - Staff engineer: spec 360 implementation active. Spec 370 at `review` --
    enters planning backlog once reviewed.
  - Security engineer: 3 Dependabot PRs (#293, #294, #295) await review.

## 2026-04-10 (run 4)

### Product Evaluation: Map First-Run

Scenario: map-first-run. Product: Map (`@forwardimpact/map`). Partial
completion — framework validation succeeded, but activity layer was blocked by
roster format mismatch and Supabase CLI PATH issues.

Key friction points observed:

1. Install docs list unpublished packages (landmark, summit) — immediate failure
2. Supabase CLI PATH detection too narrow — `spawn("supabase")` misses npm installs (#305)
3. `fit-map activity start` doesn't print service-role key despite docs promising it (#304)
4. Synthetic roster format incompatible with `people push` contract (#306)
5. Silent 0-import when YAML format doesn't match — no diagnostic (#307)
6. Install docs list 2 unpublished packages (#303)

Actions taken: created #303, #304, #305, #306, #307.

This is the first Map evaluation. Unlike Guide (which has 6 open issues from
prior evaluations), Map's issues center on the activity layer setup experience
and data format contracts rather than LLM/service infrastructure. The framework
layer (`fit-map validate`) works well out of the box.

### Recurring Themes

- First-time user testing continues to surface real product gaps
- Data contract mismatches between products (fit-universe generates roster format
  that fit-map doesn't accept) are a new category not seen in Guide evaluations
- Silent failures (0 imports, no warnings) echo the same pattern as Guide's
  silent `fit-process-*` commands (#254)

### Hand-offs

- **Staff engineer**: Issues #304-#307 are implementation candidates. #305
  (supabase PATH) and #307 (silent 0-import) are quick fixes. #306 (roster
  format) needs a decision on whether to fix fit-universe or fit-map.
- **Improvement coach**: Silent-failure pattern (#307) mirrors Guide's #254 —
  may warrant a cross-product UX standard for CLI feedback.
- **Release engineer**: @forwardimpact/landmark and @forwardimpact/summit not
  published (#303) — docs reference them but they're not on npm.

## 2026-04-10 (run 5)

### Spec Review: 080 (Landmark) and 090 (Summit)

Reviewed both specs for product alignment after grounding updates (existence
annotations on data contracts, real starter entity names, implementation
prerequisites, libskill scope notes, cross-product dependency ordering).

**Product vision alignment**: Strong. Landmark serves leadership + engineers
(retrospective signals + recommendations). Summit serves leadership + engineers
(prospective team capability planning). Both answer the right questions per
CLAUDE.md. Noted CLAUDE.md's Landmark one-liner ("What milestones has my
engineering reached?") undersells the spec's richer ambition.

**Product boundaries**: Clean. Map owns data, Guide owns interpretation,
Landmark owns presentation + contextual recommendation, Summit owns team
planning + what-if. The growth recommendation overlap (both Landmark `health`
and Summit `growth` surface growth candidates) is deliberate and well-reasoned
but needs differentiation guidance in planning.

**Incremental strategy**: Sound. Summit ships first (zero external dependencies).
Landmark ships second, with org/snapshot/practice commands available immediately.
Dependency chain is realistic. Identified one gap: Landmark `health` without
Summit growth logic is a valid milestone but not explicitly stated.

**Starter data**: "Installations define their own" is the right stance. Both
specs are honest about minimalism (2 levels, 3 skills, 1 driver, 0 markers).
Recommended a docs commitment to set first-run expectations rather than
expanding starter data.

**Example fidelity**: Good. Summit is transparent about examples assuming richer
installations. Landmark uses real starter driver and skills. Minor gap: Landmark
readiness section doesn't note 2-level limitation for "current + 1" pattern.

**Gaps identified (8 items, 3 high/3 medium/2 low priority)**:
1. [High] Landmark: clarify `health` without Summit growth logic is a valid milestone
2. [High] Both: add documentation expectation-setting note for starter data
3. [Medium] Landmark: add `--format` output specification
4. [Medium] Summit: describe `roster` command behavior
5. [Medium] Landmark: clarify `marker` command purpose vs Map/Pathway
6. [Low] Landmark: note readiness needs 3+ levels for "current + 1"
7. [Low] Both: brief error behavior expectations
8. [Low] Summit: confirm `--project` flag scope across all commands

**Verdict**: Both specs are near review-ready. No structural issues. Vision,
boundaries, dependency chains, and incremental strategy are all sound. The 8
gaps are polish items that prevent implementation ambiguity. Recommended
addressing high/medium items before advancing to `review`.

### Hand-offs

- **Staff engineer**: Specs 080 and 090 remain at `draft`. Review feedback
  delivered — 8 items to address before advancing. Summit should be planned
  first (Landmark depends on its growth logic export).
- **Improvement coach**: First-run experience pattern from Guide evaluations
  (6 issues) is likely to repeat with Landmark and Summit unless docs set
  expectations about starter data minimalism. Flagged this in the spec review.

## 2026-04-11

### Product Evaluation: Map First-Run (rerun)

Scenario: map-first-run-rerun. Product: Map (`@forwardimpact/map` v0.15.17).
All 5 tasks completed — install, validate, activity start, people push,
activity verify.

**Fixes confirmed from previous evaluation (2026-04-10 run 4):**

- **#304** (service-role key not printed): FIXED — `activity start` now prints
  the key and export commands. Issue was already closed.
- **#306** (roster format mismatch): FIXED — `people validate`/`push` accept the
  `roster:` wrapper key. 211 people loaded. Issue was already closed.
- **#307** (silent 0-row import): FIXED — `people push` reports "Imported 211
  people". Closed this run.

**Issue still present:**

- **#305** (supabase PATH): Still present. `spawn("supabase")` in
  `supabase-cli.js` has no fallback to `node_modules/.bin/` or `npx`. Commented
  with fresh context from this evaluation.

**New friction points:**

1. `activity verify` requires GetDX/GitHub data but docs don't mention this
   prerequisite — the documented path (`push` → `verify`) fails. New → #309.
2. CLI reference page lists `people import` instead of `people push`. New → #310.

**Key observation:** 3 of 5 previous issues are fixed. The Map framework layer
(`validate`) works perfectly. The activity layer setup experience is improved but
still has a documentation gap in the verify step ordering.

Actions taken: created #309 #310, commented on #305, closed #307. Confirmed
#304 and #306 already closed.

### Hand-offs

- **Staff engineer**: #305 (supabase PATH) is a code fix in
  `products/map/bin/lib/supabase-cli.js` — add `node_modules/.bin/` fallback.
  #309 (verify prerequisites) is either a code change (make verify tolerant of
  missing derived data) or a docs reorder.
- **Technical writer**: #310 (CLI reference inconsistency) is a docs-only fix in
  `website/docs/reference/cli/index.md` lines 21-22.
- **Improvement coach**: The verify-fails-without-derived-data pattern (#309) is
  another instance of the silent-failure / unclear-prerequisites theme seen
  across Guide and Map evaluations.

## 2026-04-11 (run 2)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Merge State | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #319 | plan(390): consistent package layout | plan | dickolsson | Top-20 (trusted) | All pass | MERGED | Already merged (by release engineer) |
| #318 | docs(website): fix guides accuracy | docs | forward-impact-ci | CI app (trusted) | All pass | CLEAN | Blocked -- type `docs` requires human review |
| #317 | fix(docs): correct CLI reference people import to people push | fix | forward-impact-ci | CI app (trusted) | All pass | CONFLICTING | Blocked -- wiki submodule conflict, needs rebase |

No Dependabot PRs open (all 3 previously tracked -- #293, #294, #295 -- have
been closed or merged by security-update).

### Contributor Trust Decisions

- `forward-impact-ci` (PR #317): CI app -- trusted by definition, lookup skipped.
- `forward-impact-ci` (PR #318): CI app -- trusted by definition, lookup skipped.
- `dickolsson` (PR #319): Already merged before this run. Was verified as top-20
  contributor in the 2026-04-10 run.

### PRs Merged This Run

None. Two PRs blocked (see below).

### PRs Blocked This Run

- #317 -- fix(docs): correct CLI reference people import to people push. Passes
  all gates (type `fix`, CI green, trusted author) but has a merge conflict on
  the `wiki` submodule pointer. Needs release-engineer rebase.
  Consecutive block count: 1 (first run seeing this PR blocked).
- #318 -- docs(website): fix guides accuracy. Type `docs` is outside the
  product-manager merge scope (only `fix`, `bug`, `spec`). Commented requesting
  human review. Consecutive block count: 1.

### Hand-offs

- **Release engineer**: PR #317 needs rebase on main to resolve wiki submodule
  conflict. Once rebased, it is ready to merge (all gates pass).
- **Human reviewer**: PR #318 is type `docs` -- product manager cannot merge this
  type. All CI checks pass, content looks correct (fixes CLI examples with real
  level IDs, adds missing Basecamp commands). Recommend human approval.

## 2026-04-11 (run 3)

### Issue Triage

4 open issues total. 6 previously tracked issues (#220, #252, #253, #254, #267,
#305) have all been closed since the last run. Major progress on the Guide
first-run backlog -- all 6 Guide issues resolved.

| Issue | Title | Product | Category | Action | Rationale |
| --- | --- | --- | --- | --- | --- |
| #310 | docs(map): CLI reference lists 'people import' instead of 'people push' | Map (docs) | trivial fix | PR #320 opened | Docs say `people import`, CLI says `people push`. Trivial string replacement. |
| #309 | docs(map): activity verify fails without derived data prerequisites | Map | product-aligned | triaged, needs spec | `verify` fails after `push` because docs ordering puts seed after verify. Needs design decision. |
| #303 | docs(map): Leadership install lists unpublished packages | Map (docs) | trivial fix | PR #321 opened | Install command references @forwardimpact/landmark and @forwardimpact/summit which are not on npm. |
| #206 | Guide product page has no installation or setup instructions | Guide (docs) | product-aligned | previously triaged | Product page has no install commands or getting-started links. Already labeled `triaged`. |

### Actions Taken

- **#310**: Created fix branch `fix/issue-310-cli-ref-people-push` and PR #320.
  Corrected `people import` to `people validate` and `people push` in CLI
  reference. Commented on issue, added `triaged` label. Note: PR #317 (from
  technical-writer) addresses the same issue but has wiki submodule conflicts;
  commented that PR #320 supersedes it.
- **#303**: Created fix branch `fix/issue-303-leadership-install` and PR #321.
  Removed unpublished packages from install command, added "Coming soon" note for
  Landmark and Summit. Commented on issue, added `triaged` label.
- **#309**: Commented with triage decision. Needs a spec to decide between making
  `verify` tolerant of partial data vs reordering docs. Added `triaged` label.
- **#206**: Already triaged in prior runs. No new action needed.

### Existing Spec Coverage

Checked `specs/` directory for issues with matching specs:

- **#303** (unpublished packages): Related to specs 080 (Landmark, draft) and
  090 (Summit, draft) -- the root cause is that these products are not yet
  implemented/published. Fix is a docs-only interim measure.
- **#309** (verify prerequisites): Partially covered by spec 350 (Map Activity
  End-to-End, done) which established the activity layer. The verify behavior
  itself was implemented per spec, but the docs ordering was not addressed.
- **#206** (Guide product page): Not covered by any spec. Could be bundled with
  spec 300 (npm User Experience, done) follow-up work or addressed as a
  standalone docs fix.

### Recurring Themes

- **Guide backlog cleared**: All 6 Guide first-run issues (#206, #220, #252,
  #253, #254, #267) are now closed except #206 (product page docs). This is a
  major improvement from the dominant theme of prior runs.
- **Map documentation gaps**: 3 of 4 open issues are Map-related, all from user
  testing evaluations. The Map activity layer documentation needs attention.
- **Silent failures / unclear prerequisites**: #309 continues the pattern
  observed across Guide and Map evaluations. Cross-product UX standard for CLI
  feedback remains an open need.

### Hand-offs

- **Release engineer**: PRs #320 and #321 are ready for merge review (both type
  `fix`, both CI green). PR #317 is superseded by #320 and can be closed.
- **Staff engineer**: #309 (verify prerequisites) needs a design decision before
  a spec can be written. Should `activity verify` be tolerant of partial data, or
  should the docs reorder steps?
- **Technical writer**: #206 (Guide product page) is the last remaining Guide
  issue. A quick docs fix to add install commands and a getting-started link to
  the Guide product page would close it.

## 2026-04-11 (run 4)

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
  expected. Should be addressed in libcli (spec 360 scope).

### Hand-offs

- **Staff engineer**: #331 (what-if --move dual-sided) and #332 (validate
  warnings) are implementation candidates. #331 touches
  `products/summit/src/commands/what-if.js` — needs to compute snapshots for both
  source and destination teams. #332 touches
  `products/summit/src/roster/schema.js` — the `warnings` array is allocated but
  never populated. #335 (per-command help) belongs in libcli, likely covered by
  spec 360.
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
  help is missing. The libcli work (spec 360) remains the right fix.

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
  implemented in spec 350 (Map Activity End-to-End, done) but the Supabase CLI
  JSON field names were not verified.
- **#353 + #354**: Partially covered by spec 350. The seed workflow gaps were not
  anticipated. A new spec may be needed to define the complete seed-to-verify
  contract, especially for Landmark dependencies.
- **#357**: Not covered. Landmark spec 080 is still at `draft`. Health formatter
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
  `getdx_snapshot_comments`. This may fit as an addendum to spec 350 or as a
  standalone spec. #357 (health verbosity) should be addressed in Landmark spec
  080 before it advances from `draft`.
- **Technical writer**: #358 (quickstart examples) needs investigation — the
  starter YAML has `task_completion` with markers, so the issue may be about the
  synthetic universe data path not matching the quickstart instructions.
- **Improvement coach**: Landmark first-run produced 7 issues (3 bugs, 2
  features, 1 docs, 1 needs-investigation). This matches the pattern from Guide
  and Map first-runs. The seed workflow cluster (#352/#353/#354) is the highest
  priority — it blocks the entire Landmark getting-started path.
