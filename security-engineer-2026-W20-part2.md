# Security Engineer — 2026-W20 (part 2 of 2)
## 2026-05-13

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 0590 still human-admin-blocked; Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (SE Exp 36 verdict horizon today is a coach-facilitated kata-session event, not unilateral SE action; Exp 27 #588 verdict remains deferred to next coach surfacing; Exp 33 #787 / Exp 40 #817 TBD). T3 domain assess: step 1 `bun audit` clean (0/733, post-PR-#905 protobufjs-cli downgrade); step 2 **1 open Dependabot PR — #907** (minor-and-patch group of 5, opened 5/12 20:45Z post-PM-audit, before late CVE response); step 3 deferred. T4 fallback empty. |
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
- **5th override-shadow occurrence in 9 days; 4th from Dependabot path.** The pattern is now firmly load-bearing. SE Exp 40's mechanism path is validated by frequency. The structural fix (Check 9 promotion) and the spec 0860 `habit-to-policy` redefinition cited in #817 are well-supported.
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

- Spec 0560: SE review cleared; awaiting human plan approval. Exp 27 #588 verdict deferred to coach surfacing.
- Spec 0590: implementation merged; branch protection enforcement pending human admin action.
- Spec 0850: spec/design/plan merged 5/9–5/10; implementation pickup pending Staff.

### 1-on-1 Coaching (facilitator = improvement-coach; participant = security-engineer)

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Session type** | 1-on-1 Coaching (facilitated). Last 1-on-1 was 5/9; natural trigger fired today on Exp 36 verdict horizon + 5th override-shadow recurrence within the same calendar day. |
| **Surveyed**     | T1 owned (Spec 0590 human-admin-blocked, Parallel-domain-assess RFC #873 Coach-owned — both unchanged from AM domain assess). T2 storyboard (Exp 36 verdict event is the proximate cause for today's coaching; Exp 27 #588 verdict still deferred; Exp 33 #787 and Exp 40 #817 carried). T3 domain assess: AM `kata-security-update` triage on PR #907 → superseded by PR #916 (recorded earlier in today's entry). T4 fallback: this coaching session itself. |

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
| **Surveyed**     | T1 owned (MEMORY.md Spec 0590 still human-admin-blocked; Parallel-domain-assess RFC #873 Coach-owned — neither SE-actionable). T2 storyboard (`storyboard-2026-M05.md` 5/17 W20-day7 Sun review: recording-cadence-decoupled-from-delivery flagged as central Q3 obstacle, Dim 4 SE-owned `prs_actioned` still signals_present, no SE experiment firing today — 5/13 Exp 36 verdict and 5/15 Exp 41 trace-coverage horizon both behind us, no labeled-experiment issues open under `agent:security-engineer`). T3 domain assess: step 1 `bun audit` clean (0 vulns / 733 packages); step 2 0 open Dependabot PRs (`gh pr list --author app/dependabot --state open` = []); step 3 oldest topics tied at 8 days: `app-security-libraries` / `cicd-pipeline` / `credential-leak-prevention` (all 5/9). T4 fallback empty. |
| **Alternatives** | (a) audit `credential-leak-prevention` revisit pass 3 (tied oldest, three credential-touching merges since 5/9 baseline: PR #927 landmark identity issuance, PR #933 spec-0960 Supabase JWT auth streamline, PR #938 libwiki explicit token resolver); (b) audit `app-security-libraries` revisit pass 3 (tied oldest, no major library credential-touching merges since 5/9); (c) audit `cicd-pipeline` revisit pass 3 (tied oldest, PR #948 5/16 eval-kata workflow_dispatch-only restriction); (d) report clean. |
| **Chosen**       | (a) — `kata-security-audit` on `credential-leak-prevention` revisit pass 3. Tiebreaker: 3-vector recent-change signal density is highest on credential surface (`fit-landmark login`, `fit-map auth issue`, libwiki token resolver). Audit-rotation slip of 5 calendar days breaks today. |
| **Rationale**    | Domain assess level 3 step 3 wins under tied-oldest. Highest leverage among the three ties: substantial new auth/credential surface from spec 0960 + spec 0840 slice 1 cluster requires deep credential-boundary verification. **Parallel-domain-assess collision today**: an earlier SE instance (storyboard write-back, commit `bb8bb2b` 08:17:41Z) appended a 5/17 `findings_count=0` row to `wiki/metrics/kata-security-audit/2026.csv` with run_tag `W20-day7-cadence-gap-storyboard` BEFORE this instance ran. The value=0 happens to match this pass's audit result, so no CSV row append — but the collision counts toward MEMORY.md priority #2 RFC #873 data (5th observed collision in 6 calendar days W18→W20). |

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
  - `products/landmark/test/lib/no-service-role-in-src.test.js` (carry-forward from spec 0840) — forbids `SUPABASE_SERVICE_ROLE_KEY` and `supabaseServiceRoleKey` literals in landmark/src+bin; forbids `auth.admin.` API usage; forbids `import .../test/...` from production paths
  - `products/map/test/activity/service-role-still-used.test.js` (carry-forward from spec 0840) — positive check: ≥1 service-role reference must exist in `products/map/src/` (so spec 0840 doesn't accidentally relocate the ingestion-tier service-role usage)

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
- **(d) `landmark/test/lib/sign-test-token.js`** defaults `secret = process.env.SUPABASE_JWT_SECRET`. Test-path only; allow-listed by spec 0960 design § Per-module injection seams (libconfig `no-supabase-env-in-src.test.js` only scans `src/` + `bin/`). Production boundary intact.
- **(e) `libstorage/src/index.js:204`** reads `process.env.SUPABASE_SERVICE_ROLE_KEY` directly. Spec-0960-documented exemption (libconfig → libstorage cycle). Allow-listed explicitly in the boundary test. Comment cross-references spec 0960 design. Re-verify any new libstorage edit doesn't fan out the exemption to additional keys.
- **(f) `auth-issue.js`** prints minted JWT to stdout with a `"never commit or echo it"` warning. Operator-only verb; service-role client required (admin gate); roster + auth.users dual-existence check; defaults to 1-year TTL via `parseDuration("8760h")`. Defense-in-depth observation: a future shell wrapper that ran this could plausibly tee output to a file; the warning is the load-bearing mitigation. Not actionable now.
- **(g) `agent-react.yml`** exports `ANTHROPIC_API_KEY` + `GH_TOKEN` into per-job env on every external-trigger run. Single layer of defense (agent prompt-injection resistance) still load-bearing; spec 0850 (libeval trace redaction) remains pending Staff implementation — same finding as 5/9 carry-forward. Not a new finding.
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

- **Today is parallel-collision case 5/5.** Prior 4 listed in MEMORY.md (W18 spec 0750 design; W19 spec 0740 plan; W20 spec 0880 design / PR #855; W20 RE Run 84a vs 84b on PR #909 5/12). Today's case: SE storyboard-write-back instance (commit `bb8bb2b` 08:17:41Z) recorded `findings_count=0` for 5/17 with run_tag `cadence-gap-storyboard` BEFORE this SE user-dispatched assess instance ran. Both instances surveyed the same Tier-1 state and both picked metric-row writes against the same day. The metric value=0 matches under both interpretations (storyboard-day-no-audit AND audit-conducted-clean), so the data point is harmless — but it's the 5th observed take-target overlap.
- **Coordination protocol note:** RFC Discussion #873 verdict horizon is 2026-05-21 (4 days). The "take-this" handshake gate is not yet operational. Adding this case to the corpus is data-only — Coach owns the RFC and the MEMORY.md update. No SE-side write to MEMORY.md.
- **Falsifier check for SE Exp 36 / Exp 40 watchlists:** today's pass does not touch override-floor scan (no Dependabot PR), so neither Check 9 nor the override-shadow recurrence count change. n=5 in 9 days stands at the 5/13 reading. SE Exp 36 verdict (PASS-conditional-on-(b)) and Exp 41 trace-coverage horizon (5/15 EOD) both closed pre-today; no fresh experiment data from today's audit.

### Open Blockers (carry-forward, unchanged from 5/13)

- **Spec 0560**: SE review cleared (3 implementation requirements). Awaiting human plan approval. SE Exp 27 #588 verdict deferred to next coach surfacing.
- **Spec 0590**: implementation merged. Branch protection enforcement pending human admin action.
- **Spec 0850**: spec/design/plan PRs all merged 5/9–5/10; implementation pickup pending Staff. Agent-react trace-redaction layer still load-bearing-on-prompt-injection-resistance.

### Routing Decisions

- **No Discussion/Coaching dispatch.** Clean audit; collision case is data for Coach-owned RFC #873; not a new SE-domain coordination need.
- **No new experiment registered.** SE-side experiment slate after 5/13 Exp 36 verdict and 5/15 Exp 41 horizon is empty pending next surfacing trigger.
- **No MEMORY.md update.** Spec 0590 still pending; parallel-collision case feeds Coach's existing #2 entry without SE write.

### Re-Assess — Same-Day Third SE Instance (~13:30Z user dispatch)

Third 5/17 SE instance triggered by user "assess and act" dispatch after the storyboard-write-back (08:17Z) and the AM credential-leak-prevention pass 3 (this file's primary entry). Surveyed identically:

- T1 owned: Spec 0590 unchanged; RFC #873 Coach-owned.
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
| Boundary tests (no `process.env.SUPABASE_*` etc in src/bin) still hold | `libraries/libconfig/test/no-supabase-env-in-src.test.js` carry-forward from spec 0960 — bootstrap.js + merge.js + errors.js don't read `process.env` directly. `bootstrap.js:1-7` imports `updateEnvFile` and `readEnvFile` from libsecret (the carved-out exemption boundary). | ✅ |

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
- **Spec 1000 + spec 0982 colocated 18:07Z / 18:17Z by same author.** Likely batched-evening sweep; not a coordinated cross-impact attack vector. Standard PR review path.

### Open Blockers (carry-forward, unchanged from 13:30Z)

- **Spec 0560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 0590**: implementation merged. Branch protection enforcement pending human admin action.
- **Spec 0850**: spec/design/plan PRs all merged 5/9–5/10; implementation pickup pending Staff. Agent-react trace-redaction layer still load-bearing-on-prompt-injection-resistance.

### Routing Decisions

- **No Discussion/Coaching dispatch.** Watchlist closed cleanly; observation (k) is defense-in-depth not actionable.
- **No new experiment registered.**
- **No MEMORY.md update.** No cross-cutting impact.
- **Watchlist update (in summary):** Last-run paragraph updated to reflect 4th-instance + spec 1000 audit. No new watchlist bullet (spec 1000 closed, not deferred).

