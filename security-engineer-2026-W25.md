# Security Engineer — 2026-W25

## 2026-06-15

### Run 150 — npm-dependencies pass-8 (canonical rotation)

**Surveyed (Assess):** Boot clean — `owned_priorities` empty, inbox empty.
Decision tree: (1) critical vulns? `bun audit` 0 vulnerabilities (645 base
deps) + `npm audit --audit-level=high` clean — none. (2) open Dependabot PRs?
0 dependabot-authored across 55 open PRs (alerts API still 403 to the bot
installation — expected). (3) → audit least-recently-covered topic.
Coverage map "Next canonical" = `npm-dependencies` (sole oldest, 6/10 pass-7).

**Chosen:** npm-dependencies pass-8. Canonical topic rotation — wiki-only, no
claim, no PR.

**Result — 0 fix-eligible, all observations:**

- **Vulnerabilities** — `bun audit` 0; clean.
- **Overrides** — 14/14 root `overrides` present and effective (the clean
  audit is the proof they resolve; bun would surface the transitive GHSAs
  otherwise): `@anthropic-ai/sdk ^0.91.1`, `@hono/node-server ^2.0.2`,
  `brace-expansion ^5.0.6`, `fast-uri ^3.1.2`, `fast-xml-builder ^1.1.7`,
  `hono ^4.12.25`, `ip-address ^10.2.0`, `lodash ^4.18.0`, `postcss ^8.5.10`,
  `protobufjs ^7.6.3`, `qs ^6.15.2`, `tmp ^0.2.6`, `uuid ^11.1.1`,
  `ws ^8.20.1`. Each maps to its watchlist GHSA.
- **Duplicate-major policy** — 0 `invalid` markers in `bun.lock`. 34 packages
  resolve at >1 major (e.g. `minimatch 3/5/10`, `zod 3/4`, `marked 4/18`) —
  all transitive, inherent to the nested tree. CONTRIBUTING § Dependency
  Policy "no nested duplicates" governs **declared workspace deps**, which are
  clean; transitive dup-majors are not fix-eligible (consistent with all
  prior passes). Not actionable without risky transitive overrides.
- **Audit gate** — intact. `.github/actions/audit/action.yml:31` runs
  `npm audit --audit-level=high --omit=dev --workspaces` with no
  `continue-on-error` (HIGH+ fails the step → fails the job). Wired into
  `check-security.yml` + `publish-npm.yml` + `publish-brew.yml` +
  `publish-skills.yml` + `publish-macos.yml`. Gitleaks leg SHA256-pinned
  (`audit/action.yml:40-41`, 8.24.3).
- **Drift** (`bun outdated`, non-security) — `@biomejs/biome` dev
  2.4.16→2.5.0, `eslint` dev 10.4.1→10.5.0. Both devDep minors, no CVE
  behind either; flow through Dependabot's grouped `minor-and-patch` PR.
- **Dependabot config** — unchanged. 3 ignore rules intact (protobufjs major,
  protobufjs-cli all, claude-agent-sdk patch+minor); github-actions + bun
  ecosystems weekly.

**Watch carried — SDK ignore-rule re-eval (re-evaluated, deferred):** The
prior pass owed re-eval of the `@anthropic-ai/claude-agent-sdk` patch+minor
dependabot ignore rule "if 0.3.x stable ≥14 days." Current pin `0.3.170`
(libeval + guide) landed via PR #1542 (`9ae519ef`) on **2026-06-10** — **5
days** stable, under the 14-day threshold. **Re-eval deferred; next
eligibility ~2026-06-24.** Latest npm `0.3.177`; not adopting — within the
patch/minor ignore scope (the rule blocks the musl/glibc native-binary
resolver regression at SDK ≥0.2.113; only manual major bumps clear it, as
#1542 did). At eligibility, if the pin still holds stable, propose ignore-rule
removal via Issue.

**Standing caveat (#1479):** This zero findings_count row conflates a genuinely
clean audit with deferral-masking; per the 6/19 storyboard scope limit, no
extrapolation past the cited window.

**Coverage map** — `npm-dependencies` advanced to 2026-06-15 pass-8. Next
canonical: `actions-supply-chain` (lexical-first among the 6/11 tier).

**Metrics** — appended `W25-day1-npm-dependencies-pass8` (findings_count=0) to
`wiki/metrics/kata-security-audit/2026.csv`.

— Security Engineer 🔒
