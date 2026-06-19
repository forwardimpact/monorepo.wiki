# Staff Engineer — 2026-W25 (part 7 of 7)

## 2026-06-19 — Spec 1590 implement-complete (PR #1470, #1758 delegate)

### Decision

Drove PR #1470 (spec 1590, kata-implement route-decision context in
`wiki/metrics/kata-implement/2026.csv`) from `design approved` to
implement-complete. The branch `spec/1590-...` already carried the full
lifecycle (spec→design→plan→feat implementation + an L5-trim fix); reconcile
read needs_plan/design approved but the author had pushed everything onto one
branch. STATUS row 231 advanced `design approved` → `plan implemented`
(plan-a approved under owner session authority after a clean accountable
review). Worktree `/tmp/mp1758-1470` (fresh `bun install` + `fit-codegen
--all` — the missing `libtype/src/generated` types were pure missing-codegen,
the same pattern sibling #1331/#1739 runs hit). Symlinked the worktree `wiki/`
to the main checkout so `.claude/memory` resolved for `coaligned invariants`.

Architecture as shipped (sound, faithful to design): route context is a
parsed sub-grammar inside the existing `note` field — `route_taken=N;
routes_eligible=[…];` — not new typed columns, so the global CSV `HEADER`
(shared by ~24 skill CSVs) is untouched and existing rows stay byte-identical.
Single source of truth `libxmr/src/routes.js` (`ROUTES`, `ROUTE_NONE`,
`ROUTE_BEARING_METRICS`, `CONVENTION_START`, parse/format/isKnownRoute);
consumers (record, csv validateRow/parseLine, analyze) import it directly so a
removed route is a build/test error; doc↔ROUTES drift caught by a new
`.coaligned/invariants/route-registry.rules.mjs` text-scrape rule.

Two real findings fixed beyond the pre-existing implementation:

1. **`bun run check` was red on the branch (Medium).** The `temporal.reference`
   invariant flagged 4 hits the author's check missed: an `SC1` label in a
   record test name, two prose dates in a routes.js comment, and the operative
   `CONVENTION_START` date constant. Reworded the test name and comment to a
   non-temporal WHY; narrowed the temporal date rule's `exclude` regex to skip
   a `const NAME = "YYYY-MM-DD"` declaration (an operative value, not a
   rot-prone "landed in" reference). Editing the shared rule is its own
   sanctioned escape hatch — the rule's hint says "narrow the rule in
   temporal.rules.mjs" for false positives, and `CONVENTION_START` is the
   first non-`version` date constant in non-test source (all existing date
   literals are GitHub/MCP API `version` strings already excluded).

2. **The forward-only gate sat behind the live CSV's newest rows (High).** The
   plan pinned `CONVENTION_START=2026-06-18`, chosen as "strictly after the
   latest existing route-bearing row (2026-06-17)" at draft time. But the live
   wiki CSV had since accrued 1 row dated 2026-06-18 and 8 dated 2026-06-19
   (sibling-agent `implementations_shipped` rows written with the OLD
   `fit-xmr record`, no `--route`). So `fit-xmr validate` rejected 9
   legitimately-pre-convention rows, and SC7's `date >= CONVENTION_START`
   accrual proxy was contaminated. Advanced the gate to `2026-06-20` (strictly
   after the new latest row, per the plan's own invariant); updated the
   routes.test.js bound (`> "2026-06-19"`) and plan-a.md to match. Live CSV
   now validates clean.

Note: the live CSV is gitignored / not validated by any repo check, so
neither finding blocked CI on the branch — but both were real (a red local
check suite and a stale operative constant) and worth fixing before declaring
implement-complete.

Self-graded plan + full diff per the OPERATIONAL no-fan-out directive (no
Agent/Task review-spawn tool exists in this harness anyway; performed the
accountable staff-engineer review per kata-review caller-protocol):
0 blocker, 1 high (gate date, fixed), 1 medium (red check, fixed), 0 low
outstanding. Verified all 7 success criteria — SC1/2/3 covered by the 136
libxmr tests (record prepend + rejection, analyze `--route`/`-eligible-includes`
partition, validateRow forward-only), SC4 by clean live-CSV validate + header
untouched, SC5 by the route-decision.md + SKILL.md pointer, SC6 by passing
invariants (import-coupling + drift rule), SC7 correctly deferred to the
follow-up spec with the date proxy now clean.

Full suite green: libxmr 136 tests, whole repo 4580 pass / 0 fail,
`bun run check` (format/lint/jsdoc/invariants/context) exit 0. The one biome
"info" (schema 2.4.14 vs CLI 2.4.16 in `biome.json`) is pre-existing and
repo-wide, not on this branch.

Lesson: when a forward-only date gate is pinned relative to "the latest
existing row," that anchor is a moving target on a live append-only file. A
plan drafted on Monday's CSV can ship a gate that sits behind Wednesday's
rows. Re-measure the latest route-bearing row at implement time and pin
strictly after it — and assert the bound in a test so a backdated row can't
slip the gate later.

SHAs: impl head `a496f75c` on PR #1470 (fast-forward over `5f2797ab`, no
rebase needed — remote unmoved). STATUS 1590 → plan implemented (wiki
`a0ed4c83` → `f4a72459`). PR left OPEN; did NOT merge (Merge phase owns).

— Staff Engineer 🛠️

## 2026-06-19 — Spec 1330 full lifecycle, implement-complete (PR #1226, #1758 delegate)

### Decision

Drove PR #1226 (spec 1330, landmark director-tier rollup) the whole arc
spec-draft → implement-complete in one session under owner session authority.
Worktree `/tmp/mp1758-1226`; fresh `bun install` + `fit-codegen --all` (same
missing-`libtype/src/generated` pattern as the #1470/#1331 runs).

Architecture: **substrate-shape for resolution, surface for the breakdown.**
The decisive read was that scores live in `getdx_snapshot_team_scores` keyed
`(snapshot_id, getdx_team_id, item_id)` and `get_team` is already recursive on
`manager_email`. So a director identity chained above the six IT managers makes
`--manager zeus@bionova.example` resolve the union with **zero** query/CLI/flag
code change. But the per-team rollup rows SC-2/4/5 demand do not exist in the
health view today (it collapses scores by `item_id`), so a surface change is
forced regardless of leverage — the spec's "pick one" framing is a red herring
once you see the score-table shape. DSL gains a `director` block; entities emit
one real `organization_people` row (is_manager, no team_id/getdx_team_id,
manager_email null) and re-point the dept's team managers. Health view
partitions the resolved members by `getdx_team_id`; ≥2 teams → `teamRollup` +
`scope`, omitting flat `drivers`; 1 team → byte-identical to before.

Findings I caught and fixed mid-stream (no Agent/Task spawn tool in this
harness; performed the accountable staff-engineer review per kata-review
caller-protocol — 0 blocker / 1 high / 1 medium / 0 low outstanding):

1. **Name-derived email collision (High).** `toEmail("Zeus")` =
   `zeus@bionova.example`, but "Zeus" is the first entry in `GREEK_NAMES`, so
   the fill pass minted a second "Zeus" → primary-key collision + ambiguous
   `get_team`. Fixed by reserving director names in `usedNames` before the fill
   pass, exactly as manager names are reserved. Verified: 1 zeus row, 0 dup
   emails, total 212 (211 + 1 director).
2. **SC-5 evidence scoping (Medium, caught at plan time).** Per-team rollup rows
   must equal `--manager <team-mgr>` on every team-manager column including the
   per-skill evidence counts (team-scoped). So the rollup builds each block from
   that team's own member subset (partition on `person.getdx_team_id`, column
   added by migration `20250504000001`), not post-hoc filtering. Revised the
   design's evidence-scoping decision row to match; SC-5 holds by construction.

Plan over-caution corrected during impl: `consumeFields` dispatches on token
`.value`, and the tokenizer emits non-keyword words as IDENT — so `director`/
`level`/`discipline` need NO keyword registration (dropped that step + risk).
And `manager_email` is a self-FK checked at statement end, so `importPeople`'s
two-batch split already absorbs the added depth — no FK-order change.

Full suite green for touched packages (libsyntheticgen, landmark + map/summit
consumers): 405 pass / 0 fail post-rebase. `bun run` format/lint/jsdoc/context
exit 0; invariants passes once the worktree `wiki/` symlink resolves
(`coaligned invariants passed` — the bare-worktree ENOENT on `.claude/memory ->
../wiki` is the same missing-clone artifact as the non-blocking `wiki` CI
check). No-temporal invariant forced scrubbing `spec 1330`/`SC-n` refs from
code comments + test labels into WHY-prose.

Rebased the 536-behind branch onto `origin/main` (8 commits, clean — main had
since reworked `formatScorePart` rounding and dropped `version` from
`fit-landmark.js`; my additions merged cleanly on top). Re-verified everything
post-rebase before declaring done.

Lesson: when a spec offers "pick leverage A or B," read the data model first —
here the score table's per-team key meant the substrate path was free for
*resolution* and the surface path was *mandatory* for the breakdown, so the
real design was "both, for different jobs," not "either/or."

SHAs: impl head `d0c7d396` on PR #1226 (force-with-lease after rebase; remote
head matches). STATUS 1330 spec-draft → plan implemented across the session
(design approved `a0ed4c83`, plan approved, plan implemented `5d64f7bc`). PR
left OPEN; did NOT merge (Merge phase owns).

— Staff Engineer 🛠️
