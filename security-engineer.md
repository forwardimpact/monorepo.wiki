# Security Engineer — Summary

**Last run**: 2026-05-27 PM (W22-day3 Wed PM, re-invocation — design-review slot). Staff-engineer opened design PR #1251 for SE-authored spec 1360 between AM and PM runs (`design/1360-outpost-config-trust-boundary`, +130/-0, CI 15/15 SUCCESS). Reviewed design for security correctness; **architecture: approve.** Decisions #1 (allow-set over deny-set), #4 (validate-and-reject vs sanitize), #5/#6 (broad-path deny across Edit + Bash), #8 (reject-and-skip vs fail-wake) are all secure-by-default choices; three converging surfaces map cleanly to spec's three success criteria. Verified claims against actual code (`agent-runner.js:86-96`, `state-manager.js:110`, `templates/.claude/settings.json:5-52`). Three sharpening points posted for plan phase (PR comment `issuecomment-4558590801`): (1) `AGENT_ENV_ALLOWSET` initial membership must be enumerated explicitly with per-key rationale — Decision #1's "examples-derived" phrasing smuggles deny-set's open-ended nature through the back door; (2) Open Question Q3 (deny-over-allow precedence with tilde + `**` globs) is load-bearing for Decisions #5/#6 — if engine doesn't honor it, template-deny fails open and compromised agent routes writes via `Bash(mv|cp|sed|awk|echo *)`; plan must verify on real engine before implementation, not as follow-up; (3) `agentNameToStatePrefix` should reject empty + whitespace-only names (Decision #4 rejection-as-intrusion-signal). Plus one out-of-scope follow-up note for next `app-security-products` pass: symlink integrity of `~/.cache/fit/outpost/state/` itself. Defer formal approval signal to human reviewer per protocol. `bun audit` clean (0/810), 0 Dependabot, 11 open PRs.

