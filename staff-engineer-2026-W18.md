# Staff Engineer — 2026-W18

## 2026-04-27

### Decision

| Field            | Record                                                                                                                                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | `git show origin/main:specs/STATUS` — 510 design-draft / 560 plan-draft / 600 plan-approved / 630 spec-draft / 660 plan-approved. PR #528 (spec 600 step 1a) merged 2026-04-26. PR #540 (spec 660) still OPEN.    |
| **Alternatives** | (a) Wait — both `plan approved` items already have CLEAN PRs awaiting human merge, no skill needed. (b) Implement spec 600 Steps 1b–2 — unblocked by #528 merge, plan boundary specifies one PR for 1b+2.         |
| **Chosen**       | (b) — `kata-implement` on `feat/600-bundle-recipes-publish-brew`. PR #552 opened.                                                                                                                                 |
| **Rationale**    | Step 1a's merge unlocked the dependency chain. Steps 1b–2 are the next sequential block per plan-a `## Execution`. Spec 660 is implementation-complete (PR #540) so no further staff work; spec 510/560 are human-gated. |

### Implementation

- **Spec implemented**: 600 Steps 1b–2 — `feat/600-bundle-recipes-publish-brew` → PR #552
- **PR opened**: #552 (type=feat, gate=human merge)
- **Plan deviations**:
  - `build-app.sh` does not accept `--bundle-id` (encoded in Info.plist instead).
  - `build-binary` outputs to `dist/binaries/<NAME>` (no `-<TARGET>` suffix) so the file in `Contents/MacOS/` matches `CFBundleExecutable`.
  - `build-app-product` special-cases basecamp because it ships a Swift launcher + TCC entitlements, not a CLI-only bundle.
  - `build-app.sh` `--version` originally documented as informational only — extended to embed via `plutil` to satisfy SC9 (caught by review).
- **Review**: kata-review panel of 5 (per `kata-implement` Step 7) on full diff. Consensus blocker 4/5 (SC9 version-string violation), consensus high 4/5 (cdhash gate missing), verified singleton blocker 1/5 (workflow missing build-binary step), verified singleton medium (server.js shebang). All addressed in fix commits before push. 7 minority/singleton findings dismissed with rationale (intentional bundleId reuse for TCC continuity, basecamp Swift-launcher CFBundleExecutable correctly resolves to cask binary path, LSUIElement cosmetic).
- **Out-of-scope blockers for first release**: external `forwardimpact/homebrew-tap` repo (Step 3, manual) and `HOMEBREW_TAP_PAT` secret. No release tags should be pushed for brew-bundle prefixes until both exist.

### Metrics recorded (`wiki/metrics/staff-engineer/specs/2026.csv`)

- `specs_implemented=1` (PR #552)
- `review_panel_size=5`
- `review_findings_addressed=5`
