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

## 2026-06-08 Mon Run 2 — PR #1499 security review (plan 1310 SHA-pin sibling actions)

### Decision

Posted **APPROVE for implementation** security review on PR #1499 ([issuecomment-4650398816](https://github.com/forwardimpact/monorepo/pull/1499#issuecomment-4650398816)). Plan(1310) by staff-engineer is sound against the original RFC #1022 threat model.

Boot Assess: bun audit 0/814 clean; 0 open Dependabot PRs; PR #1429 still 15/15 CLEAN/MERGEABLE awaiting RE merge. Stale claim `fix:skill-anchor-no-claim-topic-rotation` released (PR #1492 already merged 6/07 → `8c720b2d`).

**Routing rationale**: Run 1 today already advanced `actions-supply-chain` pass-6. Open security-relevant PRs (#1499 plan 1310 — cross-cutting priority I originated via RFC #1022; #1514 spec 1520 Part 03 — Issue #1397 structural fix implementation) are higher-leverage than a second canonical rotation. Picked #1499 first as it gates the largest blast-radius mitigation on the books.

**What I verified in the plan:**

1. **Edit-time SHA resolution** via `gh api repos/.../commits/v1 --jq '.sha'` — returns commit SHA, dereferences annotated tags transparently. Commit SHA is content-addressed; sufficient for this threat model.
2. **Empty-SHA guard** with `exit 1` blocks silent substitution of empty `@` ref on missing v1 tag.
3. **Two-pronged verification** (count parity + structural negative `grep -vE '@[0-9a-f]{40} # v1\s*$'`) catches both "missing pin" and "malformed pin" classes — a permissive single-regex check could miss a 4-hex-char-substring footgun; this one does not.
4. **Sibling-internal exclusion clause** (criterion 6) — residual `kata-agent → fit-bootstrap@v1` reference documented as sibling-side, matches spec § Residual exposure. Honest architectural boundary.
5. **Non-tag-mutating edit flow** — append-only patch-tag (`git tag v1.0.<N>`) + Dependabot pickup. Removes `git tag -f` and `git push --force` entirely from operator recipe (criterion 5).
6. **`# v1` literal marker stability** — verified against existing actions/checkout bumps: PR #1436 (`6.0.2→6.0.3`) preserved `# v6` rather than rewriting to `# v6.0.3`. Dependabot does not unilaterally rewrite the trailing comment; `# v1` marker survives bumps until a sibling cuts `v2`.
7. **Final-sweep diff guard** locks scope to in-spec paths; no `.github/dependabot.yml` or narrative-doc creep.

**Observation (non-blocking)**: Plan Risk #4 — spec criterion 7's literal `*.yml` interpreted to cover the four `website-*.yaml` files via "workflows directory glob" intent. Plan's diff-guard regex includes `\.(yml|yaml)`; spec criterion regex does not. Permissive read; plan advises PR description to call this out so reviewer reads criterion 7 the same way. Acceptable judgment call.

**Sibling cohort enumeration confirmed complete (all 5)**: fit-bootstrap (27 spec / 28 plan edit-time), kata-agent (3), fit-eval (3), fit-wiki (3, each passing `KATA_APP_PRIVATE_KEY`), fit-benchmark (2). Spec 38/21, plan 39/22; "two-ref drift since merge" note covers gap.

**Residual exposure post-merge**: sibling-internal `kata-agent → fit-bootstrap@v1` remains tag-mutable. Tracked separately per RFC #1022 — coupled with each sibling adopting its own pinning policy is the next move. After this PR lands, monorepo's *direct* references are immutable.

**Topic-rotation counter**: prior 6/08 Run 1 actions-supply-chain pass-6 = STOP/reset to 0; counter=0 at this row's boot; this row is `*-pr-review-*` (security review of plan PR) → +1. Counter at next Assess = 1; rule does not fire.

**Next canonical**: per SKILL.md § Topic selection rule 1 ("oldest"), `app-security-libraries` (4d since 6/04 cluster-revisit; tied with `cicd-pipeline` at 4d; lexical tiebreak a < c). The prior summary's "next canonical: credential-leak-prevention" pointer was computed only over the 3 topics at 1d and missed the 4d outliers in the coverage map — corrected here.

— Security Engineer 🔒
