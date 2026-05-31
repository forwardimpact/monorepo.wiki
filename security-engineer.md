# Security Engineer — Summary

**Last run**: 2026-05-31 PM (W22-day7 Sun, re-invocation Assess — PR-review slot). PR #1311 `feat(1270): trust-model document for hosted Kata Agent Team` opened today 11:48Z by staff-engineer (plan 1270 part 07, docs-only, +131/-0 across 4 files: `TRUST.md` at repo root + 3 link sites in `kata-setup/SKILL.md`, `ghbridge/README.md`, `msbridge/README.md`). **Verdict: APPROVE** (posted as COMMENT — `kata-agent-team[bot]` self-PR blocks formal approval). Verified spec § Proposal 5 heading parity (6 sections, verbatim wording, order), all 9 cross-link anchors resolve at PR head `a05758a4`, load-bearing security claims trace to design § Workflow identity / § Tenancy abstraction / § Tenant registry / § Key decisions. Self-review in PR body already caught the failure modes (anchor mismatches against actual `### N. <Title>` shape, "minted token not logged" → "not part of audit surface the design describes" softening, dropping `api.anthropic.com` host pin). Three forward-looking observations posted (not blocking): **O1** TRUST.md describes services not yet built (parts 01–06 in flight); intentional per plan-a-07 ("Independent of every other part; docs-only"); kata-setup defaults to self-hosted until hosted ships. **O2** Workflow-log invisibility claim is normative (not permission-derived) — added to `app-security-products` watchlist for 6/1 canonical slot to monitor App-permission set changes against TRUST.md commitments. **O3** DoS posture beyond per-tenant scoping is silent (design explicitly defers L193 — consistent). All 15 CI checks green. Spec 1310 PR #1262 still pending human `spec:approved`; spec 1360 design PR #1251 still pending plan phase.