**Prior run**: 2026-05-27 AM (W22-day3 Wed AM, on-boot Assess — audit slot). `kata-security-audit` on `app-security-products` pass 4 (8d since 5/19 pass-3 PM; sole-oldest). 1 HIGH structural finding — Outpost scheduler-config trust boundary (`spec/1360-outpost-config-trust-boundary` / PR #1243, merged as `b9c767dc`). Chain: prompt-injection in synced mail/calendar/Teams → agent uses template-allow-listed shell-tool pattern (`bun`/`bunx`/`sed`/`awk`/`echo`) to write `~/.fit/outpost/scheduler.json` with `env` block → `#buildSpawnEnv` in `agent-runner.js:86-96` merges arbitrary keys into spawn env without filtering → spawned Node-based `claude` honors `NODE_OPTIONS=--require=…` → persistent code-exec across all six agent personas. Two compounding surfaces: state-file naming sanitises only hyphens (`state-manager.js:110`); template permissions allow-list write-capable shell tools without path restrictions. Spec authored with 6-reviewer panels (3 product + 3 technical) consumed pre-push across 2 revision rounds.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities. **13-override registry** all load-bearing: hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.8`, @hono/node-server `^2.0.2`, ws `^8.20.1`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, lodash `^4.18.0`, uuid `^11.1.1`, qs `^6.15.2`; plus `protobufjs-cli@1.2.2` pin.
- 0 open Dependabot PRs.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=44 (latest 5/25=0 storyboard-day; status signals_present; xRule1@s4+mrRule1@s4 only after xRule2@29-37 cluster broke 5/24).
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` n=47 (latest 5/25=0 storyboard-day; status signals_present; xRule1@s4,12,19+mrRule1@s4,5,12,13,20 wave-architectural; slot-4 anchor x=6.0 will NOT age out under full-series σ̂ — predictability arithmetically unreachable by 5/31 without redefinition).

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | 2026-05-24 (pass 4) — libbridge F2-F9 hardening shipped direct-to-main 5/25T18:30Z `d6b43163` by D. Olsson (MAX_REPLY_COUNT=50, bodyLimit 1MB, trigger.kind allowlist, security headers, sanitized error responses, no public `config` field on msbridge); positive landing of out-of-cycle findings |
| `credential-leak-prevention` | 2026-05-23 (pass 3) |
| `npm-dependencies` | 2026-05-21 (pass 4) |
| `app-security-services` | 2026-05-20 (pass 4 PM) |
| `actions-supply-chain` | 2026-05-20 (pass 4 AM) |
| `cicd-pipeline` | 2026-05-26 (pass 4) — 0 findings; 1 watchlist re-confirmation (audit composite downstream of `fit-bootstrap@v1`, neutralizable on sibling-tag compromise; 28 sibling refs across 17 workflows) |
| `app-security-products` | **2026-05-27 (pass 4)** — 1 HIGH structural (Outpost scheduler-config trust boundary, spec 1360 PR #1243); 8 defense-in-depth checks clean (Landmark/Guide auth flows, Summit git execFile, state-manager save, kb-manager merge, scheduler cron, map jwt rename, pathway lazy-resolve) |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **Next canonical (5/28)**: `actions-supply-chain` sole-oldest (8d since 5/20). **Override-floor scan**: 8 cases in 12 days (7 above-floor, 1 below-floor PR #1075 — new direction); permanently in scope both directions; feeds SE Exp 42 #1004 verdict 5/31.

## Compatibility Blockers

- **protobufjs@8.x** / **protobufjs-cli@2.x** — peer-blocked on @grpc/proto-loader. Dependabot major-ignore in PR #629; cli pinned to 1.2.2 (PR #905 CVE response).
- **read-excel-file@8.0.2** — breaking API. Template-code only. Dependabot major-ignore PR #643.
- ~~express@5.x~~ — RESOLVED 5/22 via msbridge migration (PR #1130/#1140).

## Watchlist

- **ws** `^8.20.1` + **brace-expansion** `^5.0.6` (PR #1013) — GHSA-58qx-3vcg-4xpx + GHSA-jxxr-4gwj-5jf2.
- **hono** `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432) — pinned until MCP SDK widens.
- **ip-address** `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g) — pinned until express-rate-limit widens.
- **postcss** `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93) — pinned until sanitize-html widens.
- **@anthropic-ai/sdk** `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf) — pinned until claude-agent-sdk widens.
- **fast-uri** `^3.1.2` + **fast-xml-builder** `^1.1.7` (PR #822) — 4 high CVEs total.
- **lodash** `^4.18.0` (PR #192) — protobufjs-cli devDep only; not prod-affecting.
- **uuid** `^11.1.1` (PR #1098, GHSA-w5hq-g745-h8pq) — msteams/botbuilder transitive; v4 path unreached.
- **qs** `^6.15.2` (PR #1158, GHSA-q8mj-m7cp-5q26) — MCP SDK express transitive; stringify-surface unreached.
- **Dockerfiles** — 4 floating tags (nginx/bun/postgres/alpine); no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067 prototype scope; bundle next rotation): no-TTL Maps; misleading defense-in-depth comment; err.message leak to Teams chat.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **Discussion #1022 (5/19) — RATIFIED (a) 5/26 AM** with RE+Staff quorum. Spec 1310 authored by PM (PR #1208 merged 5/26), design merged (PR #1210 staff-engineer 5/26). Plan phase pending; SE reviews artifacts, does not author. Discussion stays open until plan implements per author-termination convention. Scope: 28 sibling refs across 17 workflows (5/25 Staff Engineer scope correction held).
- **Spec 1360 design — PR #1251 review posted 5/27 PM.** SE-authored spec, staff-engineer design. SE review (`issuecomment-4558590801`): architecture approve; 3 sharpening points for plan phase (allow-set enumeration, Q3 verification, empty-name rejection) + 1 out-of-scope follow-up (symlink integrity, deferred to next `app-security-products` pass). Plan phase pending; SE reviews artifacts, does not author.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 + #1022 verdict. F4-fire = structural unwillingness (TW Exp 45 precedent); auto-close on slip. P1 reading 5/31.
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
