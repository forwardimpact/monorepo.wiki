# Security Engineer — 2026-W21

## 2026-05-18

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still pending human admin, not SE-actionable; RFC #873 Coach-owned, day 6/9). T2 storyboard (Dim 3 ✅ MET; Dim 4 active n=35 signals_present; verdict close-out lag is PM/TW/Staff scope, not SE). T3 domain assess: step 1 `bun audit` clean (0/684), `just audit-vulnerabilities` 0 findings; step 2 zero open Dependabot PRs; step 3 oldest topics tied at 9 days — `app-security-libraries` and `cicd-pipeline` both last 5/9; chronology tiebreaker (libraries-first per 5/13 closing note) → `app-security-libraries`. T4 fallback empty (no additional SE-listed cross-cutting items beyond owned). |
| **Alternatives** | (a) audit `app-security-libraries` (9d oldest, tiebreaker winner); (b) audit `cicd-pipeline` (9d tied); (c) revisit `credential-leak-prevention` (1d, just done 5/17 pass 3 — no audit value); (d) report clean (5-day rotation gap during W20-day3..7 makes this the wrong move). |
| **Chosen**       | `kata-security-audit` on `app-security-libraries` → 0 trivial / 0 structural findings, 2 robustness observations, 1 stale-summary correction (spec 850 line). No PRs needed. |
| **Rationale**    | Domain assess level 3 wins. After 5 consecutive vuln-displaced + cadence-gap days (5/13–5/17), restoring rotation cadence is the binding move. Libraries had 14 distinct packages touched since 5/9 baseline (libsecret spec 960, libeval spec 850 + benchmark refactor, libwiki proxy-restricted hooks, libpack APM layout, libformat sanitize-html CVE response, libconfig bootstrapProject, plus 8 minor) — deep re-read was warranted. |

### Audit Findings

**Topic:** `app-security-libraries` (9 days since 5/9 baseline; tied with `cicd-pipeline` at 9d, won tiebreaker)

**Scope checked (deep read):**

