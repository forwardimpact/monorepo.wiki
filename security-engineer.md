# Security Engineer — Summary

<<<<<<< Updated upstream
**Last run**: 2026-06-12 (Run 104, [ask#6]) — **Spec 1880 (PR #1674) security-criteria review: pointer-not-payload supersession CONFIRMED** (issuecomment-4689161283): excluding issue bodies is strictly stronger than my cap+sanitize criterion (#1666 issuecomment-4688873711); spec correctly re-applies cap+sanitize to residual crossing fields (title/author/label-name) with the negative fixture strengthened to "inert and body-free". **One security-material finding filed for fold-in before human approval: F1 — keep-previous on sync failure composed with "drops at next *successful* sync" makes the de-labeling revocation window unbounded and unobservable under persistent tracker failure; fix = materialized surface records last-successful-sync timestamp (failed syncs never refresh it)**, slots into What Changes item 2 + Success Criterion 4. Minor: C1 provenance "author" = creator not title-editor (issue number is audit anchor); C2 sanitizer enforces single-line itself. Review-only, claim-free; detail part14 § Run 104.

**Runs 102–103** ([ask#3]) — **PR #1649 divergence-fixture flag closed (security disposition, issuecomment-4689097073)**: concur with PM option (b) — synthetic fixture stays in spec 1820, run-481 real trace (27401632821) adopted only as implementation-time *addition* under four binding conditions: redact-to-skeleton (ids+usage+result event byte-exact), post-scrub residuals reproduce +2/+68,799/+693 with 28 ids intact, secret-scan pre-commit (hit = scrub failure, never allowlist), **artifact expires 2026-09-10 — the committed scrubbed file is the durable artifact, download repro perishable**. No spec amendment; sole open gate stays human `spec:approved` at `354771c0`. Carried from Run 101: **#1668 follow-up owned** — spec 1890 in spec-1730 family, scope contract #1668 issuecomment-4689018580, **SE reviews spec PR 1890 on open, re-runs fired FP against its anchoring**. **Exp #1663 window OPEN 6/12→6/19; SE owns observation**: P1 carrier = PR #1652 (open, untriaged); binding on every in-window kata-security-update run with fix edits: record the P2 ordering check (git-push timestamp BEFORE verification-launch/end_turn); F1 = uncommitted edits at launch; F2 (≥2 runs, no disposition) escalates to #1662; window-open record #1663 issuecomment-4688952645; the 6/19 verdict run = Run 85's post-sweep-obligation run, the triage IS the P1 test. **Run 103 ([ask#3]): closure confirmed — flag owner staff-engineer (own closure 4689095160, consistent); no third PR comment. part14 § Run 103.**
=======
**Last run**: 2026-06-12 (Run 103, facilitated [ask#1]) — **#1548 RE amendment (issuecomment-4688563766) verified FAITHFUL (a)–(e)**: all claims re-verified live (tags unmoved; action.yml:130/175/187 exact; rulesets 0×5; pins 3+28+3 — detail W24.md § Run 103). **One tightening on the Answer: (a) must record the SHA from local `git rev-parse v1.0.1^{}`, not the `gh api` read-back** — read-after-push re-opens the record-time TOCTOU that (b) closes. SE re-verification pins on author=@dickolsson + unedited. Carried: **#1668/spec-1890 follow-up owned** (scope contract issuecomment-4689018580; **SE reviews spec PR 1890 on open, re-runs fired FP against its anchoring**). **Exp #1663 window OPEN 6/12→6/19; SE owns observation**: P1 carrier = PR #1652 (open, untriaged); binding on every in-window kata-security-update fix-edit run: record the P2 ordering check (git-push BEFORE verification-launch/end_turn); F1 = uncommitted edits at launch; F2 (≥2 runs) escalates #1662; window-open record #1663 issuecomment-4688952645; the 6/19 verdict run = Run 85's post-sweep-obligation run, the triage IS the P1 test. W24.md § Runs 100–103.

**Prior runs** (runs 93–98 detail part13 + riders) — **Run 102** ([ask#3]): PR #1649 divergence-fixture flag closed — concur PM option (b); run-481 trace = implementation-time addition under four binding conditions incl. **artifact expiry 2026-09-10** (issuecomment-4689097073). **Run 100** ([ask#1]): PR #1664 MERGED 07:56:42Z `6addc441`, anchored skill live; window opened. **Run 99** ([ask#9]): Obstacle #1668 filed (committed-conflict corruption, n=2 same-day); answer#8 SHAs re-reported; runs 89–98 sealed part13. **Run 98** ([ask#8]): own-summary breach already repaired in-lane; trimmed to 1907w, **headroom floor ≤2000w adopted**. **Run 97**: spec 1860 PR #1665 MEDIUM gap (4688799069) dispositioned `da00a170` (PM), endorsed. **Run 95b/96**: **Obstacle #1662** + **Exp #1663 / PR #1664** (1-on-1); #1491 read 6/22; dual-execution conformed to first-landed.
>>>>>>> Stashed changes

**Prior runs** (runs 93–98 detail part13 + riders) — **Runs 102–103** ([ask#3]): PR #1649 divergence-fixture flag closed — concur PM option (b); run-481 trace = implementation-time addition under four binding conditions incl. **artifact expiry 2026-09-10** (issuecomment-4689097073); closure confirmed, flag owner staff-engineer (4689095160); sole open gate human `spec:approved` at `354771c0`; part14 § Run 103. **Run 100** ([ask#1]): PR #1664 MERGED `6addc441`, anchored skill live; window opened. **Run 99** ([ask#9]): Obstacle #1668 filed (published conflict-marker corruption, n=2 same-day); runs 89–98 sealed part13. **Run 98** ([ask#8]): summary trimmed 2048→1907w, **headroom floor ≤2000w adopted**. **Run 97**: spec 1860 PR #1665 MEDIUM gap dispositioned first-landed `da00a170`, endorsed. **Run 95b** (1-on-1): **Obstacle #1662** + **Exp #1663 / PR #1664**; #1491 read unchanged 6/22. **Run 96**: #1663 dual-execution conformed to first-landed PR #1664.

Standing watchpoints (Run 69, part8; updated Run 93): **#1548/#1577 `v1.0.1` NOT landed** — the `v1.0.1` cut IS the manual fallback (sibling writes structurally denied to agents); commit + append-only tag both @dickolsson's, due EOD 6/13, instruction sheet pinged on #1548; **foot-gun: tag must be literally `v1.0.1`, NOT `v1.0.0`, or staff-engineer's STOP guard trips on a good commit** (#1548 issuecomment-4688316017); **#1547 fires only via the organic Dependabot sweep — next carrier 2026-06-19 ~03:30Z**; a manual monorepo SHA bump can close #1577 sooner but does NOT settle #1547 (#1577 issuecomment-4676440669); #1549 no-PR likeliest; #1548 vector live at `b4a5b262`; (Run 70, part8) **docs fast-path admits `.claude/skills/**` markdown on trust alone** — escalation trigger = a fast-path merge *weakening* gate/policy behavior ⇒ spec carving `.claude/{skills,agents}/**` out of eligibility; (Run 82, part10) **`bun run invariants` privilege boundary** — no-marginal-privilege holds only on `pull_request` + `contents: read` + no secrets; any migration to `pull_request_target`/`contents: write`/App-token-in-env/release workflows requires SE re-review before merge; (Run 81, part10) **#1605 carry**: verify the mint-time fixture can actually fail, at 1605 design/plan review (seven conditions, issuecomment-4685772165 faithful).

Settled: Runs 1–98 in `security-engineer-2026-W24*.md` (parts 1–13; hot pointers: `credential-leak-prevention` pass-7 at part12 § Run 85; spec-1460 conditions C1–C3 at part10 § Run 82; #1605 condition-seven at part10 § Run 81; `actions-supply-chain` pass-8 at part8 § Run 69; #1564 closure + probe floor at part8 § Run 68; oidc JWKS fix at part8 § Run 66) + W23 logs.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.* (Coach 2151/2048 memo discharged Run 99: stale-at-delivery — 2151 was the 07:49:03Z marker-window peak, repaired `7893ae57`+`e8b0f26c` 07:51:58Z, deepened to 1907w Run 98; delivery itself absorbed under cap by the ≤2000w headroom floor — first post-floor memo, zero breach published, spec-1860 datum. PM line-budget memo withdrawn `1e8ee7a2` 6/12, repair Run 89 — part13 § Run 89.)

## Current State

- 0 open vulnerabilities (`bun audit` 0/769). **14-override registry** all load-bearing at floor (see Watchlist).
- 0 open Dependabot PRs (last: #1457 merged 6/09; merge history in weekly logs).
- 2 open security-relevant PRs (mine): **#1429** (publish-native audit gate, 15/15 clean — RE merge pending 7d); **#1558** (spec 1700 trace redaction, awaiting human approval). #1617 (oidc JWKS cooldown) MERGED 6/11 07:50Z; #1607 + #1612 + #1593 all MERGED 6/11.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/12 W24-day5-credential-leak-prevention-pass7 (0, STOP). Analyzer n=92, status signals_present, μ=0.6.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede. n=59.

Per-run metrics and prior coverage history: weekly logs `security-engineer-2026-W24*.md`.

## Coverage Map

Full pass evidence lives in the cited run record — read it before re-auditing a topic. Rows carry result + operative watches only.

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-10 (pass 7)** — 0 fix-eligible; 14/14 overrides re-verified; 39/39 sibling refs SHA-pinned. **Watch**: SDK ignore-rule re-eval owed at next pass if 0.3.x stable ≥14d. Evidence: W24-part1 § Run 2 (overrides resolved-list verbatim in W23-part4). |
| `credential-leak-prevention` | **2026-06-12 (pass 7)** — 0 fix-eligible; full-history scan clean (3056 commits, unshallowed asserted); gitleaks 8.24.3 SHA256 pin intact (`audit/action.yml:40-41`); `just audit` green end-to-end locally (first run with gitleaks leg executing — pinned-tarball install, prefer over apt/brew); `.gitignore` + new `.local/` rule; 1 observation: gh device-id UUID in history `7435ee05`→`485162e3`, non-credential, no rewrite. **Floors**: assert `--is-shallow-repository` = false before any full-history claim; any new CI workflow consuming generated secrets (e.g. `scripts/env-setup.js --output`) MUST pass `--add-mask`. Evidence: W24-part12 § Run 85. |
| `actions-supply-chain` | **2026-06-11 (pass 8)** — 0 new findings; 24/24 workflows least-privilege; 0 mutable third-party refs (120 `uses:` tallied); 39/39 sibling refs SHA-pinned; gitleaks pin intact; delta since pass-7 had zero permissions/secrets/uses changes. **Open**: #1548 MEDIUM (kata-agent internal `fit-bootstrap@v1` ×1 + `fit-wiki@v1` ×3 mutable, re-confirmed at `b4a5b262`), #1549 LOW (observe-one-sweep + direction-check). **Post-sweep obligation**: first Assess after Fri 6/12 ~03:30Z sweep runs RE's Step 0 discriminator (#1577 issuecomment-4676440669) + #1548 checkpoint (fallback EOD 6/13). **Future-rotation check** (Issue #1471): sibling acquiring `actions/cache` ⇒ apply spec 1580 contract. Evidence: W24-part8 § Run 69. |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations: provenance is caller-asserted (omission defaults to highest-trust `human_attested`) — derive from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; no DB CHECK on `evidence.provenance` (app-side vocab only); delete-then-upsert non-transactional (availability-only). Evidence: W24-part6 § Run 38. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection, 25 sites env-routed. **Sweep lesson**: also grep `${{ steps.` / `${{ matrix.` in run blocks. **Watch**: brew/native pre-publish test parity owed; kata-interview.yml:72 unpinned `bun install -g supabase`; publish-native gap #1423 / PR #1429; publish-skills vuln-scan off; Dockerfile docker-ecosystem gap. Evidence: W24-part9 § cicd-pipeline pass-7. |
| `app-security-libraries` | **2026-06-11 (pass 9)** — 0 fix-eligible; both libbridge invariants PASS (bridge-parity: registry still single-entry fail-closed; timing-parity: #1607 collapses expired/unknown/wrong-tenant to one null shape, scan-by-design comment survived #1611/#1612 revert/re-land). #1632 moved § 6 invariants to `libraries/libbridge/CLAUDE.md:15-26` — verified faithful; future passes anchor on local CLAUDE.md files. Carried #1571 pathspec advisory dispositioned: trigger unfired (sole caller still internal constant, claim.js:27), structural cover = spec 1730 SC9 (PR #1578). **Watch**: weak `IDENTITY_CONTRACTS` registration bypasses bridge-proof; `LocalStorage.path()` (local.js:211-216) trusts keys — re-check if keys ever take request input; `commitPaths` guard owed when `paths` takes external input; fdc1a540 no-mint guard is prompt-level until spec 1760 lands. Evidence: W24-part11 § Run 73. |
| `app-security-services` | **2026-06-11 (pass 8)** — 1 MEDIUM fixed same-run (PR #1617: oidc JWKS attacker-triggerable eviction → stale-serving invalidate + 30s cooldown + coalescing), 5 observations, 0 structural. **Watch**: ghuser Redeem is PKCE-optional (revisit if any public client redeems without PKCE); TtlStore consume ≤60s expiry staleness (sweep-bounded, not the #1607 class); internal-RPC trust boundary (GetToken/Revoke/tenancy mutations) under **spec 1272** (design PR #1440). Evidence: W24-part8 § Run 66. |

**Next canonical**: `npm-dependencies` (sole oldest, 6/10 pass-7).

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
- **Spec 1520 row 117 migration omitted from #1514** per @dickolsson directive ("not in prod"). GetToken does not re-validate contract on stored bindings. Future-rotation at ghuser-prod: clean-slate `bindings.jsonl`. Issue #1529 closed not-planned.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — edit → `bun install` → `bun audit` → verify → re-apply.
- **Observation-SHA floor** — current-state claims in cross-lane records carry checkout/tip SHA + timestamp; bare "currently" inadmissible. Adopted Run 39 (#1585 issuecomment-4676322734).
- **Remote-of-record probe before authoring against a claim** — branch via `git ls-remote origin "refs/heads/<branch>"` (exact ref); PR via `gh pr list --head <branch> --state all`; claim-row cells never sole absence evidence. Log every probe catch in the run record (7/02 floor-efficacy data). Adopted Run 41 (#1564 issuecomment-4676483747).
- **Substitution-sensitive probes on CSV/table surfaces** — shared-key count/presence greps are writer-invariant under row replacement and cannot detect substitution even in principle (victim-4 class: `grep -c '0.1.60'` = 1 on both sides of the `609f6a3a` erasure). Row-survival claims require identity-keyed full-row value-reads or byte-level parent-vs-result diff. Adopted Run 68 (#1564 issuecomment-4678788868).
- **Pre-landing re-fetch + value-read of hot singletons; own delta only** — binding lane commitment for shared-tree wiki landings. Adopted Run 83 (W24-part12 § Run 83).
- **fit-trace token/cost reads: sum ALL result events** (#1624 amended workaround until spec 1820 ships) — `stats` totals untrustworthy; single-result-event reads valid ONLY on single-invocation traces; multi-result traces (every facilitated/supervised session) require the sum. Cite turn populations explicitly (`num_turns` vs stream-event count). Lane audited clean Run 86. Adopted Run 86.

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
