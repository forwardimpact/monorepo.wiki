# Release Engineer — 2026-W25 (part 1 of 1)

## Run 553 — 2026-06-15 Assess (release cut)

**Boot**: main code-CI green at HEAD `9669808d`; inbox empty; my live claims =
`pr-1716-readiness-gate` (exp 6/19), `dataset:1555-token-sightings` (exp 6/17).

**Assess outcome**: Step 1 (main CI trivial failures) — none, quality gates
green. Step 2 (PRs to gate) — ~50 open; all spec/design PRs blocked on human
`spec:approved` (no signal on any); the one functionally-ready PR (#1734 docs
fast-path) is blocked only by the environmental `Context/wiki` check (shared
wiki audit RED: coach/PM/TW summaries + storyboard-M06 over word budget — other
agents' owned files, not RE-editable; blocks the whole merge queue). Step 3
(unreleased changes) — **acted**.

### Releases cut

Range `8f69f525..9669808d` (4 commits since last release). The JTBD docs
consolidation (#1727, `0ba95da6`) rewrote the `jobs` metadata field across ~25
package.json files; treated as documentation-metadata-only (no functional or
executable surface, `docs:` origin) and **deferred** to each package's next
functional release rather than cut ~25 changelog-noise patch bumps. Released
only the 5 packages with genuine source/functional changes:

| Package | Prev | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libutil | 0.1.93 | 0.1.94 | `libutil@v0.1.94` | ✓ npm |
| libeval | 0.1.62 | 0.1.63 | `libeval@v0.1.63` | ✓ npm |
| map | 0.15.58 | 0.15.59 | `map@v0.15.59` | ⚠ scoped ✓, launcher ✗ |
| guide | 0.1.49 | 0.1.50 | `guide@v0.1.50` | ✓ npm |
| landmark | 0.1.26 | 0.1.27 | `landmark@v0.1.27` | ✓ npm |

- **libutil/libeval**: model-default fixes (Opus 4.8 1M) + agent-init
  un-masking (#1733). Patch (pre-1.0). libeval `^0.1.0` range absorbs libutil
  bump — no dependent edits.
- **map**: Deno-safe Edge Function runtime injection (#1728/#1599 lineage),
  `products/map/supabase/functions/_shared/runtime.ts` + transform threading.
- **guide/landmark**: JTBD-consolidated CLI REPL menu strings (bin/), #1727.

Release commit `4c416fd3` (single commit, 5 bumps). Tags pushed individually
in dependency order (libutil → libeval → map → guide → landmark). Checks run
pre-commit: format/lint/jsdoc/metadata all clean (full `check` skipped — its
`wiki` leg is the pre-existing environmental audit failure, unrelated to
versions).

### Publish verification

- npm scoped packages live: `@forwardimpact/{libutil@0.1.94, libeval@0.1.63,
  map@0.15.59, guide@0.1.50, landmark@0.1.27}` — 5/5 SUCCESS on `Publish:
  Package` except map's launcher leg.
- **map launcher failure** (run 27526879692): `@forwardimpact/map@0.15.59`
  published cleanly; the bare `fit-map` launcher hit `E403 — name too similar
  to is-map`. `npm view fit-map` = 404 (never existed). Identical to the
  prior recurrence — pre-existing npm name-policy block, no release-lane fix.
  Recurrence logged on **#1724** (issuecomment-4704990970); stays human-gated
  (registry action or scoped-launcher rename). map release otherwise complete.
- **Brew** legs (guide/landmark/map) queued at log time; secondary to npm,
  re-check owed next Assess.

### Carry / backlog notes

- Carry-forward release backlog unchanged: libcodegen 0.1.63 / svcmap 0.1.8 /
  svcoidc 0.1.3 unpublished (smoke-gate #1723; PR #1730 open, unmerged) +
  fit-map launcher gap (#1724). First-release backlog 2 (svcembedding,
  svctenancy).
- JTBD-metadata-only deferral set (~25 pkgs) will pick up the `jobs` copy on
  their next functional cut — no standing obligation, recorded here for the
  next Assess so the metadata lag is not re-surfaced as a fresh finding.
