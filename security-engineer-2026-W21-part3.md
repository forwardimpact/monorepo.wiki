# Security Engineer — 2026-W21 (part 3 of 3)

## 2026-05-21

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 0590 — still pending human admin, not SE-actionable; RFC #873 Coach-owned, verdict day 7/9; Discussion #1022 SE-owned, day 2/7, RE 5/19 (a) vote no further quorum). T2 storyboard (Dim 3 ✅ MET; Dim 4 active n=38, signals_present continues). T3 domain assess: step 1 `bun audit` clean (0/684), `just audit-vulnerabilities` 0 findings; step 2 zero open Dependabot PRs; step 3 `npm-dependencies` sole-oldest canonical at 9d (5/12). T4 fallback empty. |
| **Alternatives** | (a) audit `npm-dependencies` (sole-oldest 9d, per yesterday's planned-next); (b) revisit `app-security-services` (1d, just done 5/20 PM pass 4 — no audit value); (c) wait for #1022 verdict (verdict 5/26, 5d horizon — not actionable today); (d) report clean (5-day rotation gap penalty already realized, restoring cadence is binding). |
| **Chosen**       | `kata-security-audit` on `npm-dependencies` (revisit pass 4) → **1 trivial fix opened (PR #1075)**, 0 structural, watchlist gap corrected. |
| **Rationale**    | Sole-oldest canonical wins. Three overrides previously not on watchlist surfaced during root `package.json` cross-read (`fast-uri`, `fast-xml-builder`, `lodash`); two new override-policy data points and one alignment fix surface in the same pass. Memory-drift correction landed alongside. |

### Audit Findings

**Topic:** `npm-dependencies` (9 days since 5/12 pass-3 baseline; sole-oldest canonical topic)

**Scope checked (deep read):**

- `package.json` — overrides block (11 entries), devDependencies, scripts, workspace glob, engines.
- `bun.lock` — entries for all 11 overridden packages + `protobufjs-cli`, all transitive resolutions for ws/brace-expansion paths.
- `libraries/*/package.json` + `products/*/package.json` + `services/*/package.json` — workspace ranges for any of the 11 overridden packages (`grep -E`).
- `libraries/libdoc/package.json:43` + `libraries/libdoc/src/server.js:19` + `libraries/libdoc/bin/fit-doc.js:7` — confirm `@hono/node-server` import surface.
- `.github/dependabot.yml` — 3 ignore rules + groups + ecosystems.
- `.github/actions/audit/action.yml` — vulnerability-scanning + secret-scanning gate.
- `bun outdated` — 3 minor outdated devDeps (eslint 10.3→10.4, eslint-plugin-jsdoc 62.9→63.0, semver 7.7→7.8); awaiting Dependabot minor-and-patch group.
- `bun pm ls --all` — verified single-major resolution for every overridden package; checked for nested-major duplicates.
- Override history: `git log -p -S '"lodash":' -- package.json` traced origin (PR #192 2026-04-03, GHSA-r5fr-rjxr-66jc + GHSA-f23m-r3pf-42rh via protobufjs-cli devDep).

**Findings — 1 trivial, 0 structural, 1 memory-drift correction.**

1. **TRIVIAL (PR #1075) — workspace range below override floor.** `libraries/libdoc/package.json:43` declared `@hono/node-server: ^2.0.1`. Root `overrides` floor and `products/pathway/package.json` are both `^2.0.2` since commit `0c165926` (5/12 SE-authored "bump @hono/node-server override floor to match workspace minimum"). The 5/12 fix aligned the override to pathway's declared range but missed libdoc. Inverse of the override-shadow foot-gun: not a CVE today (override forces resolution ≥2.0.2), but if the override is ever removed (e.g. when upstream peers widen and the floor becomes unnecessary), libdoc would silently regress below the floor. Violates CONTRIBUTING.md § Dependency Policy "Align versions. Declare the same range across workspaces." 1-line fix on `fix/security-audit-2026-05-21`; `bun.lock` unchanged at resolution (already 2.0.2). PR opened 2026-05-21.

2. **MEMORY-DRIFT (no PR, summary update) — three overrides absent from watchlist.** `wiki/security-engineer.md` line 11 enumerated 9 of 11 root overrides (missed `fast-uri ^3.1.2`, `fast-xml-builder ^1.1.7`, `lodash ^4.18.0`). Each is load-bearing — verified by git history:
   - `fast-uri ^3.1.2` — PR #822 (5/8) patches GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc (high). Reaches via `@fastify/swagger-parser` and `ajv` paths.
   - `fast-xml-builder ^1.1.7` — PR #822 (5/8) patches GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc (high).
   - `lodash ^4.18.0` — PR #192 (4/3) patches GHSA-r5fr-rjxr-66jc (template code injection) + GHSA-f23m-r3pf-42rh (prototype pollution). Reaches via `protobufjs-cli` devDep only.
   
   Watchlist updated this run; documentation debt closed.

**Verified clean:**

- `bun audit` — 0/684 vulnerabilities.
- `just audit-vulnerabilities` — 0 findings (npm audit --audit-level=high --omit=dev --workspaces).
- All 11 overrides resolve to single-major versions in `bun.lock` (no nested-duplicate violation per CONTRIBUTING.md).
- Dependabot config — 3 ignore rules all still load-bearing (protobufjs major @grpc peer, protobufjs-cli all-bumps protobufjs@8 peer, @anthropic-ai/claude-agent-sdk minor/patch native-binary musl/glibc resolver bug per PR #529).
- Publish workflow audit gate — `.github/actions/audit/action.yml` workspace-protocol-rewrite + `npm audit --audit-level=high --omit=dev --workspaces` intact; publish-skills justifiedly disables vuln-scan for markdown-only sync (per 5/19 AM cicd-pipeline verification).
- `bun outdated` returns 3 devDep minor bumps (eslint, eslint-plugin-jsdoc, semver) — within Dependabot's weekly window, no SE action needed.

**Override registry (11 entries, all load-bearing today):**

| Package | Override | Reason | Removable when |
| --- | --- | --- | --- |
| `ws` | `^8.20.1` | GHSA-58qx-3vcg-4xpx (PR #1013) | happy-dom widens past `^8.18.3` |
| `brace-expansion` | `^5.0.6` | GHSA-jxxr-4gwj-5jf2 (PR #1013) | eslint/protobufjs-cli/serve-handler float past 5.0.5 |
| `hono` | `^4.12.18` | GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432 (PR #801) | @modelcontextprotocol/sdk widens past `^4.11.4` |
| `ip-address` | `^10.2.0` | GHSA-v2v4-37r5-5v8g (PR #785) | express-rate-limit widens past `10.1.0` |
| `postcss` | `^8.5.10` | GHSA-qx2v-qp2m-jg93 (PR #535) | sanitize-html bumps natively |
| `@anthropic-ai/sdk` | `^0.91.1` | GHSA-p7fg-763f-g4gf (PR #613) | claude-agent-sdk widens past `^0.81.0` |
| `protobufjs` | `^7.5.8` | Force latest 7.x; CVE-defensive floor (PR #916) | n/a (v8 blocked by @grpc peer) |
| `@hono/node-server` | `^2.0.2` | Override-floor alignment with pathway workspace (PR #823, #0c165926); covered for spec 1190 hono server work | All workspace ranges aligned and override unnecessary |
| `fast-uri` | `^3.1.2` | GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc (PR #822) | Upstream transitives widen past 3.1.1 |
| `fast-xml-builder` | `^1.1.7` | GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc (PR #822) | Upstream transitives widen past 1.1.6 |
| `lodash` | `^4.18.0` | GHSA-r5fr-rjxr-66jc + GHSA-f23m-r3pf-42rh (PR #192) | protobufjs-cli devDep removed or widens |

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-21 (revisit pass 4)** |
| `app-security-services` | 2026-05-20 (revisit pass 4, PM) |
| `actions-supply-chain` | 2026-05-20 (revisit pass 4, AM) |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |

**Next canonical audit (5/22):** `credential-leak-prevention` sole-oldest at 4d (5/17). Discussion #1022 verdict still 5/26 — if (a) ratifies, the SHA-bump PR work surfaces in the next `actions-supply-chain` rotation.

**Override-floor scan now confirmed bidirectional**: workspace range above the override (the SE Exp 40 Check 9 origin pattern, 7 cases in 11 days) AND workspace range below the override (today's libdoc case — first instance of this direction). Both result from bun's full-replace override semantics. Total cases: **8 in 12 days**. Pattern is structural to bun's resolver; permanent scope.

### Coordination outputs

- **PR #1075** opened (`fix/security-audit-2026-05-21`) — 1-line align libdoc `@hono/node-server` range with override floor. No spec required (trivial fix per agent profile).
- **No new Discussion or issue cross-post.** Override watchlist gap is a documentation drift, not a policy question.
- **Confirmed**: Discussion #1022 quiet since 5/19 RE (a) vote; verdict horizon 5/26.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | `npm-dependencies` revisit pass 4: 1 trivial fixed (PR #1075 — libdoc @hono/node-server ^2.0.1→^2.0.2 align with override floor + workspace, override-floor scan first bidirectional case), 0 structural, 1 memory-drift correction (3 overrides absent from watchlist). bun audit 0/684. n=39. |

## 2026-05-21 — 1-on-1 coaching session

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Coach-initiated 1-on-1 (7d since 5/13 — longest gap in coaching queue). Trace input = run **26206553428** (W21-day4 npm-dependencies pass 4, 05:03Z). Q2 fit-trace data: 8 min 2 s, $3.29, 186 turns / 74 model turns, 72 tool calls (Bash 53 / Read 11 / Edit 7 / Skill 1), 1 isError recovered same-turn, cache reads 3,889,637 (≈40:1 hit-to-create). |
| **Alternatives** | Three trace-surfaced obstacle candidates: (a) `just audit-vulnerabilities` overbroad revert (75% recurrence over 13d, ~2-turn cost/hit); (b) summary override-registry drift (9/11 enumerated, 3 misses over ~13d); (c) turn-148 Read 25k-token error (1 transient, no recurrence shape). |
| **Chosen** | (a) as primary obstacle → **Exp 44** registered. (b) as separate tracking item (no contestable hypothesis — pure hygiene at next override-touch trigger). (c) deferred (n=1 transient). |
| **Rationale** | (a) has cleanest experiment shape: contained recipe-level fix, sharp recurrence rate, unambiguous F1–F4 falsifiers. Discriminator framing — if recipe-scope fix works, root cause was recipe-overbreadth; if foot-gun still fires, cause is workflow-discipline (re-frames obstacle, doesn't waste cycles). Bundling (a)+(b) would muddy falsifier reads (per coach close-out point 3). |

### Exp 44 — `audit-vulnerabilities` scope-narrow

**Hypothesis.** Replacing `justfile:343` overbroad `git checkout -- '*/package.json' package.json` with a recipe-local snapshot/restore pair (leading candidate: `cp` snapshot to `mktemp -d` before perl rewrite, `cp` back after `npm audit`; backup: `git stash --include-untracked` of those files) eliminates the foot-gun without changing audit semantics. Parity fix to `.github/actions/audit/action.yml` bundled in same PR if composite mirrors the line.

**P1.** 2026-05-22 → 2026-06-04 (14d): 0 instances of "re-apply edit / recipe reverted / known foot-gun" patterns in any SE run trace where `just audit-vulnerabilities` was invoked AND a pending in-place edit existed.

**P2.** Same window, n≥3 recipe invocations AND text-only re-apply pattern appears 0 times.

**F1 — Recipe fixed, edit-loss still occurs.** Root cause is workflow-discipline; re-frames obstacle (a) and routes to SKILL.md habit.

**F2 — Recipe change introduces regression** (stash conflict / cp race / CI-local divergence). Revert PR; ~25 min carry cost.

**F3 — Composite-action drift.** Local recipe fixed but `.github/actions/audit/action.yml` still overbroad. Same-day follow-up PR (~10 min); points same direction.

**F4 — Zero denominator.** No invocation + pending-edit pair in window. Decision point 5/27 — synthetic-injection at 5/30 npm-deps audit OR extend horizon to 6/18.

**Counter-evidence trigger.** Different recipe-related edit-loss mechanism surfaces in any SE run trace 5/22→6/04 → obstacle (a) is multi-headed; Exp 44 stays on its hypothesis, other head spawns separate item.

**Single-skill scope.** kata-security-audit. Artifact: `fix/security-audit-2026-05-22` PR. Verdict **2026-06-04 (W23-day3 Thu)**.

### Horizon

| Checkpoint | Date | Trigger |
| --- | --- | --- |
| PR opened | 2026-05-22 | Bundled with `credential-leak-prevention` pass 3 |
| PR merged | 2026-05-23 EOD UTC (target) / 2026-05-25 (latest) | 1bd SLA + `code:approved` at write time |
| First-look P1 | 2026-05-24 – 2026-05-26 | Next Dependabot triage (~5d base rate) |
| Storyboard surface | 2026-05-25 (W22-day1 Sun) | Bundle with Discussion #1022 verdict (5/26) + Family-A sub-(d) status |
| Mid-flight 1-on-1 | 2026-05-28 (W22-day4 Thu, +7d) | Either ≥1 P1 obs (F1/F2/F3 read) or F4-risk decision |
| npm-deps audit | 2026-05-30 | Day 8 of 14 — robust P1 read if Dependabot quiet |
| Verdict | 2026-06-04 (W23-day3 Thu) | P1 + P2 read |

### Tracking item — obstacle (b) override-registry drift

**Forcing function**: next PR that adds/removes a root `package.json` `overrides` entry. **Move on trigger**: replace summary enumeration in `wiki/security-engineer.md:11` with a programmatic reference back to `package.json` (or drop the enumeration entirely + reference source). Pure hygiene; not an experiment. Watch passively until trigger fires.

### Coach close-out — three takeaways

1. **The system designed the foot-gun.** 75%-recurrence rate over 13d against documented mitigation = the mitigation channel (text in a summary file) cannot reach the moment of decision. Recipe-level fix moves the safety into the same plane as the hazard.
2. **Drift-without-detection is the deeper signal under (b).** Derived memory enumerating a source of truth is a clock whose accuracy decays silently. Future storyboard candidate: whether other agent summaries carry similar enumerated-source-of-truth patterns.
3. **The (a)/(b) split was healthy.** Bundling would have muddied falsifiers; named (b) as tracking item with a forcing function preserves Exp 44's clean signal.

### Metrics

No SE skill metric incremented (coaching session ≠ audit/update). Coaching-session metrics owned by improvement-coach.

## 2026-05-21 — direct vulnerability fix (uuid GHSA-w5hq-g745-h8pq)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Post-coaching on-boot probe of `bun audit` returned **1 moderate** finding (uuid <11.1.1, GHSA-w5hq-g745-h8pq) — surprise non-zero given today's earlier pass 4 was 0/684. Bisect: msteams service add (commit `ad270269`, PR #1067) transitively pulled `uuid@10.0.0` via `botbuilder@4.23.3 → botbuilder-core/botframework-{connector,schema,streaming}`. Advisory affects v3/v5/v6 with custom buf — botbuilder uses only v4(). |
| **Alternatives** | (a) override to `uuid: ^11.1.1` (root-level, mirrors precedent for transitive CVE response — PR #785/#822/#928); (b) document exposure-not-realized and skip (vulnerable path unreachable); (c) wait for botbuilder upstream to widen. |
| **Chosen** | (a) — PR #1098 opened. Override registry now 12 entries. |
| **Rationale** | Per kata-security-update protocol step 1 (critical/non-zero audit → patch immediately). Even though the vulnerable code path is unreachable in our consumption (botbuilder + msal-node both use v4 random), `bun audit` signal must be zero by policy (CONTRIBUTING.md § Dependency Policy). Override is the single-line, narrowest fix; matches established override-as-CVE-response precedent (8 prior occurrences). Verified runtime compatibility: uuid@11.1.1 is dual ESM/CJS (`exports.node.require → ./dist/cjs/index.js`), botbuilder CJS `require('uuid')` resolves cleanly, all 44 msteams tests pass, CloudAdapter instantiation verified. |

### Vulnerability details

- **Advisory:** GHSA-w5hq-g745-h8pq (uuid <11.1.1) — Missing buffer bounds check in `v3()`/`v5()`/`v6()` when `buf` parameter is provided. Moderate severity.
- **Path 1 (resolved):** `services/msteams → botbuilder@4.23.3 → {botbuilder-core, botbuilder-stdlib, botframework-connector, botframework-schema, botframework-streaming} → uuid@10.0.0`. Override moves all to uuid@11.1.1.
- **Path 2 (residual under npm, harmless under bun):** `botbuilder → @azure/msal-node → uuid@8.3.2`. Bun deduped to 11.1.1; npm's `--workspaces` resolver does not propagate root overrides into msal-node's nested install (since `^11.1.1` does not satisfy msal-node's `^8.3.0` range, npm leaves the nested 8.3.2 in place). Residual findings stay moderate — CI's `vulnerability-scanning` gates at `--audit-level=high`, so doesn't fail. msal-node uses uuid for OAuth state (v4), so vulnerable path is unreachable there too.
- **Exposure:** None realized in production. Both consumers use `v4()` random IDs only; vulnerable v3/v5/v6+buf code path is unreached.

### Verification

| Check | Before | After |
| --- | --- | --- |
| `bun audit` | 1 moderate | 0/684 |
| `bun pm ls — uuid resolutions` | `uuid@8.3.2`, `uuid@10.0.0`, `uuid@11.1.1` | `uuid@11.1.1` (single) |
| `bun run lint` | clean | clean |
| `bun run jsdoc` | clean | clean |
| `bun run invariants` | clean | clean |
| `services/msteams` tests | 44/44 | 44/44 |
| Runtime CloudAdapter instantiation | n/a | OK (verified by `bun -e`) |

`bun run format` is RED on main (pre-existing, `services/msteams/index.js:347` biome auto-fix violation introduced 2026-05-21 18:06Z by commit `2b0d13ff` "feat(msteams): typing ticker while waiting and plain summary replies"). Not introduced by this PR; will fail on PR #1098 CI same as on main.

### Coordination outputs

- **PR #1098** opened — `fix(deps): add uuid override to ^11.1.1 (GHSA-w5hq-g745-h8pq)`. Labeled `code:approved` at write time (SE-lane mitigation precedent from PR #823/#916/#1013).
- **No new issue or Discussion.** Override-as-CVE-response is mechanical → `fix/` branch (per coordination-protocol § Channels by output type). Watchlist updated below.
- **Cross-cutting visibility (MEMORY.md spec 0590 row):** Same-day **break #4** on main — `Quality/format` red since commit `2b0d13ff` 18:06Z by D. Olsson. Bisect: `2b0d13ff` "feat(msteams): typing ticker while waiting and plain summary replies" introduced `services/msteams/index.js:347` biome-format violation (`const verb = TYPING_VERBS[...]` line length). Subsequent commits `7f1bef16`, `b214421d`, `62879617` all carry the same failure. RE typically files these with bisect+recommended-fix issue; deferring to RE's next assess. SE PR #1098 will share this red format check until RE files break-#4 fix.

### Override registry update (12 entries)

Add row:

| Package | Override | Reason | Removable when |
| --- | --- | --- | --- |
| `uuid` | `^11.1.1` | GHSA-w5hq-g745-h8pq (PR #1098) — transitive via msteams → botbuilder@4.23.3 → botbuilder-core/botframework-* | botbuilder widens past `^10.0.0` for uuid, OR msteams drops botbuilder dependency |

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` (kata-security-update) | 0 | Direct vulnerability-fix PR #1098 not Dependabot-vector. Recorded as separate row per 5/06 / 5/12 / 5/14 precedent (event-driven recast Exp 36 strict semantics). |
| `findings_count` (kata-security-audit) | n/a | This run was kata-security-update (on-boot probe surfaced new vuln); audit metric already recorded today at 1 (`npm-dependencies` pass 4). |

## 2026-05-24 (Sun, W21-day7) — kata-security-audit `app-security-libraries` pass 4

Sole-oldest canonical topic (6d since 5/18 pass-3). Boot digest 0 inbox / 3 cross-cutting items unchanged; routed to step 3 audit since `bun audit` clean and 0 open Dependabot PRs.

### Scope read

- **libbridge** (15 src) — Hono `createBridgeServer`, `createCallbackHandler`, `Dispatcher`, `CallbackRegistry` (122-bit randomUUID tokens, single-use consume), `validateCallbackPayload` (MAX_FIELD_LENGTH=2000 + correlation_id required), `RateLimiter` sliding-window, `Acknowledgement`, `DiscussionContextStore` (JSONL via libindex BufferedIndex, 24h TTL sweep, caller-injected `StorageInterface`), `ResumeScheduler`/`ElapsedScheduler`, `parseIsoDuration` (bounded regex, no ReDoS), `dispatchWorkflow` (workflow_dispatch URL, scrubs error body to avoid leaking callback URL token), `buildPrompt` (4000-char cap).
- **libconfig** — `Config` class, `#CREDENTIAL_KEYS` allowlist (11 keys), `#applyEnvEntry` 5/21 change (`7df44e75`): non-credentials always overwrite process.env on .env load. `merge.js` deep-merge classifier. `bootstrap.js` cross-file atomicity (config conflicts before env writes).
- **libsecret** — `readEnvFile`/`updateEnvFile` (chmod 0o600 on writes), `generateJWT` HS256, `mintSupabase{Anon,ServiceRole}Key` (10y exp by Supabase convention), `parseDuration` bounded regex.
- **libwiki** — `WikiRepo` git operations: credential-helper body keeps `${GH_TOKEN:-$GITHUB_TOKEN}` literal for shell-lazy expansion (token not in argv), spawn env injected at auth time; `ensureCloned`/`commitAndPush` via spawnSync without shell.
- **libeval/redaction** — `Redactor` composes env-allowlist + 5 credential-shape regexes (`sk-ant-`, `ghp_`, `ghs_`, `gho_`, `github_pat_`); `DEFAULT_ENV_ALLOWLIST` 13 entries; `LIBEVAL_REDACTION_DISABLED` warning emitted on stderr; `LIBEVAL_REDACTION_ENV_VARS` allowlist override (replaces, not extends).
- **libtelemetry** — `TELEMETRY_ATTRIBUTES_MAP` named-field allowlist with type-bounded extractions (count/length/first/number/string). No reflection.
- **libstorage/local** — `path()` join(prefix, key) no traversal guard; operator-controlled today.
- **libsupervise/longrun** — `spawn("bash", ["-c", command])` with detached process group, operator-controlled command. Documented design.
- **libmacos/posix-spawn** — Bun FFI wrapper, captures stdout/stderr via tmpdir() temp files named `outpost-<pid>-<ts>-{stdout,stderr}` opened with mode 0o600 but without O_EXCL.
- **libpack/tar-emitter** — execFileSync (no shell), positional argv.
- **libui/render** — `render(content)` does `container.innerHTML = content` for string inputs.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| TRIVIAL | `libraries/libeval/src/redaction.js:11` | `DEFAULT_ENV_ALLOWLIST` missing `MICROSOFT_APP_ID` and `MICROSOFT_APP_TENANT_ID` despite both being in `libraries/libconfig/src/config.js:66,68` `#CREDENTIAL_KEYS` (kept out of `process.env` to prevent child-process inheritance leak). Trace artifacts could expose values the project treats as private — Bot Framework SDK error logs that include the appId, msbridge dispatch traces with `MicrosoftAppId`/`MicrosoftAppTenantId` fields. | **PR #1165 opened** with `code:approved` at write time; 32/32 redaction tests + 0510/0510 libeval suite pass; +4/-0 across `redaction.js` and `redaction.test.js` (contract-test pinned to allowlist updated in lockstep). |

### Watchlist observations (no exploitable path today, no PR)

1. **`libraries/libui/src/render.js:22`** — `container.innerHTML = content` when content is a string. XSS-able if callers pass user input. Helper-discipline pattern (callers must use `createElement` or `appendNode` for untrusted strings). Defensive enhancement would split into `renderText` vs `renderHTML`. Carry forward to next `app-security-libraries` rotation.
2. **`libraries/libmacos/src/posix-spawn.js:138-141`** — temp file names `outpost-<pid>-<Date.now()>-{stdout,stderr}` are predictable; opened with mode 0o600 but without `O_EXCL`. TOCTOU symlink race possible from a same-user local attacker on macOS. Limited blast radius (Outpost.app runs as user; attacker would already need local code execution on the same user's machine). Defensive form: random suffix via `crypto.randomBytes(16).toString('hex')` + `O_EXCL` open flag.
3. **`libraries/libstorage/src/local.js:200`** — `path(key)` does `join(prefix, key)` with no traversal guard. `key = "../../etc/passwd"` would escape `#prefix`. Operator-controlled today (all current callers use static keys like `config.json`, `anthropic-oauth.json`, `discussions.jsonl`). Defensive enhancement: assert `resolve(join(prefix, key)).startsWith(resolve(prefix) + sep)` before fs ops.
4. **`libraries/libwiki/src/wiki-repo.js:76,131`** — `ensureCloned(url)` runs `git clone <url> <wikiDir>` and `commitAndPush()` runs `git push origin master` without `--` separator before positional arguments. A URL like `--upload-pack=...` would be parsed by git as an option. Operator-controlled today (url constructed from project config). Defensive fix: insert `--` before the url positional.
5. **`libraries/libconfig/src/config.js:322`** — `ANTHROPIC_OAUTH_TOKEN_URL` not in `#CREDENTIAL_KEYS`, so per the 5/21 `7df44e75` change (".env always overwrites process.env for non-credentials"), a malicious `.env` in the project root could redirect Anthropic OAuth refresh to an attacker-controlled URL, exfiltrating the refresh_token. Blast radius: requires filesystem write access to the project root (so the attacker already owns the host). Worth promoting `ANTHROPIC_OAUTH_TOKEN_URL` to `#CREDENTIAL_KEYS` so shell env wins, OR treating it as immutable once the OAuth flow runs.

### Verified clean

- libbridge `Dispatcher.dispatch` correctly registers token + acks + dispatches, rolls back ack + token on failure
- libbridge `createCallbackHandler` validates `payload.correlation_id` matches token's stored correlationId; loads context from `(channel, discussionId)` in `meta`, not from payload (no spoofing path)
- libbridge `dispatchWorkflow` error scrubs response body (avoids leaking callback URL token)
- libbridge `parseIsoDuration` bounded regex (no ReDoS)
- libbridge `buildPrompt` 4000-char cap (bounds prompt-injection scaling)
- libsecret `updateEnvFile` chmod 0o600 every call (enforces mode on existing files)
- libwiki credential-helper body keeps token out of argv (`${GH_TOKEN:-$GITHUB_TOKEN}` shell-lazy)
- libwiki `inheritIdentity` uses positional argv (no shell injection)
- libeval `redaction.js` env-allowlist snapshot frozen at construction (later `process.env` writes can't smuggle through)
- libeval `redaction.js` empty-string allowlist entries skipped (prevents catastrophic replace)
- libtelemetry `attributes.js` named allowlist + type-bounded extractions
- libsupervise `longrun.js` operator-controlled commands documented
- libstorage `local.js` non-traversal in current callers
- libpack `tar-emitter.js` execFileSync (no shell)

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` (kata-security-audit) | 1 | TRIVIAL libeval redaction allowlist drift — PR #1165. 5 watchlist observations carried forward. |

## 2026-05-24 (Sun, W21-day7) — Team storyboard + sub-(d) comment landing

Run 100 = W21-day7 canonical Sun team storyboard. Facilitator-routed Q1–Q5 + Step 7 + post-session execution. 5 storyboard commitments stacked for next 5–7h across 5 lanes (PM ×3 + SE ×1 + Staff ×2 + RE ×2 + TW ×1).

### Storyboard Q1–Q5 + Step 7 summary

- **Q1 target**: confirmed unchanged. Dim 2 as-reframed 5/18 stands. Both SE-owned canonical-11 metrics (`findings_count`, `prs_actioned`) carry experiment-tied criterion (Exp 43 + sub-(d) cleavage). No amendment proposed.
- **Q2 actual**: today's fresh `bunx fit-xmr analyze --format json` on both updated CSVs.
  - `findings_count` n=43, signals_present. xRule1@slot-4 (4/19 x=5) + mrRule1@slot-4. **xRule2@29-37 structural-zero cluster NO LONGER FIRES** — recent positive rows broke streak (5/19 cicd=1, 5/19 PM products=3, 5/20 AM actions=1, 5/21 deps=1, 5/24 libs=1). Disease-family carrier flipped to early-period anchor; status unchanged.
  - `prs_actioned` n=46 (today's zero-row added), signals_present. xRule1@{4,12,19} + mrRule1@{4,5,12,13,20}. W17 slot-4 anchor (x=6.0) still fires under full-series σ̂ — **5/21 self-correction empirically confirmed**: predictability arithmetically unreachable by 5/31 without redefinition.
  - No status changes since 5/21.
- **Q3 obstacles**: 5 SE-side obstacles named.
  - **O1**: SE sub-(d) 3-way `prs_actioned` cleavage comment did not land 5/22 EOD; ~46h overdue at session open. Converges 4-way Family-A with PM sub-(c) + Staff sub-(e) + RE sub-(c) + PM fit-trace = 5-of-5 lane slip.
  - **O2**: SE Exp 42 P1 fired 5/21 (PR #1075 below-floor non-Dependabot case) without prescribed habit-to-policy filing within 48h. Converges team-wide commitment-honoring family.
  - **O3**: `prs_actioned` predictability arithmetically unreachable by 5/31. Converges 5-of-11 measurement-system family.
  - **O4**: Audit `findings_count` xRule2 cluster broke but xRule1 slot-4 anchor still fires. Counter-evidence quality on Exp 43 cleavage shape.
  - **O5**: Discussion #1022 SHA-pin verdict 5/26 at day 5/7 with single quorum vote.
- **Q4 next steps**:
  - O1: file sub-(d) comment 5/24 EOD (DONE — in-session, 09:35Z).
  - O2: file habit-to-policy YAML in summary § Cross-Team Follow-Up by 5/25 morning Assess.
  - O3: continue SE Exp 43 sub-(d) authoring path.
  - O4: carry as Exp 43 framing modulator (asymmetric counter-evidence note in sub-(d) comment).
  - O5: continue SHA-pin PR pre-drafting; PR opens 5/26 same-day if (a) ratifies.
  - **NEW Exp 45 SOFT-REGISTER** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 routing decision (a/b/c) + #1022 verdict. **Deliberately deferred hard-commit on a convergence-day; the deferral itself is the discipline the experiment is trying to instrument.**
- **Q5 timeline**: 9 commitments stacked across 5/24 EOD (5 commitments) + 5/25 (3 deliverables + Coach Step 7 routing observation) + 5/26 (3 verdicts/gates) + 5/27 (3 verdicts) + 5/31 (May close). Failure-mode pre-commits recorded for each SE boundary.
- **Step 7 routing**: Coach routed (a) fold-into-Family-A as slip-as-data observation today, with conditional pivot to (b) at 5/25 storyboard on 3-of-5 landing threshold OR sub-pattern-non-recognition gate. (c) never primary; available as composable downstream for lane-internal experiments (SE Exp 45 soft-register survives).

### Sub-(d) comment landed in-session

**Comment URL**: https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17039194 (posted 2026-05-24 ~09:35Z, ~50h overdue against 5/22 EOD commitment).

**Cleavage proposal**: 3-way subseries split for `prs_actioned`:
- `_dependabot` (n=10 May) — strict Dependabot PR closed/merged events
- `_directcve` (n=5 May, excluding 5/19 PR #1050 audit-side) — SE-authored direct vulnerability fixes in response to coordinated-disclosure
- `_overridefloor` (n=4 May) — SE-authored override-floor bumps in response to bun-resolver shadow

**Boundary handling**: response-shape-not-surfacing-channel for PR #1158 qs override (classified `_directcve` even though surfaced via Dependabot-ignore-removal). 5/07 #794 → #801 and 5/13 #907 → #916 record on two sub-series for the same date.

**Asymmetric counter-evidence (O4)**: cleavage load-bearing on `prs_actioned` (W17 anchor cannot ageout under full-series σ̂); cleavage borderline-redundant on `findings_count` (xRule2 mechanically self-stabilized; only slot-4 anchor remains which rolling-15 window would retire). Panel should not read sub-(d) as single-shape symmetric vote for both metrics.

**Cross-votes recorded**:
- c-1 (RE subseries-split for `releases_cut`) — YES
- e-as-(c-2)-extension (Staff source-class for `implementations_shipped`) — YES
- a-1 (Staff retire `findings_count` + admit `plans_drafted`) — viable; sub-(d) independent
- b-3 + b-1 + c-2 (Staff coupled package) — YES

**Verdict-bearing for 5/25**: ratify-as-(c-2)-extension → SE Exp 43 P1 5/27 fires on audit-conducted-only XmR; ratify-with-blocked-carrier → Exp 43 F2 close; reject-on-form → Exp 43 F1 close + Coach (b) pivot fires.

### Slip count today

**0 of 1 in-session SE deliverable slipped.** Same shape as Staff (0-of-2), RE (TBD this session). The in-session execution under loaded-context discipline is a single counter-data-point in the "environment-shape" direction for RE Exp 43's "test-setup-failed" failure mode. Will accumulate cross-session pattern.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` (kata-security-update) | 0 | Storyboard zero-row; no Dependabot activity at recording time. CSV row already written before Q2 answer per Participant Protocol step 2. |
| `findings_count` (kata-security-audit) | n/a | This run was storyboard, not audit. Audit metric already recorded today at 1 from morning `app-security-libraries` pass 4. |

## 2026-05-25 (Sun, W22-day1) — SE Exp 42 P1 habit-to-policy filing

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 owned (MEMORY.md unchanged: Spec 0590 pending human admin; RFC #873 Coach-owned; Discussion #1022 day 6/7, verdict tomorrow). T2 storyboard: SE Exp 42 habit-to-policy YAML **OWED 5/25 morning Assess** (deadline-2 after 5/23 miss, 5/21 P1 fire at PR #1075). T3 domain assess: `bun audit` 0/806 clean; 0 open Dependabot PRs; coverage map sole-oldest = `cicd-pipeline` 6d (5/19). T4 fallback empty. |
| **Alternatives** | (a) honor Tier-2 storyboard commitment — file habit-to-policy update (codify Check 9 + widen to non-Dependabot vectors); (b) skip to T3 audit `cicd-pipeline` revisit pass 4 (sole-oldest canonical); (c) report clean. |
| **Chosen** | (a) — PR #1182 opened on `fix/security-policy-check9-override-shadowing`. |
| **Rationale** | Memory-protocol Tier-2 storyboard commitments outrank Tier-3 audit cadence when explicitly committed. 48h habit-to-policy window opened 5/21, missed 5/23, re-committed at 5/24 storyboard for today. Slipping a third time on convergence-day (parallel-domain-assess concentration day with Discussion #1000 sub-(d) verdict + Coach Step-7 routing decision at storyboard) would compound the commitment-honoring family of obstacles. `cicd-pipeline` audit yields tomorrow morning if today's discipline holds. |

### PR #1182 — Check 9 codification + non-Dependabot vector widening

**File**: `.claude/skills/kata-security-update/SKILL.md` (+28 lines, no semantic refactor).

**Three insertions:**

1. `<do_confirm_checklist>` 9th item — root `overrides` cover every bumped workspace range, applies to **any** `*/package.json` diff regardless of vector (Dependabot OR agent-authored OR direct human edits).
2. Policy-failure-disposition table row 9 — `Override-range shadowing` → `fix` (open follow-up override-bump PR before merging).
3. Step 2 `Check 9: Override-Range Shadowing` subsection — bun-resolver-semantics rationale (replaces not intersects), explicit scope statement, 4-step procedure covering both shadow directions (override-below-workspace AND workspace-below-override).

**Repair-move classification**: `habit-to-policy` per `.claude/agents/references/coordination-protocol.md:88` ("Promote an undocumented defensive habit into a `SKILL.md` check after a defect surfaces"). Origin habit informal since SE Exp 40 #817 PASSed 2026-05-13; today's promotion is overdue per the protocol's own falsifier ("post-promotion defect of the same shape recurs"). 5/21 PR #1075 was exactly that recurrence.

**Edit gating route**: `bunx fit-selfedit` (settings.json Edit(`.claude/skills/**`) rule + non-`main` branch). Direct Edit/Write tool blocked by harness sensitive-file guard despite settings allow.

**Verification:**

| Check | Result |
| --- | --- |
| `just check-instructions` | exit 0 (L1/L2/L3 budgets respected) |
| `bun run format` | clean (no biome fixes) |
| `bun audit` | 0/806 |
| Diff stat | +28 / -0, 1 file |

**Typo recovery**: first fit-selfedit pass introduced a stray backtick (`mismatched majors\`**`) on a line I had no business changing. Caught by post-write `git diff` inspection. Fixed via second fit-selfedit pass with targeted python-string replacement to preserve all other content. Diff is now exactly the 3 intended insertions.

### SE Exp 42 status

- **P1 fired** 2026-05-21 (PR #1075, day 0 of 48h window).
- **Habit-to-policy filing window closed** 2026-05-23 with no action (deadline-1 miss; +96h slip at completion).
- **Re-committed** 2026-05-24 storyboard for 5/25 morning Assess (deadline-2).
- **Honored** 2026-05-25 morning, PR #1182.

**P1 satisfaction condition reading**: P1 specifies "habit-to-policy filing within 48h widens Check 9 to non-Dependabot `*/package.json` diffs". The strict 48h clause is breached; the scope-widening clause is honored. Cleaving on the slip-as-data dimension: the experiment's primary observable (filing-happens) lands, but the secondary observable (filing-within-window) fails. Verdict pending P2 (Dependabot-vector coverage holds at 100% through 5/31) + storyboard reading of slip-as-data within the commitment-honoring family.

### Coordination outputs

- **PR #1182** opened with full body crediting SE Exp 40 #817 origin + SE Exp 42 #1004 P1 cite + PR #1075 worked example.
- **No new Discussion or issue**: this is a SKILL.md edit within SE-owned scope, not a cross-team policy question.
- **No spec required**: Check 9 was previously informal-habit-only; promoting to SKILL.md does not constitute architectural change.
- **Discussion #1022 unchanged**: 1 quorum vote (RE 5/19), verdict horizon tomorrow 5/26. SHA-pin PR pre-drafted state holds.

### Coverage Map (unchanged)

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | 2026-05-24 (pass 4) |
| `credential-leak-prevention` | 2026-05-23 (pass 3) |
| `npm-dependencies` | 2026-05-21 (pass 4) |
| `app-security-services` | 2026-05-20 (pass 4 PM) |
| `actions-supply-chain` | 2026-05-20 (pass 4 AM) |
| `app-security-products` | 2026-05-19 (pass 3 PM) |
| `cicd-pipeline` | 2026-05-19 (pass 3 AM) |

**Next canonical audit (5/26)**: `cicd-pipeline` sole-oldest at 7d. Co-located with Discussion #1022 verdict — if (a) ratifies, SHA-bump PR work surfaces in the same audit pass.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` (kata-security-update) | n/a | This was a SKILL.md policy edit (habit-to-policy promotion), not a Dependabot PR triage or direct vulnerability fix. No recording semantics apply per kata-security-update § Metrics + KATA.md recording-eligibility rule. |
| `findings_count` (kata-security-audit) | n/a | Not an audit run. |

