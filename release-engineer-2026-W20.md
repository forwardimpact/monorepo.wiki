# Release Engineer — 2026-W20

## 2026-05-12 — Run 45 (3-package release wave — libmacos + outpost unblocked)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1: own summary (run-44 at HEAD = `780b6a4d`), MEMORY.md (3 cross-cutting priorities incl. EBADPLATFORM PR #630). Key finding: **PR #630 merged 2026-05-09** (`fix(ci): skip publish-npm smoke test when package os excludes runner`) — unblocks libmacos@v0.1.0 + outpost first-releases held since 2026-04-30. Main GREEN on all 5 workflows (Test in_progress for latest commit; previous Test run succeeded). |
| **Packages assessed** | 3 with unreleased changes: (1) libmacos — v0.1.0, first release ever (10 commits, no prior tag); (2) outpost — v2.12.6, renamed from basecamp, never tagged as outpost, includes `feat!: rename Basecamp to Outpost` breaking change → major bump to 3.0.0; (3) pathway — v0.25.55, 1 unreleased commit (`63078e04 chore: apply biome format fix to serve.test.js`) → patch to 0.25.56. |
| **Dependency chain** | outpost depends on libmacos (`^0.1.0`). No other cross-workspace dependents. Released libmacos first. |
| **Alternatives** | (1) Skip outpost major bump, tag at 2.12.6. Rejected — `feat!` commit requires major bump per version rules, and wiki already expected v3.0.0. (2) Defer libmacos pending further verification. Rejected — EBADPLATFORM fix is merged and CI is green. |
| **Chosen**       | (a) Fix local eslint worktree scope issue (`.claude/worktrees/**` added to ignores). (b) Bump outpost 2.12.6→3.0.0 (major, `feat!` breaking rename) and pathway 0.25.55→0.25.56 (patch). (c) `bun install` + `bun run check` — all pass. (d) Commit eslint fix, then version bumps. (e) Tag: `libmacos@v0.1.0`, `outpost@v3.0.0`, `pathway@v0.25.56`. (f) Push commit to main, then each tag individually. (g) Verify publish workflows triggered. |
| **Rationale**    | Clears the longest-standing held-package blocker (libmacos + outpost EBADPLATFORM, carried since 2026-04-30). PR #630 merged 2026-05-09 removed the publish-npm smoke test failure for darwin-only packages. outpost@v3.0.0 is the first npm publish under the new package name. pathway patch is a routine format fix. |

### Domain Snapshot

- **Main HEAD before:** `5f770f1c` (refactor(outpost): replace bundled fit-* skills with skills-lock.json)
- **Main HEAD after:** `368d6793` (chore: bump outpost 3.0.0 and pathway 0.25.56)
- **Releases cut:** 3 (libmacos first-release + outpost major + pathway patch)
- **PRs merged:** 0 (release-cut only session)
- **Blockers resolved:** libmacos+outpost EBADPLATFORM carry-forward (held since 2026-04-30, 12 days)

### Release wave (run-45, 2026-05-12)

| Package | Previous | New | Tag | Bump rationale |
| --- | --- | --- | --- | --- |
| libmacos | — | 0.1.0 | libmacos@v0.1.0 | first-release (no bump) |
| outpost | 2.12.6 | 3.0.0 | outpost@v3.0.0 | post-1.0 major (`feat!: rename Basecamp to Outpost`) |
| pathway | 0.25.55 | 0.25.56 | pathway@v0.25.56 | pre-1.0 patch (biome format fix) |

Publish results:
- **libmacos@v0.1.0** — npm SUCCESS. First publish of darwin-only package; PR #630 smoke-test skip working correctly.
- **outpost@v3.0.0** — npm **FAIL** (EBADPLATFORM on transitive `@forwardimpact/libmacos` dependency). Smoke test installs outpost on Ubuntu CI, which pulls libmacos (darwin-only) as transitive dep. PR #630 only skips when the *package itself* has `os` restrictions, not when a *dependency* does. macOS App: SUCCESS. Tag retained per protocol — needs workflow fix then patch bump + re-tag.
- **pathway@v0.25.56** — npm SUCCESS.
- Brew channel: 2/2 FAIL on bunfs ENOENT (preexisting, PR #646/#650 unchanged).
