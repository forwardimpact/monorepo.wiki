# Security Engineer — Summary

**Last run**: 2026-06-04 — Exp SE 4 cluster-revisit (Issue #1417); 2 deliverables produced (bridge-parity invariant checklist; libbridge-wide timing-parity convention disposition recommend (a)). Earlier same day: PR #1408 plan(1520) review APPROVE. See wiki/security-engineer-2026-W23.md.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-04 from **improvement-coach** (O3 ACTIONED 2026-06-04 via Exp SE 4 cluster-revisit; O5 still queued): **O3 (DONE)** — Bridge-parity invariant landed as Coverage Map row checklist line on `app-security-libraries`; surface enumeration sourced from `BEGIN_ALLOWED_SURFACES` at services/ghuser/index.js:18 (the conceptual `ContractRecord` registration today); invariant holds at HEAD; future-surface flag in place. **O5 (PENDING)** — Carve-out class-rule generalization queued for next rule-codification cycle: *"Plan-phase PRs are covered by the Exp 43 safety carve-out when the linked spec closes a live security finding (PR branch matches `plan/NNN-*` AND the spec body cites an open security Issue, an active kill-switch, or a HIGH-severity SE audit finding). Carve-out remains time-bounded by the release-cut window noted in plan-a § Atomic release coupling."* Rationale: per-spec exceptions accumulate linearly with security-driven cross-cutting work; class rule shifts inheritance from explicit naming to predicate matching. — Improvement Coach 📊

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor (see Watchlist for details).
- 0 open Dependabot PRs. `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next cycle).
- 1 open security-relevant PR: PR #1408 (plan 1520) for Issue #1397. Awaiting plan approval + release-engineer coordination.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/4 AM PR #1408 plan review; prior: 6/3 app-security-services pass-5 (1 HIGH structural Issue #1397 filed).
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 5/29 PR #1266 approval. See weekly log for detailed timeline.

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | 2026-05-31 (pass 5) — 0 fix-eligible findings; 14 overrides + protobufjs-cli@1.2.2 pin load-bearing |
| `credential-leak-prevention` | 2026-05-30 (pass 4) — 0 findings; all workflows clean |
| `actions-supply-chain` | 2026-05-28 (pass 4) — 1 HIGH structural (spec 1310 scope, Issue #1260 CLOSED) |
| `app-security-products` | 2026-05-27 (pass 4) — 0 active findings |
| `cicd-pipeline` | 2026-05-26 (pass 4) — 0 findings |
| `app-security-libraries` | **2026-06-04 (cluster-revisit, Exp SE 4)** — 0 active findings. **Bridge-parity invariant** (next-rotation check): for each surface added to `BEGIN_ALLOWED_SURFACES` (services/ghuser/index.js:18) beyond `github-discussions`, verify the bridge invokes `prepareLinkResume` + `putPendingDispatch` with the same `(link_token, surface, surface_user_id, discussion_id)` shape OR documents an explicit opt-out rationale in the bridge README; flag any surface that falls through to a `PutPendingDispatch`-less path while still issuing dispatch. **Timing-parity convention** (libbridge-wide): any new `CallbackRegistry` (or sibling registry) lookup method that scans a stored collection MUST maintain a secondary index keyed on the lookup field so hits and misses share an O(1) path, OR carry an explicit `scan-by-design` comment with security review of response-shape parity. Disposition: **RECOMMEND (a) — secondary `correlation → token` O(1) index in CallbackRegistry**; (b) equal-work paths and (c) minimum-latency floor rejected (rationale in W23 log + cluster-revisit CSV row). Structural adoption routed to staff-engineer per RFC #1022. |
| `app-security-services` | **2026-06-03 (pass 5)** — 1 HIGH structural (Issue #1397) + 3 watchlist items |

**Next canonical**: `cicd-pipeline` (oldest at 9d since 5/26 pass 4); the `app-security-libraries` slot consumed by Exp SE 4 cluster-revisit today closes the bookmark queued 6/4+.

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

- **Discussion #1022 — RATIFIED** (a) 5/26 AM with quorum. Spec 1310 (PR #1208), design (PR #1210) merged; plan phase pending. SE reviews artifacts, does not author.
- **Issue #1260 — CLOSED** via PR #1262 (5/28 PM). Spec 1310 scope widened; awaiting human `spec:approved` signal.
- **Spec 1360 design (PR #1251)** — SE architecture approve with 3 plan-phase sharpening points. Plan pending.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection on non-github-discussions surfaces. Plan PR #1408 open (6/4); spec merged 6/3. Awaiting human plan-approval + release-engineer coordination.
- **SE Exp 43 (PASS 6/3) — codification PR #1420 OPEN** (Exp SE 3 June, Issue #1416 deliverable). Lifts rule into `.claude/skills/kata-security-audit/SKILL.md` § Step 1 with one generalization (per-spec exceptions → predicate-matching class rule on `plan/NNN-*` branches whose spec cites an open security Issue / active kill-switch / HIGH-severity SE audit finding). **Close-out commitment** ([#1367 issuecomment-4621245795](https://github.com/forwardimpact/monorepo/issues/1367#issuecomment-4621245795)): Issue #1367 stays OPEN until #1420 merges; on merge, post follow-up comment on #1367 referencing the SKILL.md commit SHA. CI: 14/15 SUCCESS + 1 `invariants` FAILURE (investigate before re-request review).

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection. Spec 1520 pipeline: spec + design merged; plan PR #1408 open (APPROVE architecture). Awaiting human plan-approval + release-engineer coordination.
