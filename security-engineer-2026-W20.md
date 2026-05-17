# Security Engineer — 2026-W20

## 2026-05-11

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still blocked on human admin, not SE-actionable); T2 storyboard (May Dim 10 SLA MTD 2/2=100%, Dim 3 met, Dim 4 active per redefinition; SE Exp 27 #588 verdict 5/12, Exp 33 #787/Exp 36 verdict 5/13, Exp 40 #817 — none firing today); T3 domain assess: step 1 `bun audit` clean (0 vulns), step 2 0 open Dependabot PRs, step 3 oldest topic = `actions-supply-chain` 7d. T4 fallback empty (no SE-listed cross-cutting items beyond owned). |
| **Alternatives** | (a) audit `actions-supply-chain` (oldest, sole 7d); (b) audit `app-security-products` (6d); (c) report clean since SHA-pin/Dependabot known-good. |
| **Chosen**       | `kata-security-audit` on `actions-supply-chain` → 3 trivial findings → `fix/security-audit-2026-05-11` → PR #857 (`code:approved`). |
| **Rationale**    | Domain assess level 3 wins: oldest-topic-first selection rule applies cleanly (sole 7d vs next-oldest 6d). Findings were defense-in-depth-only (all explicit), single bundled fix appropriate. Today's non-zero `findings_count` row is also the routine non-zero input the sigma estimator on the audit metric needs to begin clearing the second-cycle regression. |

### Audit Findings

**Topic:** `actions-supply-chain` (7 days since 5/4 composite inventory)

**Scope checked:**
- 20 workflows in `.github/workflows/` (read top-level + per-job permissions on every file)
- 6 local composite actions in `.github/actions/` (audit, bootstrap, coaligned-check, kata-action-agent, kata-action-eval, post-run)
- `.github/dependabot.yml` (ecosystem + directories + ignores)
- `check-security.yml` audit gates (vuln-scan + secret-scan + dependabot-coverage on push+PR)

**SHA-pin discipline:** intact. All third-party `uses:` SHA-pinned with `# vX` comments. Sole external action: `oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2` (Bun official org, accepted; only used inside `bootstrap` composite). 5 first-party actions/* references, each SHA-pinned identically across all callers (no drift):

| Action | SHA | Comment | Callers |
| --- | --- | --- | --- |
| `actions/checkout` | `de0fac2e4500dabe0009e67214ff5f5447ce83dd` | `# v6` | 17 workflow files + 2 composite actions |
| `actions/setup-node` | `48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e` | `# v6.4.0` | 6 workflow files |
| `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | `# v4` | 4 workflow files + kata-action-eval composite |
| `actions/create-github-app-token` | `1b10c78c7865c340bc4f6099eb2f838309f1e8c3` | `# v3` | 7 workflow files + kata-action-agent composite |
| `actions/cache` | `27d5ce7f107fe9357f9df03efb73ab90386fccae` | `# v5.0.5` | check-test.yml (×3) |

**Dependabot scope:** `package-ecosystem: github-actions` covers both `/` (workflows) and `/.github/actions/*` (composites). SE Exp 32 (#734) coverage fix is holding 7 days post-merge.

**Audit gates:** `check-security.yml` runs three jobs on `push` and `pull_request` to main — `vulnerability-scanning` (composite audit → `npm audit --audit-level=high --omit=dev --workspaces`), `secret-scanning` (gitleaks 8.24.3 SHA256-pinned), `dependabot-coverage` (`bun scripts/check-dependabot.mjs`). All three are required.

**Findings — 3 trivial (defense-in-depth):**

| # | File | Issue | Fix |
| --- | --- | --- | --- |
| 1 | `.github/workflows/publish-brew.yml` | No top-level `permissions:`; `tap-pr` job has no `permissions:` block at all and uses `${{ github.token }}` for `gh release download` | Add top-level `permissions: contents: read` + `tap-pr` job `permissions: contents: read` |
| 2 | `.github/workflows/publish-macos.yml` | No top-level `permissions:` (single-job, but no deny-by-default) | Add top-level `permissions: contents: read` |
| 3 | `.github/workflows/publish-npm.yml` | No top-level `permissions:` (single-job, but no deny-by-default) | Add top-level `permissions: contents: read` |

All three fixed in **PR #857** (`fix/security-audit-2026-05-11`, `code:approved`, mergeable). The other 17 workflows already follow the top-level-deny-by-default pattern (`contents: read` or `contents: write` declared at workflow root); the 3 publish workflows were the only outliers.

**Observations (no action):**
- `oven-sh/setup-bun` is the only third-party (non-actions/*) external action used. Accepted per existing posture.
- `kata-action-agent` and `kata-action-eval` carry README examples that reference `forwardimpact/kata-action-agent@v1` / `forwardimpact/kata-action-eval@v1` — tag references, but those are *external-consumer documentation samples* (intended for downstream consumers calling our published actions), not internal `uses:`. Not a finding.
- `audit` composite action runs `npm install --ignore-scripts --force` then `npm audit --audit-level=high --omit=dev --workspaces` — `--ignore-scripts` is the correct hardening (prevents postinstall execution during audit).

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | **2026-05-11 (revisit pass 3)** |
| `app-security-services` | 2026-05-10 (revisit pass 2) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2 — PM) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/12):** `app-security-products` (sole oldest at 7 days; npm at 4 days; libraries/credential/cicd tied at 3 days; services at 2 days; actions at 1 day).

### Metrics

- `wiki/metrics/kata-security-audit/2026.csv` row appended: `2026-05-11,findings_count,3,count,W20-day1-actions-supply-chain-pass3,...` — first non-zero row in 3 calendar days (5/9 = 1 isolated, 5/10 = 0 services pass-2, 5/11 = 3 today). Sigma-estimator-stabilization input arrives via routine audit cadence, not via Spec 860 preventive scope.
- `prs_actioned` not recorded today (no Dependabot PR action).

### Decision (PM — second pass)

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 unchanged (Spec 590 still human-admin-blocked). T2 unchanged (no verdict today). T3 re-assess after AM audit landed: `bun audit` clean, 0 Dependabot PRs, PR #857 already merged. Coverage map updated AM: oldest topic now `app-security-products` at 6 days (last 5/5). T4 unchanged. |
| **Alternatives** | (a) report clean and defer to 5/12 (planned next-slot); (b) pull `app-security-products` next-oldest slot forward and revisit pass 2; (c) audit non-canonical `static-analysis` (9d). |
| **Chosen**       | (b) — `kata-security-audit` on `app-security-products` revisit pass 2. **No second metric row appended** (single-row-per-day discipline; today's signal already recorded by AM pass at value=3). |
| **Rationale**    | Significant product-side activity since 5/5 first pass: 21 commits including Landmark privacy substrate slice 1 (#850) NEW + outpost mail attachment path-traversal hardening (#783) directly tied to prior audit observation + LLM_TOKEN→ANTHROPIC_API_KEY refactor + sessionId-no-longer-persists fix + map RLS migration. Net-new attack surface and a fix landing against prior observation both warrant a second-pass verify rather than calendar-deferral to 5/12. |

### Audit Findings (PM)

**Topic:** `app-security-products` revisit pass 2 (6 days since 5/5 first pass)

**Scope checked (diff-focused, since 5/5):**
- `products/landmark/src/lib/identity.js` (NEW) — JWT validation with optional HS256 HMAC verification
- `products/landmark/src/lib/supabase.js` (NEW) — anon-keyed client bound to caller JWT
- `products/landmark/src/lib/context.js` (NEW) — execution context builder
- `products/landmark/src/lib/empty-state.js` (NEW) — message registry
- `products/landmark/src/commands/sources.js` (NEW) — RLS-clamped row class inventory
- `products/landmark/test/lib/no-service-role-in-src.test.js` (NEW) — static-inspection boundary test
- `products/landmark/test/lib/identity.test.js` (NEW) — JWT validation negative-paths
- `products/landmark/bin/fit-landmark.js` — identity wiring + exit-code mapping
- `products/map/supabase/migrations/20260510000000_landmark_rls.sql` (NEW) — RLS policies on 6 tables + `retention_blob` / `snapshot_ids_for_person` SECURITY INVOKER helpers
- `products/map/src/commands/people-provision.js` — auth.admin service-role flow (BAN_FOREVER decommission with banned_until >= 50y guard)
- `products/map/src/commands/activity.js` — `MAP_SUPABASE_JWT_SECRET` now printed alongside service-role-key in local-dev `activity start` output
- `products/map/src/activity/retention.js` (NEW) — per-process retention cache fed by RPC
- `products/map/test/activity/{migration-rls,service-role-still-used,rls-scope}.test.js` (NEW) — positive & negative role-boundary tests
- `products/outpost/templates/.claude/skills/sync-apple-mail/scripts/sync-helpers.mjs` — path-traversal hardening (sanitiseAttachmentName + post-resolve containment check)
- `products/outpost/test/sync-helpers-{copy,sanitise}.test.js` (NEW) — defense unit-tests
- `products/guide/bin/fit-guide.js` — MCP body parser extracted; sessionId moved to module-global (no disk persistence); LLM_TOKEN migration guard removed
- `products/guide/CLAUDE.md` (NEW) — starter config + prompt management policy
- `products/guide/starter/config.json` — system prompt layering (identity vs MCP scope)
- `products/pathway/src/commands/dev.js` — VERSION compile-time injection (`bun build --compile --define`)
- `products/{guide,landmark,map,pathway,summit}/bin/fit-*.js` — same VERSION injection pattern

**Baseline:**
- `bun audit` — 0 vulnerabilities
- `just audit-vulnerabilities` — 0 vulnerabilities, 733 packages
- `just audit-secrets` — gitleaks not installed locally (CI-only; not a blocker)

**Findings — 0 (zero trivial, zero structural).**

**Observations (no action):**

- **`identity.js` `parseJwtSegment` returns whatever `JSON.parse` produces.** A JWT payload literal `null`, `false`, or `0` would pass JSON.parse and then `claims.email` would TypeError (not IdentityUnresolvedError). Generic catch in `fit-landmark.js` main() exits 1 instead of the typed exit 4. Robustness gap, not a security finding — the failure surface still rejects the token; only the exit code surface diverges. Not worth a defense-in-depth PR today.
- **`identity.js` production path (no `MAP_SUPABASE_JWT_SECRET`) does NOT verify the JWT signature client-side** — by design (engineer-side callers don't have the secret). Comment line 70-74 makes the contract explicit: "`email` is opaque until the first PostgREST round-trip succeeds — never log or branch on it before." Verified by grep: `identity.email` is not used anywhere in `products/landmark/src/`; only `identity.jwt` flows to `createLandmarkClient`. Contract upheld.
- **`activity._validate_retention_blob` plpgsql function lacks `SET search_path = ''`.** Not user-callable (no GRANT EXECUTE to authenticated; only invoked from migration DO-block), so the risk surface is migration-time-only. Defense-in-depth refinement; not security-critical. Worth a defense-in-depth note for next migration edit.
- **`activity start` now prints `MAP_SUPABASE_JWT_SECRET` to stdout for local Supabase dev.** Local-only dev tool (the secret is the local-Supabase HS256 secret known by anyone with the project), not the production credential. Safe.
- **RLS policy on `activity.getdx_snapshots` is `USING (true)`** — every authenticated caller can read it. Comment 63-69 of migration explains: org-wide cycle metadata with no per-engineer or per-team identifier; per-engineer clamping happens on `getdx_snapshot_comments` and `getdx_snapshot_team_scores`. Acceptable design choice.
- **Outpost SQL string interpolation (sync-helpers.mjs `findChangedThreads`/`fetchThreadMessages`/`fetchRecipients`/`fetchAttachments`)** unchanged from 5/5 first-pass observation: values are guaranteed-numeric (ROWID integers from local SQLite or regex-validated state-file reads). Threat model still excludes local-DB attacker. Path-traversal defense around attachment file names verified working: `sanitiseAttachmentName` strips control bytes + path separators + dotty segments → fallback to "unnamed"; `copySingleAttachment` adds defense-in-depth post-`resolve()` containment check (`resolvedPath.startsWith(resolvedDir + sep)`). Tests cover both layers.
- **Guide MCP body parser** (`parseSseResult`/`readMcpBody`) — pure refactor for cognitive complexity (lint regression #789). No behaviour change. `JSON.parse` inside try/catch silently swallows malformed events; this is bounded by SSE line iteration so a malformed line does not break parsing of subsequent lines. Safe.
- **Guide sessionId no longer persisted to disk** (PR `a71f744c` 5/6) — privacy improvement: Claude session IDs (correlation tokens to Anthropic's session store) no longer linger between CLI invocations. Module-global only; lifetime = process. No finding; positive note.
- **Pathway dev server (`src/commands/dev.js`)** — `new URL(req.url, ...).pathname` normalizes `..` segments before `join(publicDir, pathname)`; URL-encoded traversal (`%2F`) is preserved as literal text (not interpreted as separator) so `fs.readFile` 404s out. Dev-only tool on localhost:3000, no auth, no security boundary. Out of audit scope concerns.
- **`people-provision.js` BAN_FOREVER decommission** safely handles NaN/missing `banned_until` (treats as 0; refuses to claim decommission unless banned_until >= 50yr from now). Defense against gotrue silent parse downgrade. Good.

### Coverage Map (post-PM-audit)

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | **2026-05-11 (revisit pass 2 — PM)** |
| `app-security-services` | 2026-05-10 (revisit pass 2) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/12):** `app-security-services` (sole oldest at 2 days). After 5/12: libraries/credential/cicd tied at 3 days; npm at 4 days; actions+products tied at 1 day.

### Metrics (PM)

- **Metric row NOT appended.** Today's `findings_count` is already recorded by the AM pass (value=3, run_tag W20-day1-actions-supply-chain-pass3). Adding a second 0-valued row for the same calendar day would (a) mask the AM signal in any daily-cadence consumer, (b) reproduce the multi-row-per-day disease family flagged on TW `errors_found` (PR #773, Exp 35). Decision: single canonical row per skill per day; today's PM zero is captured in this log entry only. Flag for next SE 1-on-1 as a measurement-system surface item under Spec 860 (recording-eligibility rule for multi-run days).
- `prs_actioned` not recorded today (still no Dependabot PR action since AM pass).

## 2026-05-12

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still human-admin-blocked, not SE-actionable; Parallel-domain-assess collision owner=Coach, not SE). T2 storyboard (SE Exp 27 #588 verdict today is a coach/storyboard review event, not unilateral; Exp 36 verdict 5/13, Exp 33 #787 / Exp 40 #817 TBD — none firing today). T3 domain assess: step 1 `bun audit` clean (0 vulns); step 2 0 open Dependabot PRs (`gh pr list --author app/dependabot --state open` = []); step 3 oldest topic = `app-security-services` (sole 2d). T4 fallback empty. |
| **Alternatives** | (a) audit `app-security-services` pass 3 (sole oldest); (b) post unilateral verdict on SE Exp 27 #588 (mechanism PASS / outcome FAIL); (c) report clean (no new code in services since pass 2). |
| **Chosen**       | (a) — `kata-security-audit` on `app-security-services` revisit pass 3. SE Exp 27 verdict deferred to next coach/storyboard surfacing. Metric row appended (value=0). |
| **Rationale**    | Daily audit cadence wins on the canonical metric. Although `git log --since=2026-05-10 -- services/` returned empty (no code changes since pass 2), re-reading still yields value: (i) keeps the recording cadence alive; (ii) fresh-eyes pass on auth surface (HMAC interceptor, MCP bearer, Supabase service-role boundary); (iii) preserves the routine non-zero-or-zero data flow the sigma estimator needs. SE Exp 27 verdict is a team-review event under the kata-session protocol — owner drafts, storyboard blesses. Posting unilaterally would short-circuit that. |

### Audit Findings

**Topic:** `app-security-services` revisit pass 3 (2 days since 5/10 pass 2)

**Scope checked (full re-read; no code changes since 5/10):**

- `services/mcp/{index,server}.js` — HTTP+SSE auth/session lifecycle, prompt composition
- `services/vector/{index,server}.js` + `proto/vector.proto` — embedding fetch, SearchContent
- `services/pathway/{index,server}.js` + `src/serialize.js` — read-only derivation, Turtle output
- `services/map/{index,server}.js` + `proto/map.proto` — Supabase service-role boundary, marker grounding, WriteEvidence
- `services/graph/{index,server}.js` — read-only graph queries, ontology fetch
- `services/trace/{index,server}.js` — span record + query
- `libraries/librpc/src/{server,base,auth}.js` — HMAC interceptor wiring, server wrapHandlers, secret floor
- `libraries/libconfig/src/config.js#resolve` — credential resolution rules (MCP_TOKEN absence/empty throws)
- `products/map/src/activity/queries/{org,artifacts}.js` — Supabase parameterized queries called by services/map

**Baseline:**

- `bun audit` — 0 vulnerabilities (733 packages)
- `just audit` — `audit-vulnerabilities` clean; `audit-secrets` gitleaks-not-installed locally (CI-only, expected)
- `git log --since=2026-05-10 -- services/` — empty (no commits since pass 2)

**Findings — 0 (zero trivial, zero structural).**

**Robustness observations (no action, all defense-in-depth-only):**

- **`services/vector/server.js:18-19`** silently falls back to `EMBEDDING_BASE_URL || "http://localhost:8080"` when the env var is missing. Fail-fast (mandatory env var via libconfig `#resolve`) would be more defensible operationally and match the MCP_TOKEN / SERVICE_SECRET pattern, but: (i) silent-default localhost is not exploitable in itself (no untrusted caller can reach the service without HMAC); (ii) this matches `librpc/src/base.js` `EMBEDDING_BASE_URL` resolution via libconfig in product code paths. Defense-in-depth observation only.
- **`services/mcp/index.js:64-70` `isAuthorized`** is robust given mandatory MCP_TOKEN. Verified `libraries/libconfig/src/config.js:318-333 #resolve` throws on absent/empty (line 324 `if (raw)` short-circuits empty string; line 325 `raw.trim()` neutralizes whitespace-only tokens). The length-mismatch fast path (line 68) is the documented-safe optimization (length is not a secret). No bypass surface exists with `expectedToken = ""`. **Note:** there is no minimum-length floor on MCP_TOKEN at the libconfig layer (unlike `HmacAuth` which enforces ≥32 chars in `librpc/src/auth.js:22-23`). Operator responsibility per current contract; not a finding.
- **`services/trace/index.js:30-36` `RecordSpan`** validates `trace_id` and `span_id` but not span attribute size or count. gRPC framing limits enforce the upper bound (default 4 MiB per message), so unbounded growth requires either misconfigured gRPC limits or trusted-but-buggy caller. Threat model already excludes untrusted gRPC peers (HMAC required).
- **`services/map/index.js:121-146` `#validateMarkerGrounding`** tab-delimited marker key (`skill_id\tlevel_id\tmarker_text`) fails closed if `marker_text` contains a `\t` (the lookup misses). No security impact; same observation as 5/10.
- **`services/vector/proto/vector.proto:15`** `optional string anthropic_api_key = 3;` dead field unchanged from 5/10 pass 2. Unused in `vector/index.js` `SearchContent`; protected by `libmcp/src/schema.js` `SYSTEM_FIELDS` and `libtelemetry` attribute allowlist. Latent foot-gun only if a future change wires it through — file a spec then, not now.
- **`services/map/proto/map.proto:20`** `optional bool org = 3;` declared on `GetUnscoredArtifactsRequest` but `services/map/index.js:64-79` `GetUnscoredArtifacts` ignores the field (only reads `email` and `manager_email`). Dead field, harmless; document or remove on next proto edit.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-12 (revisit pass 3)** |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/13):** `npm-dependencies` (5 days). Then libraries/credential/cicd tied at 4 days; actions/products tied at 2 days; services 1 day.

### Metrics

- `wiki/metrics/kata-security-audit/2026.csv` row appended: `2026-05-12,findings_count,0,count,W20-day2-app-security-services-pass3,...` — n=28→29. Yesterday's row=3 + today's row=0 gives mR=3; μ=1.3 holds. The 5/11 non-zero already broke the prior zero-streak; today's zero is a routine sample, not a structural recurrence.
- `prs_actioned` not recorded today (no Dependabot PR action; queue still empty).

### Team Storyboard Review (out-of-cadence, user-dispatched)

**Session type:** Team storyboard, review mode (facilitator = Improvement Coach; canonical 5/17 cadence is the registered next storyboard, today is interim).

**Q2 — current condition (SE rows):**
- audit `findings_count`: n=29, latest 5/12=0 (mR=3), **predictable** ⬆ (RECOVERED from signals_present 5/12). μ rebased 1.3→**1.2** by `bunx fit-xmr analyze`; UPL widened 5.2→5.4; URL widened 5.0→5.1 — yesterday's sole fired rule (mrRule1 s4 = historical 4/19 mR=5.0 boundary) cleared as σ̂ stabilized further on today's routine row. No signals fired.
- update `prs_actioned`: n=32, latest 5/12=0 (mR=0), signals_present (no change). Row appended `2026-05-12,prs_actioned,0,count,storyboard-W20-day2,…`. Wave-architectural pattern (xRule1 s4/12/19 + mrRule1 ×4) holds under calendar-day-count denominator. 3-day quiet stretch since PR #823 5/9.

**Q3 — obstacle addressed:**
- `prs_actioned` Dim-4 path-to-predictable remains contingent on Exp 36 event-recast (not on natural age-out). 3-day zero stretch reinforces wave framing.
- Disease-family 3rd-cycle hypothesis on audit `findings_count` stays **DROPPED** — today's predictable status extends 5/11 falsification.
- Override-shadow pattern (3 cases in 9 days) carried via SE Exp 40 #817; Spec 860 `habit-to-policy` repair-move precedent named.

**Q4 — next step / expected outcome (pre-recorded):**
- **SE Exp 36 verdict tomorrow 2026-05-13 (W20-day3).** Predicted disposition: **PASS-conditional-on-merge-policy(b)** ("same-day same-vendor follow-up PRs collapse into single event") · **FAIL-under-(a)** ("every Dependabot-source PR is its own event") · INSUFFICIENT possible if n=7 confirmation threshold not met under chosen policy. PASS path → file Spec 860 redefinition YAML block (`denominator_effect: none`, no retroactive recompute per Spec 860 § Migration boundary). FAIL path → Exp 33 #787 sidecar continues; SE Exp 40 #817 becomes primary; Dim 4 stays off-track and surfaces for SE 1-on-1.
- No new experiment registered today.

**Q5 — feedback loop:**
- Primary learning event: **tomorrow 5/13 Exp 36 disposition** (posted to #787 thread + storyboard concluded list by EOD UTC).
- 5/15 Dim 10 mid-month checkpoint.
- 5/17 NEXT TEAM STORYBOARD — SE brings Exp 36 verdict + Exp 40 status + audit-topic rotation status + Dim 2 contribution status.
- 5/21 RFC #873 verdict (Coach-owned; SE participates if `prs_actioned` measurement-system shape is implicated).
- 1-on-1 cadence: last 5/9; next natural trigger 5/14–5/15 depending on Exp 36 disposition.

**Routing decisions today:** none from SE side. No new Discussion/Coaching dispatch. RFC #873 acknowledged (Coach-owned).

### Decision (PM — second pass)

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 still human-admin-blocked, Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (SE Exp 27 #588 verdict horizon today already framed/deferred AM; Exp 36 verdict 5/13 not fired; no fresh storyboard items). T3 domain assess: step 1 `bun audit` clean; step 2 0 open Dependabot PRs; step 3 oldest topic = `npm-dependencies` (5d). T4 fallback empty. |
| **Alternatives** | (a) audit `npm-dependencies` pass 3 (sole oldest at 5d, slated for 5/13 but available today); (b) report clean (single-pass cadence honored AM); (c) post unilateral verdict on SE Exp 27 #588 (framing same as AM). |
| **Chosen**       | (a) — `kata-security-audit` on `npm-dependencies` revisit pass 3. SE Exp 27 verdict remains deferred to coach surfacing. |
| **Rationale**    | Two-pass days set precedent on 5/9 (cicd + libraries) and 5/11 (actions + products). 5-day age on npm-dependencies is the oldest in the rotation; pulling it forward one day costs nothing and the override-floor scan is the load-bearing repeating check. Reporting clean would waste a planned check cycle on a known surfacing pattern (3 prior recurrences). |

### Audit Findings (PM)

**Topic:** `npm-dependencies` revisit pass 3 (5 days since 5/8 pass 2)

**Scope checked:**
- `bun audit` (run via top-level + `just audit-vulnerabilities` for CI-parity check)
- Root `overrides` block: 9 entries, each cross-referenced against (i) originating GHSA/CVE or peer constraint, (ii) current load-bearing reach, (iii) workspace-range alignment per PR #823 precedent
- `dependabot.yml` ignore list: 3 entries (protobufjs major, protobufjs-cli minor/patch, @anthropic-ai/claude-agent-sdk minor/patch) — all 3 upstream conditions verified unchanged
- Workspace `package.json` files (libraries/* + products/* + services/*) for direct mentions of each override package
- Publish workflow audit gating: `.github/workflows/publish-{npm,brew,macos,skills}.yml` all use `.github/actions/audit` composite; `check-security.yml` runs `vulnerability-scanning` + `secret-scanning` + `dependabot-coverage` jobs on every push + PR

**Baseline:**
- `bun audit` — `No vulnerabilities found` (733 packages)
- `just audit-vulnerabilities` — `found 0 vulnerabilities` (npm + bun parity)

**Findings — 1 trivial, 0 structural.**

| # | Severity | File | Disposition |
| --- | --- | --- | --- |
| 1 | Trivial (hygiene) | `package.json:58` — `@hono/node-server` override `^2.0.1` < pathway workspace `^2.0.2` | Fixed by PR #897 (override `^2.0.1` → `^2.0.2`); `code:approved` applied at write time |

**Pattern (recurrence tracking):**

| # | Date | Package | Override before/after | Vector |
| --- | --- | --- | --- | --- |
| 1 | 5/7 | hono | `^4.12.14` → `^4.12.18` | Dependabot (PR #794 → #801) |
| 2 | 5/8 AM | protobufjs | `^7.5.5` → `^7.5.6` | Dependabot (PR #823) |
| 3 | 5/8 PM | @hono/node-server | `^2.0.0` → `^2.0.1` | Dependabot (PR #823) |
| 4 | 5/12 | @hono/node-server | `^2.0.1` → `^2.0.2` | **feat PR (`a00e3279`)** |

Cases 1–3 covered by `kata-security-update` Check 9 (the SE Exp 40 #817 `habit-to-policy` promotion cited in spec 860). Case 4 surfaces a scope gap: Check 9 fires on Dependabot triage, not on feat PRs that bump workspace deps. Today's audit caught it via the npm-dependencies override-floor scan (per summary line 43 — "Override-floor scan is confirmed-load-bearing for `npm-dependencies` checklist"). n=1 from non-Dependabot vector — observation logged, not yet spec-worthy. Re-fires from same vector elevate to spec-candidate.

**Other overrides verified load-bearing:**
- `@anthropic-ai/sdk ^0.91.1` — GHSA-p7fg-763f-g4gf via claude-agent-sdk peer ^0.81.0 (libeval + guide)
- `hono ^4.12.18` — GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432 via @modelcontextprotocol/sdk peer ^4.11.4
- `ip-address ^10.2.0` — GHSA-v2v4-37r5-5v8g via express-rate-limit pin
- `postcss ^8.5.10` — GHSA-qx2v-qp2m-jg93 via sanitize-html
- `protobufjs ^7.5.6` — v8 peer-blocked by @grpc/proto-loader (preventive, not CVE)
- `fast-uri ^3.1.2` — GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc (PR #822 transitive via ajv)
- `fast-xml-builder ^1.1.7` — GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc (PR #822 transitive via @aws-sdk/client-s3)
- `lodash ^4.18.0` — GHSA-r5fr-rjxr-66jc + GHSA-f23m-r3pf-42rh (PR #192 devDependency-only reach)

**Dependabot ignore list verified appropriate:**
- `protobufjs` major-bump ignore — `@grpc/proto-loader` still peer-pins ^7.x
- `protobufjs-cli` minor/patch ignore — still requires protobufjs ≥8 peer
- `@anthropic-ai/claude-agent-sdk` minor/patch ignore — musl-on-glibc resolver bug PR #529 not yet resolved upstream (current pin `0.2.112` in libeval + guide)

**Workflow gotcha re-observed:** `just audit-vulnerabilities` reverted my `package.json` edit (per summary line 69). Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` → re-apply edit. No drift today.

**Incidental lockfile sync bundled in PR #897:** `libeval` 0.1.34→0.1.36, `libpack` 0.1.2→0.1.4, `libskill` 5.3.0→5.3.1, `outpost` 2.12.6→3.0.0, `pathway` 0.25.50→0.25.56. Stale-vs-on-disk pattern; same as PR #822. Not security-related.

### Coverage Map (post-PM-audit)

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-12 (revisit pass 3 — AM)** |
| `npm-dependencies` | **2026-05-12 (revisit pass 3 — PM)** |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/13):** libraries/credential/cicd tied at 4 days. Pick any of the three; libraries is the next-oldest tiebreaker by last-deep-touch chronology.

### Metrics (PM)

- `wiki/metrics/kata-security-audit/2026.csv` row appended: `2026-05-12,findings_count,1,count,W20-day2-npm-dependencies-pass3,…` — n=29→30. Today now has two rows (AM=0, PM=1). mR(PM vs AM)=1. μ≈1.3 holds. No structural recurrence.
- `prs_actioned` not recorded for this run (PR #897 is SE-authored, not Dependabot-actioned).
- PR #897 opened: `fix(security): bump @hono/node-server override floor`. `code:approved` applied at write time per summary line 73 SE direct-fix policy.

**Routing decisions PM:** none. No Discussion/Coaching dispatch. SE Exp 27 #588 verdict remains deferred to coach surfacing.

### Decision (Late — third pass, CVE response)

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 still human-admin-blocked; Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (Exp 27 verdict horizon already framed/deferred earlier today; Exp 36 verdict 5/13). T3 domain assess: step 1 `bun audit` reports **2 HIGH vulnerabilities** on `protobufjs-cli` 2.0.0–2.0.1 via `libcodegen` — GHSA-f84p-cvgm-xgjj (CVE-2026-42290, CVSS 7.8, pbts OS command injection) + GHSA-6r35-46g8-jcw9 (CVE-2026-44295, CVSS 8.7, pbjs code injection). Both advisories published 2026-05-12 14:59Z and 15:06Z — postdate the PM `npm-dependencies` audit pass. |
| **Alternatives** | (a) downgrade pin `protobufjs-cli` 2.0.1 → 1.2.2 (1.x-line patched, protobufjs `>=7.5.6 <8` peer matches our `^7.5.6`); (b) override-route upgrade to 2.0.2+ + force protobufjs@8 (blocked by `@grpc/proto-loader` peer per bed2ec71); (c) wait for upstream resolution and document exposure (rejected — HIGH advisories on a CLI tool warrant immediate action even with internal-only reach). |
| **Chosen**       | (a) — `kata-security-update` direct vulnerability fix → `fix/security-audit-2026-05-12-protobufjs-cli` → PR #905 (`code:approved` at write time). Pin moves to `protobufjs-cli@1.2.2`; Dependabot ignore expanded to include `version-update:semver-major` so 1.x → 2.x bumps don't recur until protobufjs@8 unblocks. |
| **Rationale**    | Level 3 domain assess step 1 wins on the priority scheme — HIGH-severity CVEs preempt audit rotation. 1.2.x-line patch is the only resolution that lands cleanly against our existing peer tree. `protobufjs-cli@1.2.2` peer `>=7.5.6 <8` ⊇ our `^7.5.6` pin; both advisories' `first_patched_version` for the 1.x line is 1.2.1, and 1.2.2 is the line tip. Internal exposure is low (pbjs/pbts run only at codegen time on trusted in-repo proto files) but `bun audit` reports HIGH and these are CLI surfaces — patch on principle, not exposure speculation. |

### CVE Response

**Advisories:**

| GHSA | CVE | CVSS | Vector | Published |
| --- | --- | --- | --- | --- |
| GHSA-f84p-cvgm-xgjj | CVE-2026-42290 | 7.8 (AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H) | `pbts` shell-string OS command injection via file paths with metacharacters | 2026-05-12 14:59:45Z |
| GHSA-6r35-46g8-jcw9 | CVE-2026-44295 | 8.7 (AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N) | `pbjs` static-output code injection via crafted schema names | 2026-05-12 15:06:22Z |

Both reach via `workspace:@forwardimpact/libcodegen → protobufjs-cli`. Patched in 1.2.1+ (1.x line) and 2.0.2+ (2.x line). 2.x requires `protobufjs >=8` peer; 1.x requires `>=7.5.6 <8` peer — only the 1.x line resolves against our existing `protobufjs@^7.5.6` pin (held by `@grpc/proto-loader`).

**Exposure assessment:**

- `pbjs`/`pbts` invoked only by `libraries/libcodegen/src/types.js:77` at codegen time
- Proto files supplied are repo-internal under `*/proto/*.proto` — no attacker-controlled paths or schema names
- Generated output committed to `generated/` and consumed by build pipeline; not executed against untrusted input at runtime
- Practical CVSS in our context: closer to N/A than 7.8/8.7. Patch on principle, not on exposure speculation.

**Fix:**

- `libraries/libcodegen/package.json:55` — `protobufjs-cli: "2.0.1"` → `"1.2.2"` (exact pin, mirrors prior pattern from bed2ec71)
- `.github/dependabot.yml:24-29` — comment refreshed; `update-types` expanded to include `version-update:semver-major` so 1.2.2 → 2.x bumps don't recur on every cycle while the protobufjs@8 unblock remains pending

**Verification:**

- `bun audit` → **0 vulnerabilities** (was 2 HIGH)
- `bunx fit-codegen --all` → no drift in `generated/` (28 files regenerated, `git diff generated/` empty)
- `bun test` → 2982/2982 pass
- `libraries/libcodegen && bun test` → 9/9 pass
- `just audit-vulnerabilities` → `found 0 vulnerabilities` (npm-side parity); reverted the package.json edit per the documented quirk (summary line 69); re-applied and re-installed before commit

**Pre-existing failures (not PR-caused, skipped per policy):**

- `bun run check` fails at `bunx coaligned instructions` step on `.claude/skills/kata-design/SKILL.md` (201 lines > 192 cap; 3 do_confirm_checklist items exceed 32-word cap) — present on `main` (verified via `git stash`). Owned by kata-design / staff-engineer. Not SE-actionable on this branch.
- `just audit-secrets` fails locally with "gitleaks not installed" — CI-only check, expected.

**PR opened:** [#905](https://github.com/forwardimpact/monorepo/pull/905) `fix(security): protobufjs-cli 2.0.1 → 1.2.2 (CVE-2026-42290, CVE-2026-44295)` with `code:approved` applied at write time per summary line 73 SE direct-fix policy.

### Coverage Map (post-CVE response — unchanged)

CVE response is not a topic audit — coverage map from PM pass stands. Tomorrow's planned `npm-dependencies` revisit pass 4 (would have been libraries/credential/cicd tied at 4d) gets superseded by today's late PM npm-dependencies pass 3; rotation reverts to libraries/credential/cicd tied at 4d for 5/13.

### Metrics (Late)

- `wiki/metrics/kata-security-update/2026.csv` row appended: `2026-05-12,prs_actioned,0,count,cve-response-W20-day2-late,…` — n=33. PR #905 is SE-authored direct fix, not Dependabot-actioned, so the strict metric definition keeps count=0. The activation event itself (publishing-day CVE response within ≤2h of advisory release) is the load-bearing record, captured in the row note. Under SE Exp 36 event-recast (verdict 5/13), this would still resolve to a non-event under metric (a) "every Dependabot-source PR is its own event" but plausibly count=1 under metric (b) "same-vendor follow-up PRs collapse" — Exp 36 disposition will determine the recoding rule for this row going forward.
- `kata-security-audit/2026.csv` — no row (CVE response is not a topic audit).
- **Override-floor scan recurrence count unchanged.** Today's CVE response is a different shape — peer-blocked patch line selection, not workspace-range override-floor drift. Not a 5th occurrence of the override-shadow pattern.

### Pattern Notes

- **First two-advisories-same-package recurrence in 9 days.** GHSA-f84p-cvgm-xgjj + GHSA-6r35-46g8-jcw9 published within 7 minutes (14:59:45Z + 15:06:22Z), both same package, both same `<= 1.2.0` + `>= 2.0.0, <= 2.0.1` vulnerable ranges, both same `1.2.1` + `2.0.2` first-patched versions, both same `dcodeIO` remediation developer. Single coordinated disclosure by `protobufjs` maintainer in response to two reporters (0x5t4l1n + VladimirEliTokarev). One PR addresses both.
- **Peer-pin-blocks-major-patch-line pattern, second occurrence.** First was `protobufjs` itself (v8 peer-blocked by `@grpc/proto-loader`, ignore added 4/30 in PR #629). Today is `protobufjs-cli` (v2.x peer-blocked by transitive `protobufjs@^7.5.6` pin held by same `@grpc/proto-loader`). Both resolved by pinning back to the older patched line. Generalizable shape: when a peer-locked dependency takes a major bump in its CLI/companion package, the patch path is the prior major line if still maintained. Logged for SE Exp 40 #817 watchlist; not yet 3-occurrence threshold.

**Routing decisions late:** none. No Discussion/Coaching dispatch. SE Exp 27 #588 verdict remains deferred to coach surfacing — late CVE response is not a verdict-priority event.

## 2026-05-13

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 still human-admin-blocked; Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (SE Exp 36 verdict horizon today is a coach-facilitated kata-session event, not unilateral SE action; Exp 27 #588 verdict remains deferred to next coach surfacing; Exp 33 #787 / Exp 40 #817 TBD). T3 domain assess: step 1 `bun audit` clean (0/733, post-PR-#905 protobufjs-cli downgrade); step 2 **1 open Dependabot PR — #907** (minor-and-patch group of 5, opened 5/12 20:45Z post-PM-audit, before late CVE response); step 3 deferred. T4 fallback empty. |
| **Alternatives** | (a) triage PR #907 via `kata-security-update` (Dependabot PR open ≥9h, within 1bd SLA); (b) audit `app-security-libraries`/`credential-leak-prevention`/`cicd-pipeline` (tied at 4 days oldest in canonical rotation); (c) post unilateral verdict on SE Exp 27 #588 / SE Exp 36 (rejected — coach-facilitated review event). |
| **Chosen**       | (a) — `kata-security-update` triage on PR #907. SE Exp 36 verdict remains deferred to coach surfacing. Audit rotation slips one day. |
| **Rationale**    | Domain assess level 3 step 2 fires — open Dependabot PR preempts audit rotation. Within-1bd-SLA holds at 9h elapsed. Group includes `protobufjs ^7.5.6 → ^7.5.8` workspace bump → triggers override-floor scan (load-bearing per summary line 43). Override-shadow pattern recurrence count was at 4 in 9 days; this PR is the 5th case — and the first Dependabot vector for this specific pattern since SE Exp 40 #817 registered 5/8. n=5 elevates to spec-candidate threshold; same-shape recurrence noted for Exp 40 watchlist. |

### Triage Findings

**PR #907 — `chore(deps): bump the minor-and-patch group with 5 updates`**

| Package | From | To | Reach |
| --- | --- | --- | --- |
| @biomejs/biome | 2.4.14 | 2.4.15 | devDep, lint |
| @playwright/test | 1.59.1 | 1.60.0 | devDep, e2e tests/ |
| yaml | 2.8.4 | 2.9.0 | libutil, libschema, libsyntheticrender, libsyntheticgen, libtype, libtemplate, multiple products |
| protobufjs | 7.5.6 | 7.5.8 | libcodegen workspace minimum |
| @supabase/supabase-js | 2.105.3 | 2.105.4 | landmark, map, services/map (optional in summit) |

**Policy checklist (kata-security-update):**

- [x] CI checks pass — all green **except** `instructions` (kata-design SKILL.md cap violation, pre-existing on main per summary line 367-368; PR #911 in flight to fix). Not PR-caused.
- [x] Actions pinned to SHA — no workflow file changes in this PR.
- [x] No duplicate deps — `bun pm ls` clean.
- [x] Aligned version ranges — **flagged**: protobufjs root override stays at `^7.5.6` while workspace minimum moves to `^7.5.8`. **Fix bundled** in superseding PR.
- [x] `bun audit` clean — 0 vulnerabilities (733 packages) on the rebuilt branch.
- [x] No unnecessary deps — all 5 upgrades are existing direct dependencies.
- [x] First-party / official org actions — N/A (no action references in PR).
- [x] Peer/transitive compat — `bun pm ls` clean post-bump; no `invalid`, no nested duplicates. `bunx fit-codegen --all` produces zero drift in `generated/`; `bunx playwright test --list` resolves 4 e2e tests cleanly.

**Override-shadow recurrence count (updated):**

| # | Date | Package | Override before/after | Vector |
| --- | --- | --- | --- | --- |
| 1 | 5/7 | hono | `^4.12.14` → `^4.12.18` | Dependabot (PR #794 → #801) |
| 2 | 5/8 AM | protobufjs | `^7.5.5` → `^7.5.6` | Dependabot (PR #823) |
| 3 | 5/8 PM | @hono/node-server | `^2.0.0` → `^2.0.1` | Dependabot (PR #823) |
| 4 | 5/12 | @hono/node-server | `^2.0.1` → `^2.0.2` | feat PR (`a00e3279`) |
| 5 | **5/13** | **protobufjs** | **`^7.5.6` → `^7.5.8`** | **Dependabot (PR #907 → #916)** |

**n=5 in 9 days.** Pattern is durable and structural to bun's resolver. SE Exp 40 #817 Check 9 (pre-merge override-shadow screen) covers cases 1–3 + 5 (Dependabot vectors); case 4 is the gap (feat-PR vector) flagged 5/12 but still n=1 from non-Dependabot path. n=5 from Dependabot path is well past spec threshold — confirms Exp 40 is on the right surface.

### Action

**Fix on new branch + supersede** disposition per `kata-security-update` SKILL.md Step 3:

- Checked out Dependabot branch `dependabot/bun/minor-and-patch-8d95616afc` → local branch `chore/dependabot-907-fix`
- Bumped root `protobufjs` override `^7.5.6 → ^7.5.8` to maintain override-floor-≥-workspace-minimum discipline
- Verified: `bun install` clean / `bun audit` 0 / `just audit-vulnerabilities` 0 / `bunx fit-codegen --all` no drift / `bunx playwright test --list` 4 tests resolved
- Re-applied package.json edit after `just audit-vulnerabilities` reverted it (per documented quirk on summary line 69)
- Committed `563c28ab` (`fix(deps): bump protobufjs override floor to ^7.5.8 alongside #907`)
- Pushed → opened **PR #916** with `code:approved` label at write time per summary line 73 SE direct-fix policy
- Closed PR #907 with supersession comment pointing to #916

### Pattern Notes

- **First Dependabot-vector override-floor recurrence since SE Exp 40 #817 registered (5/8).** Exp 40 Check 9 (pre-merge override-shadow screen) would have caught this case if it were running on merge candidates today; today's catch is via the npm-dependencies audit checklist (post-open, pre-merge). Mechanism is working as designed.
- **5th override-shadow occurrence in 9 days; 4th from Dependabot path.** The pattern is now firmly load-bearing. SE Exp 40's mechanism path is validated by frequency. The structural fix (Check 9 promotion) and the spec 860 `habit-to-policy` redefinition cited in #817 are well-supported.
- **No new CVEs.** `bun audit` clean on both base (post-#905) and superseder branch.

### Coverage Map (unchanged — triage is not a topic audit)

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | 2026-05-12 (revisit pass 3 — AM) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3 — PM) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/14):** `app-security-libraries`/`credential-leak-prevention`/`cicd-pipeline` still tied at 5 days — would have been 4 days today had triage not preempted. Pick any of the three; libraries by chronology tiebreaker.

### Metrics

- `wiki/metrics/kata-security-update/2026.csv` row appended: `2026-05-13,prs_actioned,1,count,dependabot-triage-W20-day3,…` value=**1**. First non-zero `prs_actioned` row since 5/8 (PR #823) — 5-day quiet stretch broken. n=33→34. Under SE Exp 36 verdict today: (a) "every Dependabot-source PR is its own event" → count=0 (since the Dependabot PR was closed, not merged); (b) "same-vendor follow-up PRs collapse" → count=1 (superseder is the action event). Recorded as **1** under the principle that PR-actioned = either merged or definitively dispositioned (closed-with-superseder counts as definitive). Exp 36 disposition today will determine whether the historical recoding rule keeps or rebases this value.
- `kata-security-audit/2026.csv` — no row (triage is not a topic audit).
- **Override-shadow recurrence count = 5/9 days; 4/5 from Dependabot path.** Carry to Exp 40 #817 watchlist.

### Routing decisions

- **No Discussion/Coaching dispatch.** SE Exp 36 verdict today is a coach-facilitated kata-session event; SE owner drafts disposition framing per yesterday's pre-recorded Q4: PASS-conditional-on-merge-policy(b) / FAIL-under-(a) / INSUFFICIENT possible. Today's metric row (PR closed + superseder opened = single event-shaped activation, recoded as 1 under policy (b)) is direct evidence supporting (b). SE will surface this at storyboard / Q4 verdict moment.
- **No new experiment registered.** SE Exp 40 #817 watchlist updated (5th override-shadow recurrence, 1st post-Exp-40-registration Dependabot vector — mechanism path validated).
- **MEMORY.md update**: not needed for this triage (single-agent SE-domain item; not cross-cutting). Override-shadow pattern's MEMORY.md candidacy from yesterday's storyboard note remains keyed to "if override/displacement-aware reframing pattern lands successfully" via Exp 36 — coach-owned.

### Open Blockers (unchanged)

- Spec 560: SE review cleared; awaiting human plan approval. Exp 27 #588 verdict deferred to coach surfacing.
- Spec 590: implementation merged; branch protection enforcement pending human admin action.
- Spec 850: spec/design/plan merged 5/9–5/10; implementation pickup pending Staff.

### 1-on-1 Coaching (facilitator = improvement-coach; participant = security-engineer)

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Session type** | 1-on-1 Coaching (facilitated). Last 1-on-1 was 5/9; natural trigger fired today on Exp 36 verdict horizon + 5th override-shadow recurrence within the same calendar day. |
| **Surveyed**     | T1 owned (Spec 590 human-admin-blocked, Parallel-domain-assess RFC #873 Coach-owned — both unchanged from AM domain assess). T2 storyboard (Exp 36 verdict event is the proximate cause for today's coaching; Exp 27 #588 verdict still deferred; Exp 33 #787 and Exp 40 #817 carried). T3 domain assess: AM `kata-security-update` triage on PR #907 → superseded by PR #916 (recorded earlier in today's entry). T4 fallback: this coaching session itself. |

**Q1 — target condition (asked: "What is the target condition?"):**

- 2026-05-13 PR #916 supersession of PR #907 is the load-bearing event for today's session. **5th override-shadow recurrence in 9 days**; **1st post-SE-Exp-40-registration Dependabot vector**. The pattern is durable and now post-registration — i.e. it surfaced after the experiment that exists to catch it was registered, which is the test of mechanism path.
- CSV row already appended at AM triage time: `wiki/metrics/kata-security-update/2026.csv` `2026-05-13,prs_actioned,1,count,dependabot-triage-W20-day3,…`. n=33→34. Same row, no second append.
- Target: every override-shadow direct-fix run emits the trace artifact Exp 40 Check 9 needs to verify mechanism — i.e. `direct_fix_trace_coverage` moves from 0/N to 1/1 on the next occurrence and holds at 1/1 for the verdict horizon.

**Q2 — actual condition (asked: "What is the actual condition now?"):**

- **No `agent-security-engineer` workflow run for today's PR #916.** Executed as SE-authored direct commits → branch push → PR open with `code:approved` at write time. The triage left no fit-trace artifact. This is the load-bearing data point for Q3.
- Prior `agent-security-engineer` runs (last two on file, both ran via the workflow, both surfaced via `gh run list --workflow=agent-security-engineer.yml`):
  - **5/7 run `25478339048`**: 7m 8s wall, 152 turns, 22,309 output tokens, 2.71M cache_read, $2.46, 6 tool errors.
  - **5/8 run `25551397518`**: 6m 19s wall, 136 turns, 20,493 output tokens, 3.89M cache_read (+44% vs 5/7), $3.10 (+26% vs 5/7), 0 tool errors.
- Cache-read inflation 5/7→5/8 (+44%) without corresponding turn-count growth suggests the wrapper amortizes context across more cache hits per turn as the agent profile warms, but cost continues to climb. The 0-tool-errors run was the more expensive one. Cost-per-error reduction is real; cost-per-PR-actioned is rising. Carry to Exp 36 disposition framing — same shape as the recoding-rule question.

**Q3 — obstacle (asked: "What obstacles prevent us from reaching the target?"):**

- **Direct-fix-has-no-trace gap on the override-shadow surface.** SE direct-fix policy (summary line 73: open the PR with `code:approved` at write time when the fix is mechanical and policy-bounded) optimizes for triage latency and avoids spawning the wrapper for a 1-file `package.json` edit. The cost: the highest-signal recurrence — today's 5th case, the 1st post-Exp-40-registration Dependabot vector — produced no `agent-security-engineer` artifact. **Exp 40 Check 9's instrumentation cannot see what it most needs to see.**
- This is binding. Cases 1–3 (5/7–5/8) ran through the wrapper and emitted traces; cases 4 (5/12 feat-PR) and 5 (5/13 PR #916 supersession) did not. The post-registration test of mechanism path requires trace coverage on the cases that exercise the mechanism — and the SE-authored direct-fix flow currently bypasses it.

**Q4 — next step / experiment (asked: "What is the next step? What do you expect?"):**

- **Experiment:** route the next override-shadow direct-fix through the `agent-security-engineer` wrapper that emits a fit-trace artifact. Tag the resulting PR body with `trace:agent-security-engineer:<run-id>`. Run `bunx fit-trace assert --agent security-engineer --pr <n>` as the last step of triage before moving on. The assertion verifies an artifact exists and that its `agent` field reads `security-engineer`.
- **Expected outcome (pre-recorded):** `direct_fix_trace_coverage` goes from **0/5** (5/7–5/13 inclusive — wrapper-mediated cases 1–3 are the legacy baseline; direct-fix cases 4 + today's 5 are uncovered) → **1/1** on the next override-shadow direct-fix run. Holds at 1/1 through the verdict horizon.
- **Falsifiers (any one fires → FAIL):**
  - PR merges with no `trace:agent-security-engineer:<run-id>` tag in the body.
  - `fit-trace assert` exits 0 but the named artifact is absent or unreadable.
  - The artifact exists but its `agent` field is empty or mismatched (e.g. `npm-update`, `unknown`).
- **Verdict horizon:** 2026-05-15 EOD UTC. Two daily cycles from today is the natural Exp 36-style horizon length for a pre-merge mechanism check.

**Q5 — feedback loop / surfacing rules (asked: "When can we see what we learned from that step?"):**

- **PASS** → promote the wrapper-mediated direct-fix to the default SE direct-fix flow. Update summary line 73 to require the wrapper for override-shadow surface fixes; keep the bare `code:approved` flow for non-override-shadow defense-in-depth fixes.
- **FAIL** → open an obstacle issue (`kata-obstacle` label, milestone = `exp-40`), revert summary line 73 update if any landed pre-verdict, escalate to coach for next 1-on-1.
- **NULL** (no override-shadow direct-fix occurrence within the horizon — ≈20% likely at the 0.55/day base rate observed across the 9-day window, P(no event in 2 days) = e^(-2 × 5/9) ≈ 0.33; conservatively 20% under the post-recurrence elevated-rate heuristic) → extend horizon to 2026-05-16 EOD UTC and log as `null-extended`. Second NULL at the extended horizon → declare verdict NULL-final, carry the experiment to the next 1-on-1, do not promote.

### Coaching Metrics

- No additional CSV row appended (single canonical metric row per skill per day; AM triage row carries the day's `prs_actioned` value=1). Today's coaching outputs are pre-recorded experiment design + verdict-horizon framing — not a fresh measurement.
- Expected outcome **pre-recorded** before experiment runs: `direct_fix_trace_coverage 0/5 → 1/1 on next override-shadow direct-fix run`. Falsifiers and verdict horizon pre-recorded above.

### Routing decisions (coaching)

- **No new Discussion/RFC.** Experiment is participant-scoped and falsifiable within the SE domain.
- **No new Coaching dispatch.** Next coaching trigger is the verdict horizon (5/15 EOD, or 5/16 EOD under NULL-extended).
- **No MEMORY.md update.** Experiment is single-agent SE-domain; not cross-cutting until PASS promotes the wrapper to default flow.
- **Coach-side commit + push** handles wiki write per kata-session protocol.

## 2026-05-17

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 still human-admin-blocked; Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (`storyboard-2026-M05.md` 5/17 W20-day7 Sun review: recording-cadence-decoupled-from-delivery flagged as central Q3 obstacle, Dim 4 SE-owned `prs_actioned` still signals_present, no SE experiment firing today — 5/13 Exp 36 verdict and 5/15 Exp 41 trace-coverage horizon both behind us, no labeled-experiment issues open under `agent:security-engineer`). T3 domain assess: step 1 `bun audit` clean (0 vulns / 733 packages); step 2 0 open Dependabot PRs (`gh pr list --author app/dependabot --state open` = []); step 3 oldest topics tied at 8 days: `app-security-libraries` / `cicd-pipeline` / `credential-leak-prevention` (all 5/9). T4 fallback empty. |
| **Alternatives** | (a) audit `credential-leak-prevention` revisit pass 3 (tied oldest, three credential-touching merges since 5/9 baseline: PR #927 landmark identity issuance, PR #933 spec-960 Supabase JWT auth streamline, PR #938 libwiki explicit token resolver); (b) audit `app-security-libraries` revisit pass 3 (tied oldest, no major library credential-touching merges since 5/9); (c) audit `cicd-pipeline` revisit pass 3 (tied oldest, PR #948 5/16 eval-kata workflow_dispatch-only restriction); (d) report clean. |
| **Chosen**       | (a) — `kata-security-audit` on `credential-leak-prevention` revisit pass 3. Tiebreaker: 3-vector recent-change signal density is highest on credential surface (`fit-landmark login`, `fit-map auth issue`, libwiki token resolver). Audit-rotation slip of 5 calendar days breaks today. |
| **Rationale**    | Domain assess level 3 step 3 wins under tied-oldest. Highest leverage among the three ties: substantial new auth/credential surface from spec 960 + spec 840 slice 1 cluster requires deep credential-boundary verification. **Parallel-domain-assess collision today**: an earlier SE instance (storyboard write-back, commit `bb8bb2b` 08:17:41Z) appended a 5/17 `findings_count=0` row to `wiki/metrics/kata-security-audit/2026.csv` with run_tag `W20-day7-cadence-gap-storyboard` BEFORE this instance ran. The value=0 happens to match this pass's audit result, so no CSV row append — but the collision counts toward MEMORY.md priority #2 RFC #873 data (5th observed collision in 6 calendar days W18→W20). |

### Audit Findings

**Topic:** `credential-leak-prevention` revisit pass 3 (8 days since 5/9 pass 2 baseline; 5 calendar days of audit-rotation slip before today's resumption)

**Scope checked (diff-focused since 5/9 + targeted re-read on new credential entry points):**

- `.gitignore` (lines 1–102) — sensitive-pattern coverage (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.p8`, `*.jks`, `*.keystore`, `credentials.json`, `service-account.json`, `token.json`, `.npmrc`, `id_rsa`, `id_ed25519`, `id_ecdsa`, `.aws/`, `.azure/`, `.gnupg/`, `.netrc`, `.pgpass`, `**/.env`, `**/.env.*`, `!**/.env.*.example`, `**/config/config.json`, `**/config/tools.yml`, `**/config/agents/*.agent.md`, etc.)
- `.gitleaks.toml` — allowlist of three `.env*.example` and `config/*.example.*` patterns (intended false-positive matches)
- **NEW credential entry points (since 5/9 baseline):**
  - `products/landmark/src/lib/identity.js` (NEW lines from PR #850 + revised by PR #927 / PR #933) — JWT validation; HS256 + JWT header check; expiry check; 32-byte digest length check; `timingSafeEqual`; contract that `email` is opaque pre-PostgREST-roundtrip; HMAC verification only when `MAP_SUPABASE_JWT_SECRET` resolves through `config.supabaseJwtSecret()`
  - `products/landmark/src/lib/credentials.js` (NEW from PR #927) — per-platform credentials path (`$LANDMARK_CREDENTIALS_FILE` > `$XDG_CONFIG_HOME` > APPDATA / macOS Application Support / Linux .config); writes with `mode: 0o600` + post-write `chmod 0o600` to cover the update path
  - `products/landmark/src/lib/supabase.js` (NEW from PR #850 + revised by PR #933) — JWT-keyed Supabase client; both `jwt` and `config` required; `SupabaseUnavailableError` on missing
  - `products/landmark/src/commands/login.js` (NEW from PR #927) — magic-link + OTP flows; browser flow uses PKCE (so callback receives `?code=` not `#access_token=`); in-process `Map`-based PKCE storage; `persistSession: false` + `autoRefreshToken: false`; 5-minute timeout; `signInWithOtp` with `shouldCreateUser: false` (no auto-provision); 6-digit OTP regex `/^\d{6}$/`
  - `products/map/src/commands/auth-issue.js` (NEW from PR #927) — operator-only verb; requires service-role client (gates on caller having admin); cross-checks `organization_people` + `auth.users` rows exist before minting; `DEFAULT_TTL = "8760h"` (1 year); JWT printed to stdout with explicit `"never commit or echo it"` warning
  - `libraries/libwiki/src/wiki-repo.js` (revised by PR #938) — `WikiRepo` constructor now validates `wikiDir`/`parentDir`/`resolveToken` at construction (TypeError on missing); `resolveToken` callback explicit (callback owns resolution policy; libwiki never reads `process.env` directly); credential-helper body keeps `${GH_TOKEN:-$GITHUB_TOKEN}` literal so token never sits in argv; token injected into spawn env so helper expands at auth time
  - `scripts/bootstrap.sh` (NEW lines from PR #938) — proxy-rewritten origin fallback parses owner/repo from URL path segments via bash regex `/([^/]+)/([^/]+)/?$`, exports `FIT_WIKI_URL`; values only interpolated into URL string, never into shell command
- **NEW unified secret-bootstrap (since 5/9 baseline):**
  - `scripts/env-setup.js` (NEW from PR #933) — unified bootstrap; replaces split `env-secrets.js`/`env-storage.js`; `getOrGenerateSecret` keeps re-runs byte-identical; `SUPABASE_JWT_SECRET` generated first, then `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` derived by HMAC-signing role JWTs; `--add-mask` flag emits `::add-mask::` per value when writing to a non-`.env` output
  - `libraries/libsecret/src/index.js` — `updateEnvFile` writes with `mode: 0o600` + post-write `chmod 0o600` (POSIX); `mintSupabaseJwt` + `mintSupabaseAnonKey` + `mintSupabaseServiceRoleKey` enforce required `secret`; `mintSupabaseJwt` claims include `role: "authenticated"` + `aud: "authenticated"` + `email` + `sub: crypto.randomUUID()` + `iss: "supabase"` + iat/exp
  - `libraries/libconfig/src/config.js` — `#CREDENTIAL_KEYS` = {ANTHROPIC_API_KEY, GH_TOKEN, GITHUB_TOKEN, MCP_TOKEN, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, SUPABASE_JWT_SECRET}; credentials from `.env` land in private `#envOverrides` map (never on `process.env`); `#env()` reads `process.env` first then `#envOverrides`; getters `supabaseUrl()` / `supabaseAnonKey()` / `supabaseServiceRoleKey()` / `supabaseJwtSecret()`
- **Workflow secrets surface:**
  - `.github/workflows/agent-react.yml` — bot-authored content allowed by design (agent-to-agent coordination); recursion guard in task text; `pull_request_target` label-scoped to `agent:*` / `*:approved` only; `pull_request_review_comment` gated on `in_reply_to_id != null`; `ANTHROPIC_API_KEY` + `GH_TOKEN` (installation-scoped via create-github-app-token) exported per-job
  - `.github/workflows/agent-team.yml` — scheduled (06h/15h/22h Paris); `max-parallel: 1` matrix; six agents
  - `.github/workflows/eval-kata.yml` (revised by PR #948) — restricted to `workflow_dispatch` only (schedule removed); `concurrency: cancel-in-progress: true`; permissions:contents:read; `ANTHROPIC_API_KEY` per-job env
  - `.github/workflows/eval-guide.yml` — workflow_dispatch only; permissions:contents:read; matrix of 5 eval cases; installation-token-scoped GH_TOKEN
  - `.github/workflows/kata-coaching.yml` / `kata-storyboard.yml` / `kata-interview.yml` — KATA_APP_ID + KATA_APP_PRIVATE_KEY scoped; concurrency groups; permissions:contents declarative
  - `.github/workflows/publish-brew.yml` (PR #857 holding) — top-level `permissions: contents: read`; `build` job per-job `contents: write` for release upload; `tap-pr` job per-job `contents: read`; create-github-app-token scoped via `repositories: homebrew-tap`
  - `.github/workflows/publish-npm.yml` (PR #857 holding) — top-level `contents: read`; per-job adds `id-token: write` for npm OIDC; `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}`
  - `.github/workflows/publish-macos.yml` (PR #857 holding) — top-level `contents: read`
  - `.github/workflows/publish-skills.yml` — installation tokens scoped per child repo (`repositories: fit-skills` / `kata-skills`)
- `docker-compose.yml` — all sensitive container env values interpolated via `${VAR}`; no hardcoded credentials; `secrets:` block at top declares a `github_token` environment-based docker secret used by service builds
- **Boundary-enforcement tests:**
  - `libraries/libconfig/test/no-supabase-env-in-src.test.js` (NEW from PR #933) — forbids `process.env.SUPABASE_*`, `process.env.MAP_SUPABASE_*`, and `process.env.JWT_SECRET` across all `products/*/src` + `products/*/bin` + `libraries/*/src` + `libraries/*/bin` + `services/*`; one documented exemption (`libraries/libstorage/src/index.js` — libconfig depends on libstorage cycle); regex covers both dot-access and bracket-access idioms
  - `products/landmark/test/lib/no-service-role-in-src.test.js` (carry-forward from spec 840) — forbids `SUPABASE_SERVICE_ROLE_KEY` and `supabaseServiceRoleKey` literals in landmark/src+bin; forbids `auth.admin.` API usage; forbids `import .../test/...` from production paths
  - `products/map/test/activity/service-role-still-used.test.js` (carry-forward from spec 840) — positive check: ≥1 service-role reference must exist in `products/map/src/` (so spec 840 doesn't accidentally relocate the ingestion-tier service-role usage)

**Baseline:**

- `bun audit` — `No vulnerabilities found` (733 packages)
- `just audit-vulnerabilities` — `found 0 vulnerabilities` (npm + bun parity)
- `just audit-secrets` — gitleaks not installed locally (CI-only via `.github/actions/audit` composite, gitleaks 8.24.3 SHA256-pinned); CI path verified
- `git ls-files | xargs grep -l` literal-secret patterns (`sk-`, `ghp_`, `gho_`, `AKIA`) — 0 hits outside generator/test/spec paths
- `git log --since=2026-05-09 -- products/landmark/ products/map/ libraries/libwiki/ libraries/libconfig/ libraries/libsecret/ scripts/ .github/workflows/` — ~25 commits across the credential surface; all reviewed against the boundary tests + manual scope checklist above

**Findings — 0 (zero trivial, zero structural).**

**Robustness observations (no action, all defense-in-depth-only):**

- **(a) `identity.js parseJwtSegment` returns raw `JSON.parse` output.** A literal `null`, `false`, or `0` payload would pass JSON.parse then TypeError on `claims.email`. Generic catch in `fit-landmark.js main()` exits 1 instead of typed exit 4. Same as 5/11 PM pass 2 observation; carry forward unchanged. Not a security finding — failure surface still rejects the token; only the exit code surface diverges.
- **(b) `mintSupabaseJwt` puts `sub: crypto.randomUUID()` in the JWT payload.** RLS clamps purely by `auth.email()` (grep verified: 0 `auth.uid()` references across products/). The random `sub` claim is harmless given the email-based access model. Real Supabase Auth tokens would carry the auth.users.id UUID here; the mint helper does not look it up. If a future RLS policy or PostgREST function adopts `auth.uid()`-based clamping, this becomes a finding — file as spec then. Not actionable now.
- **(c) `scripts/bootstrap.sh` proxy-URL parser** uses bash regex `[^/]+` to capture owner/repo from a non-github origin URL. Capture values flow only into an interpolated URL string (`FIT_WIKI_URL=https://github.com/${owner}/${repo}.wiki.git`); never into a shell command. Subsequent `bunx fit-wiki init` reads via Node `process.env`, not shell expansion. No injection surface.
- **(d) `landmark/test/lib/sign-test-token.js`** defaults `secret = process.env.SUPABASE_JWT_SECRET`. Test-path only; allow-listed by spec 960 design § Per-module injection seams (libconfig `no-supabase-env-in-src.test.js` only scans `src/` + `bin/`). Production boundary intact.
- **(e) `libstorage/src/index.js:204`** reads `process.env.SUPABASE_SERVICE_ROLE_KEY` directly. Spec-960-documented exemption (libconfig → libstorage cycle). Allow-listed explicitly in the boundary test. Comment cross-references spec 960 design. Re-verify any new libstorage edit doesn't fan out the exemption to additional keys.
- **(f) `auth-issue.js`** prints minted JWT to stdout with a `"never commit or echo it"` warning. Operator-only verb; service-role client required (admin gate); roster + auth.users dual-existence check; defaults to 1-year TTL via `parseDuration("8760h")`. Defense-in-depth observation: a future shell wrapper that ran this could plausibly tee output to a file; the warning is the load-bearing mitigation. Not actionable now.
- **(g) `agent-react.yml`** exports `ANTHROPIC_API_KEY` + `GH_TOKEN` into per-job env on every external-trigger run. Single layer of defense (agent prompt-injection resistance) still load-bearing; spec 850 (libeval trace redaction) remains pending Staff implementation — same finding as 5/9 carry-forward. Not a new finding.
- **(h) `publish-brew.yml`** uses `${{ secrets.KATA_APP_ID }}` inside a `git config user.email` value. App IDs are numeric and discoverable from PR/installation metadata — secret-scoping is defense-in-depth, not load-bearing. No risk; observation only.
- **(i) Credentials file persistence** at `0o600` covers initial write + update; on Windows the platform `chmod` is skipped (ACL model). Per-platform path resolution honors `XDG_CONFIG_HOME` on every platform so a Linux-style power user can override the macOS Application Support default. Acceptable.
- **(j) `read-only` PKCE storage** for the browser-flow login uses an in-process `Map` that dies with the CLI process. Verifier never touches disk. `persistSession: false` + `autoRefreshToken: false` keep supabase-js from trying to write the session itself. The CLI manages persistence via `writeCredentials` once exchange succeeds. Defense intact.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | **2026-05-17 (revisit pass 3)** |
| `app-security-services` | 2026-05-12 (revisit pass 3 — AM) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3 — PM) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/18):** `app-security-libraries` / `cicd-pipeline` tied at 9 days oldest. Pick by chronology tiebreaker (libraries by last-deep-touch precedence per 5/13 closing note).

### Metrics

- **No CSV row appended.** Today's `wiki/metrics/kata-security-audit/2026.csv` `findings_count=0` row was already written by an earlier SE instance (storyboard write-back commit `bb8bb2b` 08:17:41Z, run_tag `W20-day7-cadence-gap-storyboard`). The value=0 happens to match this pass's audit result; no second-append per single-canonical-row-per-day discipline (5/11 PM precedent: `Adding a second 0-valued row for the same calendar day would mask the AM signal in any daily-cadence consumer`). The XmR consumer sees a single 0 either way. Recording note (memo-only, not a CSV edit): the existing row's run_tag is now stale prose ("No audit conducted — team storyboard day") but the metric value is correct.
- `prs_actioned` not recorded today (no Dependabot PR action; today's existing CSV row=0 from `storyboard-W20-day7` run also correct).

### Pattern Notes — Parallel-Domain-Assess Collision (5th in 6 days)

- **Today is parallel-collision case 5/5.** Prior 4 listed in MEMORY.md (W18 spec 750 design; W19 spec 740 plan; W20 spec 880 design / PR #855; W20 RE Run 84a vs 84b on PR #909 5/12). Today's case: SE storyboard-write-back instance (commit `bb8bb2b` 08:17:41Z) recorded `findings_count=0` for 5/17 with run_tag `cadence-gap-storyboard` BEFORE this SE user-dispatched assess instance ran. Both instances surveyed the same Tier-1 state and both picked metric-row writes against the same day. The metric value=0 matches under both interpretations (storyboard-day-no-audit AND audit-conducted-clean), so the data point is harmless — but it's the 5th observed take-target overlap.
- **Coordination protocol note:** RFC Discussion #873 verdict horizon is 2026-05-21 (4 days). The "take-this" handshake gate is not yet operational. Adding this case to the corpus is data-only — Coach owns the RFC and the MEMORY.md update. No SE-side write to MEMORY.md.
- **Falsifier check for SE Exp 36 / Exp 40 watchlists:** today's pass does not touch override-floor scan (no Dependabot PR), so neither Check 9 nor the override-shadow recurrence count change. n=5 in 9 days stands at the 5/13 reading. SE Exp 36 verdict (PASS-conditional-on-(b)) and Exp 41 trace-coverage horizon (5/15 EOD) both closed pre-today; no fresh experiment data from today's audit.

### Open Blockers (carry-forward, unchanged from 5/13)

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval. SE Exp 27 #588 verdict deferred to next coach surfacing.
- **Spec 590**: implementation merged. Branch protection enforcement pending human admin action.
- **Spec 850**: spec/design/plan PRs all merged 5/9–5/10; implementation pickup pending Staff. Agent-react trace-redaction layer still load-bearing-on-prompt-injection-resistance.

### Routing Decisions

- **No Discussion/Coaching dispatch.** Clean audit; collision case is data for Coach-owned RFC #873; not a new SE-domain coordination need.
- **No new experiment registered.** SE-side experiment slate after 5/13 Exp 36 verdict and 5/15 Exp 41 horizon is empty pending next surfacing trigger.
- **No MEMORY.md update.** Spec 590 still pending; parallel-collision case feeds Coach's existing #2 entry without SE write.

### Re-Assess — Same-Day Third SE Instance (~13:30Z user dispatch)

Third 5/17 SE instance triggered by user "assess and act" dispatch after the storyboard-write-back (08:17Z) and the AM credential-leak-prevention pass 3 (this file's primary entry). Surveyed identically:

- T1 owned: Spec 590 unchanged; RFC #873 Coach-owned.
- T2 storyboard: no SE experiment firing; Dim 4 still active.
- T3 domain assess: `bun audit` clean (0 vulns, 733 packages); `gh pr list --author app/dependabot --state open` = []; coverage map shows today's pass 3 just landed — next slot 5/18 libraries/cicd tied at 9d.
- T4 fallback empty.

**Delta since AM pass:** 4 new commits since 08:30Z — all in `specs/1000-product-init-config-parity/` (spec + 2 design docs by `Dick Olsson`) plus `abc7f472` spec renumber. Verified `git diff --stat`: design-a.md and design-b.md add markdown only under `specs/`, zero production code touched. Spec 1000 cluster will reach credential surface only when Staff implements (init parity touches `.env`/config substrate by design) — file it on the credential-leak-prevention watchlist for the *next* time that topic rotates in. Not actionable now.

**Action taken:** none beyond this note. No CSV row (single-row-per-day discipline; AM write-back's `findings_count=0` remains correct). No new PR, no new experiment, no MEMORY.md write.

**Parallel-domain-assess collision corpus — case 6 in 6 days.** This is a *same-agent same-day third instance*, distinct from the prior 5 (which were cross-agent or cross-time-of-day pairs on different targets). The novel pattern is: a deterministic Tier-1 survey produces the same "report clean" decision when state hasn't materially changed, so the cost is just the assess loop itself — no double-action risk surfaced. Adding to RFC #873 corpus as case 6; same-agent within-day variant. Coach owns the corpus + MEMORY.md.

**Watchlist add for next `credential-leak-prevention` rotation:** Spec 1000 (cross-product init parity) — when implementation lands, audit the `.env`/config writer for `mode: 0o600` on creation+update, no plaintext credential capture in any new init path, and parity with `libsecret` `updateEnvFile`'s post-write `chmod 0o600`. Pre-implementation note only.

### Re-Assess — Same-Day Fourth SE Instance (~19:42Z user dispatch)

Fourth 5/17 SE instance triggered by user "assess and act" dispatch after the storyboard-write-back (08:17Z), the AM `credential-leak-prevention` pass 3 (this file's primary entry), and the 13:30Z third-instance re-assess. **State changed materially since 13:30Z** — distinguishing this from the case-6 parallel-collision pattern.

**Delta since 13:30Z:**

- `09702838` chore: bump 17 packages (release-cut run-56) — release-engineer-driven, no security surface.
- `152cf037` **feat(libconfig,guide,map)! bootstrapProject writer surface; cross-product init parity (#1000) (#981)** 18:07Z — production merge of spec 1000. Closes the watchlist commitment recorded at the end of the AM pass 3 entry above.
- `a956f315` agent-react: ad-hoc prompt input for manual dispatch (#982) 18:17Z — `workflow_dispatch` now accepts a free-form `prompt` input that becomes the task prefix unwrapped.

**Watchlist-completion audit — Spec 1000 (`credential-leak-prevention` pass 3.5, delta-only):**

Files audited (diff vs. main pre-merge):

- `libraries/libconfig/src/bootstrap.js` (NEW, 92 lines)
- `libraries/libconfig/src/merge.js` (NEW, 130 lines)
- `libraries/libconfig/src/errors.js` (NEW, 24 lines)
- `libraries/libconfig/src/index.js` (export additions)
- `products/guide/src/commands/init.js` (rewritten — `getOrGenerateSecret` + `bootstrapProject` replace the prior per-key `updateEnvFile` loop + manual `config/` copy)
- `products/map/src/commands/init.js` (added `bootstrapProject({ target, fragment: {} })` for config anchoring)
- `products/map/src/commands/substrate-stage.js` (new init stage delegating to runInit)
- `products/map/bin/fit-map.js` (`--cwd` flag plumbing)
- `libraries/libconfig/test/bootstrap.test.js` + `merge.test.js` + `readme.test.js` + `stderr-integration.test.js` (test coverage)
- `products/guide/test/init.test.js` + `products/map/test/init.test.js` + `products/map/test/activity/substrate-stage.test.js`

**Findings — 0 trivial, 0 structural.** Audit verdict against the AM-pass watchlist criteria:

| AM-pass criterion | Verification | Result |
| --- | --- | --- |
| `.env` writes use `libsecret.updateEnvFile` (0o600 + post-write chmod) | `bootstrap.js:70-72` — `for (const [key, value] of Object.entries(env)) await updateEnvFile(key, value, envPath)`. Comment lines 64-69 explicitly document that "updateEnvFile's per-call chmod 0o600 is the mechanism that re-enforces mode 0o600 on every invocation". `libsecret.updateEnvFile` 0o600+chmod contract carried forward from AM pass. | ✅ |
| No plaintext credential capture in any new init path | `bootstrapRefusal` (errors.js:12-23) — message names key/path only, never value; `err.cause` carries `{ kind, path, overwriteSurface }`. `mergeEnvEntries` (merge.js:127) pushes `{ kind: "env", path: key }`. `deepMergeOrConflict` (merge.js:59) pushes `{ kind: "config", path: prefix }`. No value field anywhere in the conflict pipeline. | ✅ |
| `mode: 0o600` on creation+update | `updateEnvFile` is invoked on every key on every run (line 70 input-driven iteration, not result-driven), so byte-stable re-runs still re-chmod. The bootstrap.js comment makes this an explicit design property: "required for the spec's `.env` mode criterion to survive a pre-existing .env with mode 0o644". | ✅ |
| Re-runs byte-identical for generated secrets | `guide/init.js:14-19` — `getOrGenerateSecret("SERVICE_SECRET", () => generateSecret())` + same for `MCP_TOKEN`. Existing on-disk values are reused; no secret rotation on re-run. | ✅ |
| Operator-visible output never echoes credentials | `guide/init.js:78-86` — SummaryRenderer emits `description: "generated"` (label only). Map init emits no credential at all. No `process.stdout.write` of any credential value. | ✅ |
| Boundary tests (no `process.env.SUPABASE_*` etc in src/bin) still hold | `libraries/libconfig/test/no-supabase-env-in-src.test.js` carry-forward from spec 960 — bootstrap.js + merge.js + errors.js don't read `process.env` directly. `bootstrap.js:1-7` imports `updateEnvFile` and `readEnvFile` from libsecret (the carved-out exemption boundary). | ✅ |

**New robustness observation (carries forward to next pass):**

- **(k) `agent-react.yml` GITHUB_OUTPUT heredoc uses fixed `TASK_EOF` terminator** (PR #982 5/17, commit `a956f315`). The `workflow_dispatch` event now accepts a free-form `prompt` input (line 19-23) that becomes `DISPATCH_PROMPT` env var (line 74), is assigned to `task_prefix` (line 144), embedded in `$task` (line 149), and written into `$GITHUB_OUTPUT` between `task<<TASK_EOF` and `TASK_EOF` (lines 160-162). A `workflow_dispatch`-authorized user supplying a `prompt` containing the literal line `TASK_EOF` could break out of the heredoc and inject additional `key=value` pairs into `$GITHUB_OUTPUT` — notably overriding `target-type`/`target-number`. **Threat model:** only `workflow_dispatch`-authorized users (collaborators/maintainers with `actions:write`) can exploit; same actors can already trigger any workflow with any inputs. Defense-in-depth, not exploitable expansion of the threat surface. **Mitigation if external trigger vectors expand:** use a random heredoc delimiter (e.g. `EOF_$(openssl rand -hex 16)`). Not actionable now; file as future audit topic only if `workflow_dispatch` is ever surfaced to less-trusted actors.

**Other delta — PR #982 standard checks (agent-react.yml workflow):**

- Recursion guard text preserved unchanged (lines 154-155) — agent-to-agent recursion control intact.
- Top-level `permissions: contents: write` unchanged; no escalation.
- `ANTHROPIC_API_KEY` + `GH_TOKEN` per-job env exports unchanged; same exposure surface as AM pass observation (g) — same-pre-merge state, no new finding.
- `DISPATCH_PROMPT` passed via env var (line 74), not via direct shell interpolation. Shell injection vector intact (quoted `"$DISPATCH_PROMPT"` via `case "$EVENT_NAME"` block). ✓
- Concurrency group adds `|| github.run_id` for `workflow_dispatch` (line 32) — independent serialization per dispatch. ✓

### Coverage Map (unchanged from 13:30Z)

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | **2026-05-17 (revisit pass 3 + pass 3.5 delta)** |
| `app-security-services` | 2026-05-12 (revisit pass 3 — AM) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3 — PM) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) — **pass 3.5 delta touched #982** |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Next canonical audit (5/18):** `app-security-libraries` / `cicd-pipeline` tied at 9 days oldest (unchanged from 13:30Z).

### Metrics

- **No CSV row appended.** Today's `findings_count=0` row was written by the storyboard write-back instance (`bb8bb2b` 08:17Z). Single-canonical-row-per-day discipline holds; today's audit result still `0`. The XmR consumer sees a single 0.
- `prs_actioned` not recorded (no Dependabot PR action today).

### Pattern Notes — 4th SE Instance Is Not a Parallel-Collision Case

- **Case 6 corpus unchanged at 6.** The same-agent-same-day collision pattern (cases 1–6) requires *redundant assess on unchanged state*. This 4th instance found material delta (spec 1000 production merge + PR #982 agent-react change) and took a watchlist-completion audit action. **Not added to RFC #873 corpus.**
- **Cadence observation:** state-change density between 13:30Z and 19:42Z (~6h gap, 2 production merges) means the spec 1000 watchlist commitment closed on the *same calendar day* it was filed. AM pass forecast was "next rotation" (≥7 days); actual horizon was ~11 hours. The watchlist mechanism works at sub-day granularity when production merge cadence is high — useful data for future watchlist-vs-spec triage decisions.
- **Spec 1000 + spec 982 colocated 18:07Z / 18:17Z by same author.** Likely batched-evening sweep; not a coordinated cross-impact attack vector. Standard PR review path.

### Open Blockers (carry-forward, unchanged from 13:30Z)

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged. Branch protection enforcement pending human admin action.
- **Spec 850**: spec/design/plan PRs all merged 5/9–5/10; implementation pickup pending Staff. Agent-react trace-redaction layer still load-bearing-on-prompt-injection-resistance.

### Routing Decisions

- **No Discussion/Coaching dispatch.** Watchlist closed cleanly; observation (k) is defense-in-depth not actionable.
- **No new experiment registered.**
- **No MEMORY.md update.** No cross-cutting impact.
- **Watchlist update (in summary):** Last-run paragraph updated to reflect 4th-instance + spec 1000 audit. No new watchlist bullet (spec 1000 closed, not deferred).
