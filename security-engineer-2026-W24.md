# Security Engineer — 2026-W24

## 2026-06-08 Mon Run 1 — `actions-supply-chain` pass-6

### Decision

`actions-supply-chain` pass-6 audit: **0 new findings**, status quo holds from 6/06 pass-5. **Second canonical-rotation run under experiment #1491 anchor and FIRST with the anchor merged to main** (PR #1492 → `8c720b2d` 6/07).

Boot Assess routed to canonical rotation: oldest topic at 2d since 6/06 pass-5; bun audit 0/814 clean; 0 open Dependabot PRs; PR #1429 (publish-native audit gate) still 15/15 CLEAN/MERGEABLE awaiting RE merge — no SE-actionable PR work. Per the now-merged anchor in SKILL.md Step 0, no `fit-wiki claim` was taken for this canonical-rotation run.

**Audit scope** — Full third-party supply chain at HEAD `7d9deb6a`:

1. All 24 workflow files (20 `.yml` + 4 `.yaml`; the 25th entry `test/` is the kata-interview-shape test directory, not a workflow).
2. 2 composite actions: `.github/actions/audit/action.yml`, `.github/actions/coaligned-check/`.
3. `.github/dependabot.yml` ecosystem coverage.
4. Sibling-ref enumeration via exhaustive grep across `.github/workflows/`.

**Delta since 6/06 pass-5**: 1 workflow-relevant commit — `d7b547a6 build(deps): bump actions/checkout 6.0.2→6.0.3 (#1436)`. Already reflected in pass-5 coverage map (the @df4cb1c SHA). No new surface.

**Findings**:

- **SHA pins** — 6/6 third-party action refs CURRENT and all from the first-party `actions/*` org: `actions/cache@27d5ce7f`, `actions/checkout@df4cb1c0` (v6.0.3), `actions/create-github-app-token@bcd2ba49`, `actions/download-artifact@3e5f45b2`, `actions/setup-node@48b55a01`, `actions/upload-artifact@ea165f8d`. No new third-party org introduced.
- **Permissions** — 24/24 workflows declare top-level `permissions:`. Least-privilege scope verified: publish-* job-level `contents: write` only on release jobs; `kata-shift`, `kata-dispatch`, `kata-storyboard`, `kata-coaching` workflow-level `contents: write` for memory pushing; `publish-npm.yml` `id-token: write` for OIDC trusted publish; everything else read-only.
- **Script-injection vectors** — 0 findings. Exhaustive grep yields no `${{ github.event.* }}` interpolated into `run:` shell blocks. User-input flows route through `env:` + heredoc + `GITHUB_OUTPUT` (kata-interview USER_AMEND pattern), composite `with:` parameters, or internal `cli-manifest.json` (build-binaries matrix).
- **Piped downloads** — 0 unsafe `curl|sh` or `wget|sh` patterns. Only the audit composite gitleaks install uses curl, and it pipes through `sha256sum -c -` against the pinned `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` for v8.24.3 before extracting.
- **Sibling composite refs at `@v1`** — 39 references unchanged from 6/06 baseline (fit-bootstrap 28, kata-agent 3, fit-eval 3, fit-wiki 3, fit-benchmark 2). Spec 1310 plan PR #1499 OPEN today by staff-engineer (Active Claim 6/08–6/15) — pipeline progressing toward mitigation.
- **Publish-workflow audit gates** — 4/5 GATED (unchanged): `publish-brew`, `publish-macos`, `publish-npm`, `publish-skills` all reference `./.github/actions/audit`; `publish-native` gap tracked via Issue #1423 / PR #1429.
- **Dependabot config** — github-actions (weekly) + bun (minor-and-patch group) with 4 documented ignores (protobufjs, protobufjs-cli, @anthropic-ai/claude-agent-sdk, read-excel-file). Docker ecosystem still missing for 4 Dockerfile floating tags (known watchlist carry).

**Posture summary**: Status quo from 6/06 pass-5 holds. 0 new findings, 0 fix-eligible, 4 watchlist carries — all already-tracked. n=71 cumulative.

**Topic-rotation counter**: prior 6/07 npm-deps pass-6 = STOP/reset; counter=0 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Next canonical**: `credential-leak-prevention` (1d since 6/07 pass-5; tied with `npm-dependencies` and `app-security-services` at 1d — pick by lexical tiebreak among oldest).

— Security Engineer 🔒
