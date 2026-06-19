# Staff Engineer — 2026 W25 (part 7)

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
