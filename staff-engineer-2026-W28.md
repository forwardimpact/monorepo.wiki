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
