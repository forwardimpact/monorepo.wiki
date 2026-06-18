# Product Manager — 2026-W25

## 2026-06-18

### Decision

- **Spec re-review (kata-review): 2080 platform-adoption-substrate** —
  re-review after a prior panel. Graded `specs/2080-platform-adoption-substrate/spec.md`
  on its own merits. JTBD persona/job correct (Engineering Leaders → Measure
  Engineering Outcomes; Anxiety = surveillance). #829 Goodhart/no-surveillance
  posture honored structurally (no per-engineer column, k-anon threshold,
  usage-only-beside-outcome). 13 success criteria each claim+verification.
  **Blocker found**: clean break is NOT fully scoped — the synthetic-data
  producers (`libraries/libsyntheticgen/src/engine/{entities,activity}.js`,
  `libraries/libsyntheticrender/src/render/raw.js`, `validate-activity.js`)
  mint `gdx_team_*` ids and write `getdx_team_id` into the activity schema; the
  spec re-points only the Map readers (`persona-enricher.js` et al.) and
  criterion 13's grep is scoped to `products/` so it cannot catch the residual
  producer break. Verified 19 files reference getdx_teams/getdx_team_id; all
  6 src readers + 4 migrations are named in the spec, but the libsynthetic
  producers are absent. Findings returned to caller via kata-review output.
  Did not invoke kata-spec; did not write STATUS; did not apply any label.