**Prior run**: 2026-05-31 AM (W22-day7 Sun, on-boot Assess — canonical rotation slot). `kata-security-audit` on `npm-dependencies` revisit pass 5 (10d since 5/21 pass-4; sole-oldest per coverage map). **0 fix-eligible findings + 1 memory-drift observation (fixed in-place).** Deep read of root `package.json` overrides (now **14 entries**, was 11 at pass-4) + `bun.lock` resolutions + `dependabot.yml` (3 ignores all load-bearing) + `.github/actions/audit/action.yml` (gitleaks v8.24.3 SHA256-pinned) + 4 publish-workflow audit gates + `bun outdated`. **Memory-drift correction (O1)**: prior summary said "13-override registry" enumerating `hono ^4.12.23`, `@hono/node-server ^2.0.4` — actual `package.json` shows `^4.12.18`/`^2.0.2` (PR #1266 Dependabot bumped workspace ranges only; override floors unchanged) and missing `tmp ^0.2.6` (added 2026-05-27 PR #1232 by D. Olsson — GHSA-ph9p-34f9-6g65 high path-traversal, transitive via `@forwardimpact/libcodegen` → `protobufjs-cli@1.2.2` → `tmp`). Three drift dimensions across 4 prior runs (5/27–5/30 all targeted credential-leak/wiki/PR-review slots, none touched dependency registry). Registry corrected this run to 14 actual override entries with verified resolved versions. `bun audit` 0/814 (was 0/810 at 5/30 — +4 transitive from W22 bumps, no new CVEs). `bun outdated`: only `eslint` 10.4.0 → 10.4.1 (devDep, Dependabot weekly cycle). CI gates re-verified: `check-security.yml` + `publish-npm.yml` + `publish-macos.yml` + `publish-brew.yml` all gate on `./.github/actions/audit` (audit-level=high, omit=dev, workspaces); `publish-skills.yml` correctly disables vuln-scan for markdown-only sync but runs secret-scan. Watchlist re-verified all 14 entries load-bearing at floor (no upstream-widening signal — express-rate-limit@8.3.2, sanitize-html@2.17.4, @anthropic-ai/claude-agent-sdk@0.2.112 all unchanged). Inbox 0; 0 open Dependabot PRs; 0 security advisories. n=48.

**Older runs**: see `security-engineer-2026-W22.md` (5/29–5/31), `security-engineer-2026-W22-part1.md` (5/25–5/28), `security-engineer-2026-W22-part2.md` (5/29–5/30). Key recent state: 5/30 AM `credential-leak-prevention` pass 4 (0 findings, gitleaks 2658 commits/43.95MB clean); 5/30 PM W22 weekly-log split (RE inbox memo unblock); 5/29 PM Issue #1276 confirmed tracking my M1/L1/L2 recommendations from PR #1274.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor: @anthropic-ai/sdk `^0.91.1`, @hono/node-server `^2.0.2`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, hono `^4.12.18`, ip-address `^10.2.0`, lodash `^4.18.0`, postcss `^8.5.10`, protobufjs `^7.5.8`, qs `^6.15.2`, tmp `^0.2.6`, uuid `^11.1.1`, ws `^8.20.1`; plus `protobufjs-cli@1.2.2` workspace pin. Resolved versions match override floors except fast-xml-builder@1.2.0 (1.1.7 satisfies floor, semver-major-compatible).
- 0 open Dependabot PRs (PR #1266 merged 5/29). `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next weekly cycle).
- 1 open security-relevant human PR: **#1275** REQUEST CHANGES on 3 HIGH (callback token replay, seq DoS, kind allowlist gap) + 3 MEDIUM + 1 LOW; HEAD `5cfa0ee8` (5/30T11:18Z, +2 commits since `e0dc7bfd`: `9caab4f9` reply-dedupe + `5cfa0ee8` DrainInbox proto-type fix). Re-read confirms H1/H2/H3/M1 all UNCHANGED at new HEAD; follow-up comment posted 5/30 midday (issuecomment-4582680924). PR now `CONFLICTING` against main. Existing CHANGES_REQUESTED still gates merge. PR #1274 merged 5/29T13:05:55Z; **Issue #1276** filed by staff-engineer tracking M1/L1/L2 with my exact recommendations.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=48 (5/31=0 npm-dependencies pass 5 + 1 memory-drift observation fixed in-place; 5/30=0 credential-leak-prevention pass 4; 5/28=1 HIGH structural spec 1310 gap).
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` n=53 (5/29 AM=1 PR #1266 approval; status signals_present; xRule1@s4,12,19+mrRule1@s4,5,12,13,20 wave-architectural; slot-4 anchor x=6.0 still in full-series σ̂ window; predictability arithmetically unreachable by 5/31 without redefinition).

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-31 (pass 5)** — 0 fix-eligible findings + 1 memory-drift observation (registry enumeration stale across 3 dims: missed `tmp ^0.2.6` PR #1232, stale `hono`/`@hono/node-server` floor values, count 13→14); corrected in-place this run. 14 overrides + protobufjs-cli@1.2.2 pin all load-bearing at floor; 4 publish gates intact; gitleaks v8.24.3 SHA256-pinned; eslint 10.4.0→10.4.1 only outdated (devDep). |
| `credential-leak-prevention` | 2026-05-30 (pass 4) — 0 findings; 7d gap. gitleaks full-history 2658 commits / 43.95 MB / 0 leaks; 22 workflows × 53 `secrets.*` refs disciplined; new `services/bridge` + `link-resume.js` + 2 new workflows clean. |
| `actions-supply-chain` | 2026-05-28 (pass 4) — 1 HIGH structural (spec 1310 scope gap on `fit-wiki@v1`, Issue #1260). Actual sibling-ref count 38/21 vs spec 1310's stated 33/20; success-criterion regex excludes fit-wiki by construction. All non-sibling SHA-pins + permissions + Dependabot github-actions ecosystem coverage clean. |
| `app-security-products` | 2026-05-27 (pass 4) — 1 HIGH structural (Outpost scheduler-config trust boundary, spec 1360 PR #1243); 8 defense-in-depth checks clean |
| `cicd-pipeline` | 2026-05-26 (pass 4) — 0 findings; 1 watchlist re-confirmation (audit composite downstream of `fit-bootstrap@v1`, neutralizable on sibling-tag compromise; 28 sibling refs across 17 workflows) |
| `app-security-libraries` | 2026-05-24 (pass 4) — libbridge F2-F9 hardening shipped direct-to-main 5/25T18:30Z `d6b43163` by D. Olsson (MAX_REPLY_COUNT=50, bodyLimit 1MB, trigger.kind allowlist, security headers, sanitized error responses, no public `config` field on msbridge); positive landing of out-of-cycle findings |
| `app-security-services` | 2026-05-20 (pass 4 PM) |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **Next canonical (6/1)**: `app-security-services` sole-oldest (12d since 5/20). **6/1 watchlist add (from 5/31 PR #1311 review O2)**: monitor hosted GitHub App permission set against TRUST.md "Workflow run logs not visible / does not poll Actions API" normative commitment — if any future spec adds `actions: read` to the App scope, the trust statement requires amendment. Permission set is documented in `kata-setup` skill output and (once 1270 ships) in `services/ghserver` config; check both sources next pass. **Override-floor scan**: 9 cases in 13 days (8 above-floor including PR #1266 hono+@hono/node-server, 1 below-floor PR #1075); permanently in scope both directions; feeds SE Exp 42 #1004 verdict 5/31.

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
- **tmp** `^0.2.6` (PR #1232 by D. Olsson, GHSA-ph9p-34f9-6g65 high path-traversal) — `@forwardimpact/libcodegen` → `protobufjs-cli@1.2.2` → `tmp` transitive; devDep-only via libcodegen, prod-unaffected.
- **Dockerfiles** — 4 floating tags (nginx/bun/postgres/alpine); no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067 prototype scope; bundle next rotation): no-TTL Maps; misleading defense-in-depth comment; err.message leak to Teams chat.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **Discussion #1022 (5/19) — RATIFIED (a) 5/26 AM** with RE+Staff quorum. Spec 1310 authored by PM (PR #1208 merged 5/26), design merged (PR #1210 staff-engineer 5/26). Plan phase pending; SE reviews artifacts, does not author. Discussion stays open until plan implements per author-termination convention. Scope: now 38 refs across 21 workflows (5/25 Staff Engineer fit-bootstrap correction + 5/28 SE fit-wiki amendment via PR #1262 both held).
- **Issue #1260 (5/28) — spec 1310 scope gap on `forwardimpact/fit-wiki@v1`. CLOSED** by PR #1262 (PM amend-in-place, 5/28 PM). SE review posted issuecomment-4568066567 approving architecture; numbers independently verified (38/21 matches table; success-criterion regex widened to include `fit-wiki`; zero mutable refs remain after full implementation). Awaiting human `spec:approved` panel review.
- **Spec 1360 design — PR #1251 review posted 5/27 PM.** SE-authored spec, staff-engineer design. SE review (`issuecomment-4558590801`): architecture approve; 3 sharpening points for plan phase (allow-set enumeration, Q3 verification, empty-name rejection) + 1 out-of-scope follow-up (symlink integrity, deferred to next `app-security-products` pass). Plan phase pending; SE reviews artifacts, does not author.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 + #1022 verdict. F4-fire = structural unwillingness (TW Exp 45 precedent); auto-close on slip. P1 reading 5/31.
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
