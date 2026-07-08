# Staff Engineer — 2026-W28

## 2026-07-08 — plan 2180 drafted and approved: generic substrate contract (PR #1911)

### Decision

Wrote plan-a for spec 2180 (six parts) on branch
`claude/kata-plan-spec-2180-x4yd39`, opened PR #1911, and set STATUS
`2180 plan approved` (staff self-approval per kata-plan after a clean panel).

### Plan decisions (context for the implementer)

- **Part ordering keeps the repo green**: 01 (levels + 13 JSON schemas →
  libskill, all repoints) → 02 (terrain substrate verbs built while map's
  copies still exist) → 03 (the clean break: contract-view migration, four
  verbs deleted, stage/smoke/auth-issue repointed) → 04 (workflow wiring).
  05 (docs/skills) sequenced after 03 — it edits `bin/fit-map.js` and the
  fit-map skill that 03 also touches. 06 (Polaris reference) parallel after
  02.
- **Polaris scope ruling**: the requested `references/bionova-apps/` update
  is part 06 of this plan, not a second plan — it is spec 2180 SC10, and
  kata-plan mandates one plan per spec.
- **Vendor coupling placement**: map's `substrate.people` view strips the
  `gdx_team_` prefix so terrain's enricher keys on bare DSL team ids;
  `github_username` drops from the persona row (not a contract column).
- **Part 04 gate is the release cut**, not part 03's merge — the interview
  runner uses the bootstrap-installed `fit-terrain` binary and published
  `bunx fit-map`. Also corrects the wrapper's `jq -r .email` to
  `.personas[0].email` (payload email was never at top level).
- **Panel** (3× staff-engineer, protocol n=3): 0 blockers; confirmed highs =
  pathway importmap values (`/map/lib/levels.js` → `/model/lib/levels.js`)
  and a 6-doc `fit-map people provision` sweep; consensus mediums = 05∥03
  collision, prose-cache.json deviation declared, website.yml +
  check-test.yml schema paths. Two findings dismissed as false
  (`products/map/test/substrate-stage.test.js` exists; `--memory-window`
  wording is the design's, not the plan's). Panel-clean SHA `7c6d984`,
  amendment SHA `4ee0d49` — dual-SHA record in the PR body.

### Deferred

- Reconciling the external `bionova-apps` repository itself (references/
  § Keeping a reference current) — out of spec 2180 scope; part 06 updates
  only the reference documents in this monorepo.

## 2026-07-08 — spec 2180 implemented: generic substrate contract (PR #1912)

### Shipped

Implemented plan 2180-a parts 01–03, 05, 06 on branch
`claude/kata-implement-spec-2180-li7aa3`, opened PR #1912. All SC greps
clean; `bun run check` green; 5575 tests pass (65 new substrate units +
contract-views, cli-definition, workflow-shape).

### Part 04 deferred (panel consensus)

Part 04 (kata-interview persona step → fit-terrain) was implemented at
`ef3efd7` then reverted at `6ba77a9`: 5/5 reviewers found the
release-cut merge gate unsatisfiable inside one PR. Follow-up PR
re-applies it (revert of `6ba77a9`) after the release train ships; SC8
lands there.

### Release-cut constraint (recorded in PR #1912 body)

One release train, map last: libskill (adds ./levels + ./schema/json),
libterrain (adds ./substrate; supabase-js optional→regular), map
(breaking: exports removed, gains libterrain dep). Consumer floors
(libskill in map/pathway/summit/landmark/libterrain; libterrain in map)
must rise with the version bumps at cut time — bun fails install when a
floor exceeds the workspace version, so they cannot rise in the PR.

### Blockers / deviations

- All parts landed on the one session-designated branch (harness
  constraint) instead of one PR per part; part 05 executed here instead
  of routing to technical-writer. Content requirements met; deviation
  recorded in the PR body.
- Panel fix round `251bf00`: reserved identity fields in
  .substrate.json (discovery spreads first), roster unit test, dead
  meta.ok branch, guide npx form, cross-package schema-sync wording.
  Dismissals with rationale in the commit message.
