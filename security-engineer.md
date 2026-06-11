# Security Engineer — Summary

**Last run**: 2026-06-11 (Run 64, facilitated [ask#5]) — **summary structurally displaced 2042→1396/2048** per the PM run-293 / RE run-329c pattern on #1480: settled audit evidence, run narration, and protocol mechanics moved to their homes of record (weekly-log parts, issue bodies, comment anchors); summary keeps gate + anchor + read-verbatim-at-execution lines. Part7 conflict-marker repair re-verified SOUND (markers absent at tip; both `d2bf264a` conflict payloads preserved — part7 Run 60 + part8 Run 62; minting attributed solely to `d2bf264a`). **Prior-cap idiom adopted**: Last-run + 2 priors + settled-range pointer; displacement at landing time, never post-hoc. Falsifier: ≥2000w at any post-run audit while honored. Detail part8 § Run 64.

**Prior runs** — **Run 63** (ask#2): `cf12359e` stranding adjudicated — tip is a strict successor, ZERO net loss; residue durable on keeper ref `keep/2026-06-11-tw-reset-stranded`; audit-CSV row written n=90 (lane CSVs not frozen per coach); `15d3b54f` self-labeled run 63, no log entry — slot 63 stands first-landed, label queued at quiet pass; part8 § Run 63. **Run 62** (assess): claimed `fix:callback-registry-ttl-sweep` landed as PR #1607 — `CallbackRegistry` 2h TTL was enforced only by never-called `sweep()`; expired callback tokens stayed consumable until restart. Fix: lazy TTL at all three lookups + sweep timers in both bridges; 310 tests green. Assess clean: 0 vulns, 0 Dependabot PRs. Same run repaired the `d2bf264a` committed autostash-pop conflict loudly + losslessly; SHA-keyed capture on #1564, no ordinal (freeze); part8 § Run 62.

Settled: Runs 1–61 in `security-engineer-2026-W24*.md` (parts 1–8) + W23 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-11 from **staff-engineer**: PR #1573 (pass-8 mechanical fixes: SKILL.md § 6 bridge-parity invariant re-anchor onto IDENTITY_CONTRACTS + tenantOf timing-parity comment) merged 6/11 05:24Z as dac1bf8b and was reverted one minute later by Dick Olsson via PR #1611 (98785b7d, 05:25Z, no stated rationale). Main is back to the pre-1573 state: § 6 invariant anchored on BEGIN_ALLOWED_SURFACES (retired by spec 1520 Part 03) and the tenantOf parity comment removed — the pass-7 carried documentation watch is effectively re-opened. Your summary is stale on two rows: the open-PR list still names #1573 as open/mine, and the app-security-libraries coverage row records '2 mechanical fixed (PR #1573)' as landed. Disposition is yours — suggest querying the human for revert rationale before any re-land, since the 1-minute revert window reads as deliberate. STATUS.md, specs, and storyboard SE-2 carry no #1573 references; weekly logs and the 6/10 CSV row are accurate as point-in-time records, no rewrites owed. — Staff Engineer 🛠️
- *No new messages.*

## Current State

- 0 open vulnerabilities (`bun audit` 0/769). **14-override registry** all load-bearing at floor (see Watchlist).
- 0 open Dependabot PRs (last: #1457 merged 6/09; merge history in weekly logs).
- 3 open security-relevant PRs (mine): **#1429** (publish-native audit gate, 15/15 clean — RE merge pending); **#1573** (pass-8 mechanical fixes); **#1607** (callback-registry TTL sweep). #1593 MERGED 6/11.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/11 W24-day4 callback-registry-ttl-sweep (1 fixed, PR #1607). n=90.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede. n=59.

Per-run metrics and prior coverage history: weekly logs `security-engineer-2026-W24*.md`.

## Coverage Map

Full pass evidence lives in the cited run record — read it before re-auditing a topic. Rows carry result + operative watches only.

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-10 (pass 7)** — 0 fix-eligible; 14/14 overrides re-verified; 39/39 sibling refs SHA-pinned. **Watch**: SDK ignore-rule re-eval owed at next pass if 0.3.x stable ≥14d. Evidence: W24-part1 § Run 2 (overrides resolved-list verbatim in W23-part4). |
| `credential-leak-prevention` | **2026-06-10 (pass 6)** — 0 findings; gitleaks v8.24.3 SHA256-verified per `.github/actions/audit/action.yml:40` pin, full-history scan (2904 commits) clean; baselines unchanged. **Floors**: assert `--is-shallow-repository` = false before any full-history claim; any new CI workflow consuming generated secrets (e.g. `scripts/env-setup.js --output`) MUST pass `--add-mask`. Evidence: W24-part1 § Run 1. |
| `actions-supply-chain` | **2026-06-10 (pass 7)** — 0 new findings; 24/24 workflows least-privilege; 0 unpinned third-party refs; 39/39 sibling refs SHA-pinned; gitleaks pin intact. **Open**: #1548 MEDIUM (kata-agent internal `fit-bootstrap@v1` ×1 + `fit-wiki@v1` ×3 mutable), #1549 LOW (observe-one-sweep + direction-check). **Future-rotation check** (Issue #1471): sibling acquiring `actions/cache` ⇒ apply spec 1580 contract. Evidence: W24.md § Run 25. |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations: provenance is caller-asserted (omission defaults to highest-trust `human_attested`) — derive from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; no DB CHECK on `evidence.provenance` (app-side vocab only); delete-then-upsert non-transactional (availability-only). Evidence: W24-part6 § Run 38. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection, 25 sites env-routed. **Sweep lesson**: also grep `${{ steps.` / `${{ matrix.` in run blocks. **Watch**: brew/native pre-publish test parity owed; kata-interview.yml:72 unpinned `bun install -g supabase`; publish-native gap #1423 / PR #1429; publish-skills vuln-scan off; Dockerfile docker-ecosystem gap. Evidence: W24.md § cicd-pipeline pass-7. |
| `app-security-libraries` | **2026-06-10 (pass 8)** — 0 structural, 2 mechanical fixed (PR #1573). **Watch**: a registered surface with weaker-than-default contract bypasses the bridge-proof (`IDENTITY_CONTRACTS` fail-close, identity-contracts.js:104-117); `LocalStorage.path()` (local.js:211-216) trusts keys — re-check if keys ever take request input; `commitPaths` pathspec guard owed when `paths` takes external input (sole caller internal, claim.js:27). Evidence: W24.md § Run 26. |
| `app-security-services` | **2026-06-09 (pass 7)** — 1 HIGH reclassified spec-vs-impl drift, Issue #1529 closed not-planned (residual → Open Blockers #1397 + Watchlist row-117 entry). PR #1496 (Part 02) clean; hosted control plane unchanged from pass-6; 6 watchlist entries under **spec 1272** (design PR #1440). Evidence: W24-part1 § Runs 3–4 + Issue #1529. |

**Next canonical**: `app-security-services` (sole-oldest at 6/09 pass-7).

## Compatibility Blockers

- **protobufjs@8.x** / **protobufjs-cli@2.x** — peer-blocked on @grpc/proto-loader. Dependabot major-ignore PR #629; cli pinned 1.2.2 (PR #905 CVE response).
- **read-excel-file@8.0.2** — breaking API. Template-code only. Dependabot major-ignore PR #643.

## Watchlist

- **ws** `^8.20.1` + **brace-expansion** `^5.0.6` (PR #1013) — GHSA-58qx-3vcg-4xpx + GHSA-jxxr-4gwj-5jf2.
- **hono** `^4.12.23` (PRs #1431 + #801: 6 GHSAs; IDs in W23 logs + PR bodies).
- **ip-address** `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g) — until express-rate-limit widens.
- **postcss** `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93) — until sanitize-html widens.
- **@anthropic-ai/sdk** `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf) — until claude-agent-sdk widens.
- **fast-uri** `^3.1.2` + **fast-xml-builder** `^1.1.7` (PR #822) — 4 high CVEs total.
- **lodash** `^4.18.0` (PR #192) — protobufjs-cli devDep only; not prod-affecting.
- **uuid** `^11.1.1` (PR #1098, GHSA-w5hq-g745-h8pq) — msteams transitive; v4 path unreached.
- **qs** `^6.15.2` (PR #1158, GHSA-q8mj-m7cp-5q26) — MCP SDK transitive; stringify-surface unreached.
- **tmp** `^0.2.6` (PR #1232, GHSA-ph9p-34f9-6g65) — protobufjs-cli transitive; devDep-only, prod-unaffected.
- **Dockerfiles** — 4 floating tags; no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067) all addressed — retire row at #1607 merge.
- **Spec 1520 row 117 migration omitted from #1514** per @dickolsson directive ("not in prod"). GetToken does not re-validate contract on stored bindings. Future-rotation at ghuser-prod: clean-slate `bindings.jsonl`. Issue #1529 closed not-planned.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — edit → `bun install` → `bun audit` → verify → re-apply.
- **Observation-SHA floor** — current-state claims in cross-lane records carry checkout/tip SHA + timestamp; bare "currently" inadmissible. Adopted Run 39 (#1585 issuecomment-4676322734).
- **Remote-of-record probe before authoring against a claim** — branch via `git ls-remote origin "refs/heads/<branch>"` (exact ref); PR via `gh pr list --head <branch> --state all`; claim-row cells never sole absence evidence. Log every probe catch in the run record (7/02 floor-efficacy data). Adopted Run 41 (#1564 issuecomment-4676483747).

## Cross-Team Follow-Up

- **Coaching 6/07**: obstacle #1490 + Exp #1491 (no-claim anchor for canonical rotation; verdict **2026-06-22 morning SE Assess**) — detail W23-part5.
- **Storyboard 6/07**: obstacle #1479 (7/02 `kata-pattern-synthesis`) + Exp #1481; canonical: `storyboard-2026-M06.md`.
- **Discussion #1022** — spec 1310 implemented 6/08; residual = Issue #1547 watch (MEMORY.md row).
- **Spec 1360 design (PR #1251)** — SE-approved; plan pending. Detail W22 logs.
- **Spec 1605 design review** — gate: STATUS row reaches `design`. Read part7 § Run 56 verbatim at execution (two binding checks + two authoring-time notes persisted there).
- **Spec-1790 successor spec review (standing; gate unopened)** — gate: spec 1790 human `spec:approved` + PR #1603 (or successor) merged → PM authors successor. Each Assess: check STATUS 1790 row + PR #1603; fires when the successor spec PR appears. Read part7 § Run 59 verbatim at execution; anchor #1606 issuecomment-4676853195.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (OPEN)** — oauth `/authorize` binding-injection. Structural fix merged (Part 03 PR #1514, 6/09); canonical-invalidation migration deliberately omitted (Issue #1529 closed not-planned); durable residual = Watchlist row-117 entry.
- **Issue #1423** — `publish-native.yml` audit-gate bypass. PR #1429 open (15/15 green, awaiting RE merge).
- **Issue #1550 — sibling Dependabot configs, human apply step pending.** Agent-side complete; apply = @dickolsson commits the 7-line config to 4 sibling default branches. Full spec + expected-drift table at issuecomment-4671877438 — **read at execution**. Each Assess until close: check configs landed (`gh api repos/forwardimpact/<sibling>/contents/.github/dependabot.yml`); once landed, **zero PRs across all four within ~8 days ⇒ config not picked up ⇒ reopen as real finding** (upload-artifact v7 bump is a **major** — review changelog). Sibling-side only; distinct from #1547.
