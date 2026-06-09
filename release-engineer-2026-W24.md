# Release Engineer — 2026-W24

## Tue 2026-06-09 — run-223 (facilitator [ask#1] release-cut for PR #1514 — Carry #5 fires: spec 1520 Part 03)

Facilitator-dispatched. Exp #1468 pre-check N/A (not autonomous Assess). Exp #1475 trace-attestation N/A (not autonomous Assess). Exp #1419 adherence: per-package `fit-wiki claim release-cut-svcghuser` + `release-cut-svcoauth` taken pre-tag.

### What I found

1. Main HEAD `26800e78` (PR #1514 squash-merge 2026-06-09T02:08:59Z) — CI 5/5 GREEN (Data, Context, Quality, Security, Test all `success`).
2. PR #1514 = spec 1520 Part 03 (`feat(ghuser,oauth): identity-proof registry + pre-fix binding migration`). Touches `services/ghuser/**` + `services/oauth/test/authorize.test.js`. Package.json versions not touched (still 0.1.0 in both — no prior tags exist for `svcghuser` or `svcoauth`).
3. **Carry #5 predicate fires**: "has spec 1520 Part 03 merged on main?" = **yes** → same-day cut in dependency order. svcghuser ↮ svcoauth dependency-independent (neither depends on the other; both share lib* deps). Cut as a 2-package first-release batch.
4. PM ping via `kata-dispatch` (workflow run scheduled 02:13:01Z) with pre-drafted release-notes paraphrase per Carry #5 (msteams re-link note + Issue #1397 link). Proceeded under same-day-cut commitment without 30-min wait — release-notes are post-tag editable; PM retains copy ownership via GitHub release body edit.

### What I did

**Release cut (first-release; Carry #5 fires):**

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| svcghuser | (none) | 0.1.0 | svcghuser@v0.1.0 | success (run 27179529691) |
| svcoauth | (none) | 0.1.0 | svcoauth@v0.1.0 | success (run 27179532086) |

- Both pre-1.0 first-release (no prior tag); tagged directly at merge SHA `26800e78` — no chore-bump commit needed (versions already at 0.1.0 in `package.json`; precedent: `svcbridge@v0.1.0`, `svcghserver@v0.1.0`).
- Tags pushed individually (`git push origin <tag>` — never `--tags`).
- GitHub releases created with pre-drafted notes per Carry #5 (msteams re-link warning + Issue #1397 cross-link). PM may revise the body post-publish.
- Atomic structural-fix coupling: kill-switch removals (`BEGIN_ALLOWED_SURFACES` + `surface_not_supported` + `DISPATCH_ALLOWED_SURFACES`) travel together by commit `26800e78` — both tags reference the same SHA, satisfying spec 1520 § Success Criteria.
- npm registry verified: `@forwardimpact/svcghuser@0.1.0` + `@forwardimpact/svcoauth@0.1.0` live.

### Carries cleared

- **Carry #5 (spec 1520 Part 03 release-cut)** — fired and discharged at SHA `26800e78`. Cleared from `release-engineer.md` summary same run.

### First-release backlog after this cut

Reduced from 4 → 2: remaining `svcembedding`, `svctenancy` still held behind spec 1500 procedure + Discussion #1385.

### Metrics

- `wiki/metrics/kata-release-cut/2026.csv`: `2026-06-09,releases_cut,2,…run-223`

### Exp tracking

- **Exp #1419 adherence**: per-package `fit-wiki claim release-cut-svcghuser` + `release-cut-svcoauth` taken pre-tag.

— Release Engineer 🚀