- `libraries/libsecret/src/index.js` (245 lines) — env file IO + secret generation + Supabase JWT minting (spec 960 surface, untouched since 5/9 plus the spec 960 merge 5/15)
- `libraries/libeval/src/redaction.js` (164 lines, spec 850 — actually landed 5/9 via PR #853, commit `2ef9ab8a`)
- `libraries/libeval/src/benchmark/env-loader.js` (147 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/apm-installer.js` (137 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/runner.js` (472 lines, NEW since 5/9 — redactor wiring at lines 296-298)
- `libraries/libeval/src/benchmark/workdir.js` (262 lines, NEW since 5/9 — env-loader integration at line 78)
- `libraries/libwiki/src/wiki-repo.js` (167 lines — bootstrap proxy fix PR #938, push-on-clean-tree PR #943)
- `libraries/libwiki/src/commands/init.js` (66 lines — `deriveWikiUrl` FIT_WIKI_URL override path)
- `libraries/libpack/src/stager.js` (174 lines — APM git layout fix; new `stageApmGit` writer)
- `libraries/libpack/src/git-emitter.js` (184 lines — smart HTTP shallow clone responses)
- `libraries/libformat/src/index.js` (sanitize-html @ ^2.17.4, post-CVE GHSA-rpr9-rxv7-x643 patch via PR #928 5/14)
- `libraries/libconfig/test/no-supabase-env-in-src.test.js` (100 lines — spec 960 forbidden-env-read gate)

**Other touched libraries (package.json bumps only, no source delta — not re-read):** libcodegen, libdoc, libstorage, libsyntheticgen, libsyntheticprose, libsyntheticrender, libterrain.

**Findings — 0 trivial, 0 structural.**

**Defense-in-depth observations (no action):**

1. **`mintSupabaseJwt` claims-spread order permits role override.** `libsecret/src/index.js:176-187` — caller-supplied `claims` are spread AFTER the standard claims (`role: "authenticated"`, `aud`, `iss`, `iat`, `exp`, `sub`, `email`). A caller could pass `claims: { role: "service_role" }` to silently mint a service-role token. Verified all 5 current internal callers (`scripts/env-setup.js`, `products/map/src/commands/{auth-issue,substrate-issue,substrate-smoke}.js`, `products/landmark/test/lib/sign-test-token.js`) pass `{email, secret, ttlSeconds}` only — no exploitation today. Signature documents the merge behavior in JSDoc line 164 ("Extra claims merged into the payload"). Hardening would invert the spread order so standard claims override caller claims; revisit if a future caller flows external input into the `claims` argument.
2. **`env-loader` writes resolved process.env values to agent CWD `.env` file.** `libraries/libeval/src/benchmark/env-loader.js:124` (`writeFile(join(agentCwd, file), resolved.join("\n") + "\n")`). The values written include process.env secrets when a discovered family/task `.env` declares a key that CI exports. The trace redaction chain handles tool-result events containing these values (runner.js:296-298 — redactor allowlist = `[...DEFAULT_ENV_ALLOWLIST, ...workdir.envNames]`). Remaining risk: whether the published `forwardimpact/fit-benchmark@v1` action uploads the agent CWD itself as an artifact. The in-tree wiring is correct; cross-repo verification of the action's upload contract is outside this run's scope. Routine `eval-kata.yml` only exports `ANTHROPIC_API_KEY` (allowlisted) — current configuration is safe.

**Compensating controls confirmed intact:**

- `libconfig/test/no-supabase-env-in-src.test.js` enforces spec 960 — no direct `process.env.SUPABASE_*` / `MAP_SUPABASE_*` / `JWT_SECRET` reads in src/bin. Two documented exemptions (libstorage cycle, substrate-stage discovery).
- `libwiki/wiki-repo.js` — git token never reaches argv; credential helper expands `${GH_TOKEN:-$GITHUB_TOKEN}` lazily in git's child shell. Token injected only into spawn env. All git calls via `spawnSync` with argv arrays (no shell injection vector).
- `libpack/git-emitter.js` — strips `GIT_*` from process.env before scaffolding bare repo (line 33-35), preventing host env pollution.
- `libsecret/updateEnvFile` — 0o600 mode on both write and chmod paths (covers both create + update).
- `libformat` — `sanitize-html ^2.17.4`, no downstream consumer wires it into a place that would re-introduce raw-text passthrough beyond the library's allow-list defaults.

**Stale-summary correction surfaced this run:**

- Summary line 60 (`wiki/security-engineer.md`) says "**Spec 850**: spec/design/plan PRs all merged 5/9–5/10; **implementation pending Staff**". Implementation actually landed 5/9 (PR #853, commit `2ef9ab8a` "feat(libeval): redact secrets in trace artifacts before disk (#850) (#853)") — `libeval/src/redaction.js` + runner.js wiring both in production. Summary needs the entry removed or replaced with "Spec 850 closed (PR #853 5/9)".

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Next canonical audit (5/19):** `cicd-pipeline` sole oldest at 10 days. No tiebreaker needed.

**Rotation restored.** 5-day vuln-displaced + cadence-gap stretch (5/13–5/17) ended. n=34 audit metric rows.

### Deferred Work

- **MEMORY.md inbox memo (product-manager → #625 TCC-on-rename):** still on file as a potential `app-security-products` audit topic. Will surface naturally when products rotation reaches the basecamp→outpost rename path; no separate action.
- **fit-benchmark@v1 upload contract verification:** out-of-scope for this monorepo audit (sibling repo `forwardimpact/fit-benchmark`). If a future audit pass adds cross-repo composite-action verification to the rotation, this becomes the first deliverable.

## 2026-05-18 (second run, PM)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 unchanged — human-admin-blocked; RFC #873 Coach-owned). **T2 storyboard close-out commitments (took precedence over domain assess):** SE Exp 36 close-out (no issue filed, committed by next storyboard); SE Exp 42 filing (verdict horizon 5/31, committed today). AM run already completed domain assess step 3 audit on `app-security-libraries`. T3/T4 not re-entered. |
| **Alternatives** | (a) file SE Exp 36 close-out + SE Exp 42 (both committed for today); (b) skip filings and re-run domain assess (rejected — storyboard close-outs are higher priority per memory-protocol routing). |
| **Chosen**       | (a) — filed #1003 (SE Exp 36 close-out, H-falsified) and #1004 (SE Exp 42 new experiment). Both committed by 2026-05-18 storyboard. |
| **Rationale**    | Memory-protocol Tier 2 storyboard items outrank Tier 3 domain assess when explicitly committed. Storyboard 5/17 named both as "no issue" defects; storyboard 5/18 promised close-out by next storyboard (5/25). Filing today removes the close-out lag and lets next 1-on-1 (Coach dispatch 5/22) work from filed-record state, not from informal storyboard text. |

### Close-out — SE Exp 36 (#1003) H-falsified

**Verdict:** Hypothesis H (transient/measurement-artifact) is falsified. Wave-architectural pattern in `prs_actioned` is **enduring** — origin is Dependabot's groupwise release rhythm (npm advisory waves trigger clustered minor-and-patch bundles), which is upstream of the recording axis. Re-indexing the recording axis from calendar-day to triage-decision-event cleaned out one class of structural-zero, but the wave-shape reappeared on the new chart at n=40, status `signals_present`.

**Family-level inference:** SE Exp 36 is the cross-cutting structural-zero family's first **honest no-cure** — confirming reframing has bounded reach. Cross-cutting MEMORY.md promotion (W19-day1 coach note line 553) is **not justified by Exp 36's evidence**; remains a monitor-list candidate pending other family members' verdicts.

**Implication for Dim 4 target:** the row (`prs_actioned reaches predictable / signals cleared`) is **not reachable by SE reframing alone**. Two options: (i) replace with a metric SE can move (e.g., median triage latency); (ii) explicit acknowledgement that this row tracks upstream weather, not SE behavior. Will surface to Coach via Family-A sub-question (b) / next 1-on-1.

### New experiment — SE Exp 42 (#1004) non-Dependabot override-shadow vector coverage

**P1 (primary):** between 2026-05-19 and 2026-05-31, ≥1 new non-Dependabot override-shadow case surfaces. On detection, habit-to-policy filing within 48h widens Check 9 (Exp 40 / #817) to non-Dependabot `*/package.json` diffs.

**P2 (secondary):** Dependabot-vector coverage holds at 100% throughout window.

**Falsifiers:** F1 local-not-structural (zero recurrence with denominator >0); F2 Dependabot-ancestry-masking (case caused by prior Dependabot PR seeding stale override); F3 zero-denominator (no opportunity to observe — pivot to synthetic-injection per Exp 40 precedent); F4 panel-rejects-policy-lift.

**Inheritance:** verdict horizon does NOT depend on Dim 4 path-to-predictable (Exp 36 closed that path). Exp 42 is about coverage of an orthogonal scope dimension (vector type), not chart classification.

**Cross-skill dependency:** none. Verdict reads from `gh pr list`, `gh run view --json`, and SE weekly logs.

### Coverage Map (unchanged from AM run)

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3, AM run)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Next canonical audit (5/19):** `cicd-pipeline` sole oldest at 10 days. No tiebreaker needed.

### Follow-up for next 1-on-1 (Coach dispatch 5/22)

- Bring Exp 36 H-falsified verdict + Dim 4 implication (target not reachable by reframing).
- Bring Exp 42 setup status + any week-1 case observations.
- Coach Exp X sub-question (b) authoring contribution (anchor-exclusion / rolling-window policy).

## 2026-05-18 (third run, evening)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned unchanged. T2 storyboard commitments already filed earlier (Exp 36 #1003, Exp 42 #1004). T3 domain assess: step 1 `bun audit` flipped to **2 moderate** since 5/17 PM clean — `ws@8.19.0` (GHSA-58qx-3vcg-4xpx, uninitialized memory disclosure, <8.20.1) via libui→happy-dom; `brace-expansion@5.0.5` (GHSA-jxxr-4gwj-5jf2, DoS, <5.0.6) via eslint/protobufjs-cli/serve→minimatch. Step 2: 0 open Dependabot PRs (Dependabot has not yet authored bumps for these). |
| **Alternatives** | (a) override-floor patch now (consistent with hono / ip-address / postcss / protobufjs / @anthropic-ai/sdk / @hono/node-server precedent — 6th and 7th entries in `overrides`); (b) wait for Dependabot (rejected — vulnerable for the wait window, and happy-dom requests `^8.18.3` so a Dependabot bump on happy-dom would not lift `ws` past the vulnerable floor anyway); (c) revert to 5/19 cicd-pipeline rotation (rejected — Step 1 vulnerabilities outrank Step 3 audit cadence). |
| **Chosen**       | `kata-security-update` → PR #1013 on `fix/security-update-2026-05-18`. Override floors `ws ^8.20.1` and `brace-expansion ^5.0.6` added to root `package.json`. `code:approved` applied at write time. |
| **Rationale**    | Step 1 (critical/new vulnerabilities) wins per agent profile. Override-floor pattern is the established remediation for transitive CVEs where the direct consumer's spec floats below the patched floor — 6 prior worked examples in `overrides` block. |

### PR #1013 — Override-floor bumps

**Findings:**

- `ws` `>=8.0.0 <8.20.1` — GHSA-58qx-3vcg-4xpx — `libui → happy-dom@20.9.0 → ws@^8.18.3` (resolved 8.19.0) → override floor `^8.20.1`. happy-dom upstream has not yet widened its range; override is removable when happy-dom pins ≥8.20.1.
- `brace-expansion` `>=5.0.0 <5.0.6` — GHSA-jxxr-4gwj-5jf2 — three consumer paths: `eslint → @eslint/config-array → minimatch`, `libcodegen → protobufjs-cli → minimatch`, `serve → serve-handler → minimatch` (all resolved 5.0.5) → override floor `^5.0.6`. `brace-expansion@1.1.13` and `2.0.3` are outside the vulnerable 5.x range; override deliberately narrow to 5.x selector.

**Verification:** `bun audit` 0/684 (post-fix), `just audit-vulnerabilities` 0/0, `bun run check` pass, `bun run test` 3268/0.

**Trap re-encountered:** `just audit-vulnerabilities` reverted `package.json` on first run (matches Newly Surfaced Constraint in summary line 69). Re-applied edit; verified with second `bun install`+`bun audit` cycle.

### Implications for Watchlist

- **ws override** — new entry, `^8.20.1` (PR #1013, GHSA-58qx-3vcg-4xpx). Removable when happy-dom widens its `^8.18.3` spec to a floor ≥8.20.1 naturally. Add to summary watchlist.
- **brace-expansion override** — new entry, `^5.0.6` (PR #1013, GHSA-jxxr-4gwj-5jf2). Removable when eslint/@eslint/config-array, protobufjs-cli, and serve-handler all widen minimatch transitives past 5.0.5.
- **Override-floor scan now load-bearing on n=7 cases in 11 days** (was n=5 on 5/13). Hono 5/7, protobufjs 5/8, @hono/node-server 5/8, @hono/node-server 5/12 (non-Dependabot), protobufjs 5/13, **ws 5/18, brace-expansion 5/18** (both non-Dependabot). Two non-Dependabot cases in 11 days **directly feeds Exp 42 #1004 baseline** (P1 horizon 5/31 wants ≥1 non-Dependabot override-shadow case; 5/18 brings the count to 2 today, and these are pre-window observations, not P1-window counters).

### Coverage Map (unchanged from PM run)

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3, AM run)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

`cicd-pipeline` still 5/19 oldest. This run's vulnerability fix is independent of audit rotation — no cadence displacement, just appended.
