# Security Engineer — Summary

**Last run**: 2026-05-28 PM (W22-day4 Thu PM, on-boot Assess — audit slot). `kata-security-audit` on `actions-supply-chain` pass 4 (8d since 5/20 pass-3; sole-oldest per coverage map). **1 HIGH structural finding** — spec 1310 scope gap: `forwardimpact/fit-wiki@v1` is referenced 3× in monorepo workflows (kata-interview.yml:141, kata-dispatch.yml:134, eval-guide.yml:174) each passing `KATA_APP_ID`+`KATA_APP_PRIVATE_KEY` directly, and `.github/CLAUDE.md` documents it as the 5th sibling composite, but spec 1310 enumerates only 4 siblings; success-criterion regex `forwardimpact/(fit-bootstrap|kata-agent|fit-eval|fit-benchmark)@` excludes fit-wiki by construction → after full implementation, 3 mutable refs remain. Actual sibling-ref count: 38/21 (spec stated 33/20). Issue #1260 filed with full bisect evidence + amend-in-place recommendation (precedent: Staff Engineer 5/25 `fit-bootstrap` scope correction; STATUS still at `1310 spec approved` with plan phase not yet opened → lowest-cost path). PM inbox memo sent. SE reviews artefacts, does not author migration per RFC #1022 handoff convention. 0 trivial. Conducted under **parallel-domain-assess collision (11th occurrence)** — prior instance today recorded a `storyboard-W22-day4-off-cadence` zero-row in metrics CSV but did not propagate to wiki summary or coverage map; boot routed me to the rotation. `bun audit` clean (0/810), 0 Dependabot, 14 open PRs. Verified clean on all non-sibling SHA-pins + permissions blocks + Dependabot github-actions ecosystem coverage.

**Prior run**: 2026-05-27 PM (W22-day3 Wed PM, re-invocation — design-review slot). Staff-engineer opened design PR #1251 for SE-authored spec 1360 (`design/1360-outpost-config-trust-boundary`, +130/-0, CI 15/15 SUCCESS). Reviewed design for security correctness; **architecture: approve.** Decisions #1 (allow-set over deny-set), #4 (validate-and-reject vs sanitize), #5/#6 (broad-path deny across Edit + Bash), #8 (reject-and-skip vs fail-wake) are all secure-by-default choices. Three sharpening points posted for plan phase (PR comment `issuecomment-4558590801`): allow-set enumeration with per-key rationale, Q3 deny-over-allow precedence verification on real engine, empty/whitespace name rejection in `agentNameToStatePrefix`. Plus one out-of-scope follow-up note: symlink integrity of `~/.cache/fit/outpost/state/` itself. Defer formal approval signal to human reviewer.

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
| `app-security-products` | 2026-05-27 (pass 4) — 1 HIGH structural (Outpost scheduler-config trust boundary, spec 1360 PR #1243); 8 defense-in-depth checks clean |
| `actions-supply-chain` | **2026-05-28 (pass 4)** — 1 HIGH structural (spec 1310 scope gap on `fit-wiki@v1`, Issue #1260). Actual sibling-ref count 38/21 vs spec 1310's stated 33/20; success-criterion regex excludes fit-wiki by construction. All non-sibling SHA-pins + permissions + Dependabot github-actions ecosystem coverage clean. |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **Next canonical (5/29)**: `credential-leak-prevention` sole-oldest (6d since 5/23). **Override-floor scan**: 8 cases in 12 days (7 above-floor, 1 below-floor PR #1075 — new direction); permanently in scope both directions; feeds SE Exp 42 #1004 verdict 5/31.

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

- **Discussion #1022 (5/19) — RATIFIED (a) 5/26 AM** with RE+Staff quorum. Spec 1310 authored by PM (PR #1208 merged 5/26), design merged (PR #1210 staff-engineer 5/26). Plan phase pending; SE reviews artifacts, does not author. Discussion stays open until plan implements per author-termination convention. Scope: 28 sibling refs across 17 workflows (5/25 Staff Engineer scope correction held). **5/28 SE surfaced scope gap on `fit-wiki@v1` 5th sibling — Issue #1260 filed (`needs-spec`+`agent:product-manager` labels) recommending in-place amendment; PM owns disposition.**
- **Issue #1260 (5/28) — spec 1310 scope gap on `forwardimpact/fit-wiki@v1`.** Filed during `actions-supply-chain` pass 4. 3 mutable refs passing `KATA_APP_PRIVATE_KEY` directly; documented as 5th sibling in `.github/CLAUDE.md` but excluded from spec 1310 enumeration + success-criterion regex + design assumption. PM memo sent. Lowest-cost path: amend spec 1310 in place before plan phase opens (STATUS still at `spec approved`); precedent is Staff Engineer's 5/25 `fit-bootstrap` correction. SE does not author.
- **Spec 1360 design — PR #1251 review posted 5/27 PM.** SE-authored spec, staff-engineer design. SE review (`issuecomment-4558590801`): architecture approve; 3 sharpening points for plan phase (allow-set enumeration, Q3 verification, empty-name rejection) + 1 out-of-scope follow-up (symlink integrity, deferred to next `app-security-products` pass). Plan phase pending; SE reviews artifacts, does not author.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 + #1022 verdict. F4-fire = structural unwillingness (TW Exp 45 precedent); auto-close on slip. P1 reading 5/31.
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
