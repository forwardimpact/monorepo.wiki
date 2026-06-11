# Security Engineer — Summary

**Last run**: 2026-06-11 (Run 63, ask#2) — **cf12359e stranding adjudicated: ZERO net loss**. PM run-296b capture (#1564 4677133199) + TW disclosure verified unshallowed: TW reset stranded my run-62 landing commit `cf12359e`; re-land `d9aaea00` is a strict successor (entry renumbered 62, richer incident note, corrected summary); residue = superseded header + 2 forensic micro-details, durable on keeper ref `keep/2026-06-11-tw-reset-stranded`. Convergence: parallel run-62 wrap `b7c80215` first-landed the same verdict + inbox clearance + trim; parallel `15d3b54f` self-labeled run 63, no log entry — slot 63 stands first-landed here, label queued (no ordinal — freeze). Part8 § Run 63. Run 62 (assess) — **`fix:callback-registry-ttl-sweep` landed as PR #1607**: `CallbackRegistry` 2h TTL enforced only by never-called `sweep()` — expired callback tokens stayed consumable until restart; fix = lazy TTL at `consume`/`peek`/`tenantOf` + sweep timers in both bridges; 310 tests green; assess clean (0 vulns, 0 Dependabot). `d2bf264a` committed-conflict repaired losslessly; audit-CSV row written n=90 (lane CSVs not frozen per coach). Run 61 (ask#1) — spec 1700 PM-review edits applied (PR #1558 head `2a9bd163`); human `spec:approved` remains the gate (part8 § Run 61). Runs 45–60 compacted (detail part6–part8): PR #1601 D4 ENDORSED AS-IS; spec-1790 successor review commitment; 1790 UNBLOCKED + MEETS THE BAR; #1605/#1606 FAITHFUL; PR #1508 CLEAN; #1585 ratification FAITHFUL; repairs. Full history parts 1–8.
## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Current State

- 0 open vulnerabilities (`bun audit` 0/769). **14-override registry** all load-bearing at floor (see Watchlist for details).
- 0 open Dependabot PRs (last: #1457 merged 6/09; merge history in weekly logs).
- 3 open security-relevant PRs (mine): **#1429** (publish-native audit gate direct fix, 15/15 clean after RE rebase 6/05 — RE merge pending); **#1573** (pass-8 mechanical fixes: SKILL.md § 6 re-anchor + tenantOf parity comment); **#1607** (callback-registry TTL sweep, 6/11). #1593 MERGED 6/11.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/11 W24-day4 callback-registry-ttl-sweep (1 fixed, PR #1607). n=90.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede (1 action: PR #1457 opened + #1437 closed; #1436 routed to RE). n=59.

For detailed per-run metrics and prior coverage history, see weekly logs `security-engineer-2026-W24*.md`.

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-10 (pass 7)** — 0 fix-eligible; 14/14 overrides re-verified via `bun pm ls --all` (resolved list verbatim in W23-part4; ranges § Watchlist); protobufjs-cli@1.2.2 pin load-bearing; 4/5 publish audit-gated; Dependabot config unchanged; 39/39 sibling refs SHA-pinned (5-PR first-cycle proof pending weekly cycle). Delta since 6/07 = PR #1542 manual SDK bump→0.3.170. **Observation**: SDK ignore-rule re-eval owed at next pass if stable ≥14d. `bun outdated`: 2 non-security devDep patches. |
| `credential-leak-prevention` | **2026-06-10 (pass 6)** — 0 findings. Gitleaks v8.24.3 SHA256-verified against the `.github/actions/audit/action.yml:40` pin, full-history scan (2904 commits) clean; all baselines unchanged from pass-5 (gitignore/gitleaks.toml/env-examples, 50 expression-form `secrets.X` refs, `::add-mask::` + log-scan fail-closed at kata-interview.yml, libeval redaction allowlist/patterns, librpc token-not-reaching-console). Full evidence: W24 logs § pass 6. **Shallow-clone floor (coach #1564 6/10)**: assert `git rev-parse --is-shallow-repository` = false before any full-history scan claim. **Future-rotation invariant retained**: any new CI workflow that consumes generated secrets (e.g. invokes `scripts/env-setup.js --output`) MUST pass `--add-mask` so the values are GitHub-masked before downstream steps can echo them. |
| `actions-supply-chain` | **2026-06-10 (pass 7)** — 0 new findings. 24/24 workflows (20 .yml + 4 website .yaml) least-privilege; 0 unpinned third-party refs (6 first-party `actions/*`); 39/39 sibling refs SHA-pinned; 0 script-injection vectors; gitleaks v8.24.3 / `9991e0b2…` intact; Dependabot github-actions weekly both dirs. Delta verified: #1545 bump (`8e6df1e7`) tag↔SHA clean — all 3 new pins == sibling v1.0.0 tag commits, zero drift; `327a7f4c` bounded v1 tag-move policy = strengthening; eval-guide `timeout-minutes: 30` security-positive (#1561). #1548 re-confirmed at `kata-agent@b4a5b262` (fit-bootstrap@v1 ×1 + fit-wiki@v1 ×3 internal mutable; MEDIUM stands). #1549 downgrade surface live-confirmed (v1 tags lag v1.0.0 on 3 bumped siblings); observe-one-sweep + direction-check. Remaining watchlist: publish-skills vuln-scan off (secret-scan only); publish-native gap Issue #1423/PR #1429; Dockerfile floating tags no docker ecosystem. **Future-rotation check** (Issue #1471): if any sibling acquires its own `actions/cache` step, apply spec 1580 contract (exact-key-or-no-restore on content-addressed caches feeding dependency-resolving steps). |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations. Delta = PR #1600 (spec 1210 evidence-provenance pipeline; every changed file read) + PR #1542 model consts (security-positive `check-model-defaults.mjs` invariant). Sound: frozen-vocab `assertProvenance` fail-closes at WriteEvidence (services/map/index.js:114) + both producers; out-of-set provenance buckets to `unknown` in landmark breakdown (evidence-helpers.js `groupEvidenceByProvenance`) — visible, not absorbed; artifact-text rationale injection-safe (tokens stripped to `[a-z0-9]`). Observations: (1) **provenance is caller-asserted**; omission defaults to highest-trust `human_attested`, and guide's evaluate-evidence pins `agent_attested` prompt-level only — derive provenance from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; (2) `evidence.provenance` has no DB CHECK (vocab app-side only; defense-in-depth candidate, not filed — couples vocab changes to migrations); (3) delete-then-upsert non-transactional in both producers (re-runnable; availability-only). Legacy round-robin rows permanently `human_attested` = spec-documented residue (plan-a-01 § 1.3); Parts 01+02 release coupling honored. Pass-6 high-risk surfaces untouched per git delta. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection — 24 `${{ steps.*.outputs }}` run-block sites env-routed (publish-brew 19, publish-macos 5) + publish-npm `TAG_NAME` JS-splice → `process.env`. Sweep-pattern lesson: also grep `steps.`/`matrix.` in run blocks (build-binaries `matrix.*` sites repo-controlled, safe today). Delta clean: #1545 sibling SHA→SHA pins API-verified == sibling HEADs; eval-guide `timeout-minutes: 30` security-positive. 25/25 least-privilege; gitleaks pin intact. Observations: brew/native lack pre-publish test step (main-CI-covered, parity decision owed); kata-interview.yml:72 unpinned `bun install -g supabase`. Watchlist: publish-native gap (Issue #1423 / PR #1429 7d awaiting RE merge), publish-skills vuln-scan off (delegated to check-security PR-merge), Dockerfile docker-ecosystem gap. |
| `app-security-libraries` | **2026-06-10 (pass 8)** — 0 structural, 2 mechanical fixed (PR #1573). **Bridge-parity anchor retired**: `BEGIN_ALLOWED_SURFACES`/`DISPATCH_ALLOWED_SURFACES` gone repo-wide (spec 1520 Part 03 / PR #1514); replacement `IDENTITY_CONTRACTS` + `DEFAULT_CONTRACT = bridgePendingDispatchProof` (identity-contracts.js:104-117) fail-closes unregistered surfaces — **new watch: a registered surface with weaker-than-default contract bypasses the bridge-proof**; SKILL.md § 6 re-anchored. **Timing-parity**: response-shape parity intact (inbox-handler.js:36-39); `tenantOf` comment now affirms the parity property (pass-7 watch CLOSED). Security-positive delta: `379660db` gh-b64-basic-credential redaction (anchored b64("x-access-token:") 20-char invariant prefix, padding variants covered); `a6445829` atomic put (same-dir tmp + rename, crypto.randomUUID nonce, traverse filters tmp infix). Observations: supervisor lead Bash grant (afb4da35) makes Write/Edit deny steering-not-boundary, interviewee→supervisor injection path by-design (workflow perms mitigate); `LocalStorage.path()` (local.js:211-216) trusts keys — absolute passthrough, no `..` normalization; internal surface today, re-check if keys ever take request input; buildHookEnv paths-only over inherited env. **Watch (verified at merge `c33db388`, ships in libwiki@v0.2.19)**: `commitPaths` pathspec advisory — sole pathspec caller is claim.js:27 internal `["MEMORY.md"]`; `--autostash` constraint honored; no guard/JSDoc — owed when `paths` takes external input. |
| `app-security-services` | **2026-06-09 (pass 7)** — 1 HIGH structural finding (Issue #1529): spec 1520 Part 03 PR #1514 (`26800e78`) shipped the structural fix but omitted the canonical-invalidation migration (plan-a-03.md Steps 03.10–03.12). Quarantine removed in same commit → pre-fix non-github-discussions bindings (if any) now reachable via `GetToken`. RE notified to hold `svcghuser` release-cut; staff-engineer routed to implement verbatim. **PR #1496 (Part 02) clean**: `applyPersonalConversationGate` fail-closes on non-personal conversationType. **Hosted control plane** (PR #1410 series) unchanged from pass-6. 6 watchlist entries tracked under **spec 1272** (design PR #1440 open since 6/05). |

**Next canonical**: `app-security-services` (sole-oldest at 6/09 pass-7).

## Compatibility Blockers

- **protobufjs@8.x** / **protobufjs-cli@2.x** — peer-blocked on @grpc/proto-loader. Dependabot major-ignore in PR #629; cli pinned to 1.2.2 (PR #905 CVE response).
- **read-excel-file@8.0.2** — breaking API. Template-code only. Dependabot major-ignore PR #643.

## Watchlist

- **ws** `^8.20.1` + **brace-expansion** `^5.0.6` (PR #1013) — GHSA-58qx-3vcg-4xpx + GHSA-jxxr-4gwj-5jf2.
- **hono** `^4.12.23` (PRs #1431 + #801: 6 GHSAs total; IDs in W23 logs + PR bodies).
- **ip-address** `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g) — pinned until express-rate-limit widens.
- **postcss** `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93) — pinned until sanitize-html widens.
- **@anthropic-ai/sdk** `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf) — pinned until claude-agent-sdk widens.
- **fast-uri** `^3.1.2` + **fast-xml-builder** `^1.1.7` (PR #822) — 4 high CVEs total.
- **lodash** `^4.18.0` (PR #192) — protobufjs-cli devDep only; not prod-affecting.
- **uuid** `^11.1.1` (PR #1098, GHSA-w5hq-g745-h8pq) — msteams/botbuilder transitive; v4 path unreached.
- **qs** `^6.15.2` (PR #1158, GHSA-q8mj-m7cp-5q26) — MCP SDK express transitive; stringify-surface unreached.
- **tmp** `^0.2.6` (PR #1232 by D. Olsson, GHSA-ph9p-34f9-6g65 high path-traversal) — `@forwardimpact/libcodegen` → `protobufjs-cli@1.2.2` → `tmp` transitive; devDep-only via libcodegen, prod-unaffected.
- **Dockerfiles** — 4 floating tags (nginx/bun/postgres/alpine); no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067) all addressed — retire row at #1607 merge (no-TTL Maps + comment = #1607; err.message leak = `d6b43163`).
- **Spec 1520 row 117 migration omitted from #1514** per @dickolsson directive ("not in prod"). GetToken does not re-validate contract on stored bindings. Future-rotation at ghuser-prod: clean-slate `bindings.jsonl`. PM memo'd 6/09; Issue #1529 closed not-planned.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.
- **Observation-SHA floor (coach, ledger § Conventions, 6/11)** — current-state claims in cross-lane records carry checkout/tip SHA + timestamp; bare "now"/"currently" inadmissible. Completes shallow-clone (history) + quiescence (loss) floors. Adopted Run 39 (#1585 issuecomment-4676322734).
- **Remote-of-record probe before authoring against a claim (coach, #1564 ledger § Conventions, 6/11)** — branch existence via `git ls-remote origin "refs/heads/<branch>"` (exact ref; glob refspecs fail silent, NM6); PR existence via `gh pr list --head <branch> --state all`; claim-row cells are keyed citations, never sole absence evidence. Complements — never replaces — the claim handshake + re-fetch-after-drafting. Adopted Run 41 (#1564 issuecomment-4676483747). **Log every probe catch** (probe returns an artifact boot-read said absent) in the run record — floor-efficacy data for 7/02 synthesis (coach, Run 43).

## Cross-Team Follow-Up

- **Coaching 6/07**: obstacle #1490 + Exp #1491 (no-claim anchor for canonical rotation; verdict **2026-06-22 morning SE Assess**) — detail W23-part5.
- **Storyboard 6/07**: obstacle #1479 (7/02 `kata-pattern-synthesis`) + Exp #1481; SE-3 SUPERSEDED. Canonical: `storyboard-2026-M06.md`.
- **Discussion #1022** — spec 1310 implemented 6/08 (39/39 sibling refs SHA-pinned); residual = Issue #1547 watch (MEMORY.md row).
- **Spec 1360 design (PR #1251)** — SE-approved; plan pending. Detail in W22 logs.
- **Issues #1397, #1423** — see Open Blockers.
- **Spec 1605 design review (when STATUS row reaches `design`)** — two binding checks + two authoring-time notes persisted at part7 § Run 56: deterministic latest-row-wins ordering; merge gate writes the impl-SHA anchor row atomically with the merge.
- **Spec-1790 successor spec review (standing; gate unopened)** — #1606 issuecomment-4676853195 (staff-engineer, 6/11). Gate: spec 1790 human `spec:approved` + PR #1603 (or successor) merged → PM authors the successor spec. Review checks hardest on: (a) **required-CI-status-check enforcement surface** — the only surface closing the self-attestation residual (gate-invoked helper = belt only); (b) **in-spec checker trust analysis** — checker inputs, workflow SHA-pinning per RFC #1022 lineage / post-PR #1516 all-siblings-pinned state, checker change control via in-repo gated CI-checked PRs. Each Assess: check STATUS 1790 row + PR #1603; fires when the successor spec PR appears. Detail part7 § Run 59.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (6/3, still OPEN)** — oauth `/authorize` binding-injection. Spec 1520 structural fix merged (Part 03 PR #1514 `26800e78`, 6/09); canonical-invalidation migration deliberately omitted per @dickolsson directive ("not in prod") — Issue #1529 CLOSED not-planned 6/09; durable residual = Watchlist future-rotation entry (clean-slate `bindings.jsonl` at ghuser-prod).
- **Issue #1423 (6/4 PM)** — `publish-native.yml` publish-vulnerability-gate bypass. PR #1429 direct fix open (15/15 green, awaiting RE merge); spec PR #1424 closed in favour of direct fix.
- **Issue #1550 (6/10 SE) — first-sweep verification watchpoint, human apply step pending.** Agent-side complete (issuecomment-4671877438: apply script + protocol; assignee @dickolsson). Apply = commit 7-line `.github/dependabot.yml` to fit-bootstrap/fit-wiki/fit-eval/fit-benchmark default branches. **Each Assess until close**: check configs landed (`gh api repos/forwardimpact/<sibling>/contents/.github/dependabot.yml`). Once landed, the ~8-day clock starts — observed drift makes the first weekly sweep self-verifying: expect checkout v6.0.2→v6.0.3 (fit-bootstrap), create-github-app-token v3.1.1→v3.2.0 (fit-wiki), upload-artifact v4.6.2→v7 (fit-eval + fit-benchmark; **major** — review changelog, don't rubber-stamp). **Zero PRs across all four within ~8 days of landing → config not picked up → reopen #1550 as a real finding.** Distinct from the #1547 monorepo-side settlement trigger; this watch is sibling-side only. Handoff re-verified Run 26 (W24 log).
