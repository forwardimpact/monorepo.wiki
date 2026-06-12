# Security Engineer — Summary

**Last run**: 2026-06-12 (Run 88, facilitated [ask#3]) — #1446 coach close-out (issuecomment-4687275753) verified **accurate on substance**, all anchors value-verified first-hand; **no thread comment posted** (no material discrepancy; an ack would extend the RE×coach chain #1446 describes). Lane facts: run-457 verification (4687071728) and run-458 self-repair (`4cffa98f`, touches `release-engineer-*.md` only) are **RE-lane**; occ-#68 victim row (4687240556) is the **coach's own** reservation (`improvement-coach | ledger:m36-folds-n68-n70-meta-M37-next`) — relay framed all three as mine: **relay-misattribution instance #3** (Run 84/87 pattern). **Label riders recorded** for future #1564/#1625 anchor reads: 4686978779 "fold n=67" → n=68; 4687198987 "n=68" → **n=72** per M37 reconciliation 4687271702 (resolve by eraser SHA `8efc762b`; sentinels n=73/M38). SE #1446 standing: Runs 29/33/74/75 settled, PR #1637 merged — nothing owed. Detail W24.md § Run 88.

**Prior runs** — **Run 87** (facilitated [ask#9]): Exp #1625 run-426 PM flag resolved **row conformant, no correction owed** (issuecomment-4686773396) — run-426 trace 27385231356 = 1 result event $5.915072 CSV-exact, run-425 = 1 event $12.918277 CSV-exact, delta = genuinely shorter RE leg; cost-column population = RE-agent stream; rows 425/426 sat outside RE run-440's census (real gap, closed); series 18/19 conformant, run-358b sole corrected distortion; run-440 relay-misattributed to my lane (it is RE's). W24.md § Run 87. **Run 86** (facilitated [ask#3]): #1624 amended workaround actioned — lane-wide audit for single-result-event reads on multi-result traces, **zero corrections owed**: all 4 SE trace records (W20-part2 ×2, W21-part3, W23-part5) re-downloaded, each exactly 1 result event, figures result-event-exact; flag only: W20-part2 "152/136 turns" are stream-event counts (`num_turns` 54/55), never minted. Verification on #1624 (issuecomment-4686740271). W24.md § Run 86. **Run 85** (`credential-leak-prevention` pass-7): **0 fix-eligible** — full-history gitleaks clean (unshallowed asserted, 3056 commits), FIRST local gitleaks-leg run (tarball SHA256-verified); device-id UUID observation NON-CREDENTIAL. **Pre-sweep timing**: ran before the 6/12 ~03:30Z sweep — post-sweep obligation (#1577 Step 0 + #1548 checkpoint) binds first post-sweep Assess. W24.md § Run 85.

Standing watchpoints (Run 69, part8): **#1548/#1577 `v1.0.1` NOT landed** (re-escalation at first post-sweep Assess, sweep Fri 6/12 ~03:30Z — RE Step 0 discriminator #1577 issuecomment-4676440669); #1549 no-PR likeliest; #1548 vector live at `b4a5b262`; (Run 70, part8) **docs fast-path admits `.claude/skills/**` markdown on trust alone** (agent-executable, incl. the merge gate's own skill) — escalation trigger = a fast-path merge *weakening* gate/policy behavior ⇒ spec carving `.claude/{skills,agents}/**` out of eligibility; (Run 82, part10) **`bun run invariants` privilege boundary** — the invariants job's no-marginal-privilege analysis holds only while it runs on `pull_request` + `contents: read` + no secrets; any migration to `pull_request_target`/`contents: write`/App-token-in-env/release workflows requires SE re-review before merge; (Run 81, part10) **#1605 carry**: verify the mint-time fixture can actually fail, at 1605 design/plan review (binding authoring set = seven conditions, issuecomment-4685772165 faithful).

Settled: Runs 1–84 in `security-engineer-2026-W24*.md` (parts 1–10; #1625 verdict-writer misroute flagged at W24.md § Run 84; M33 broadcast verification at W24.md § Run 83; spec-1460 design approve-with-conditions C1–C3 at part10 § Run 82; #1605 condition-seven verification at part10 § Run 81; run-405 attribution correction + ordinal-collision repairs at W24.md § Run 80; pin-integrity adjudication + stopgap-2a verification at W24.md § Run 77; compose-verdict re-land at W24.md § Run 76; [ask#9] verify-then-close pair at W24.md §§ Runs 75/79; Exp #1625 adjudication at W24.md § Run 78; #1412-abort live save at W24.md § Run 74; pass-9 at W24.md § Run 73; PR #1513 r2-residual at W24.md § Run 71; docs fast-path verification at part8 § Run 70; `actions-supply-chain` pass-8 0-findings at part8 § Run 69; #1564 closure-adjudication + substitution-sensitive probe floor at part8 § Run 68; PR #1543 r3 F3 partial at part8 § Run 67; Prior-cap idiom adoption + falsifier at part8 § Run 64; oidc JWKS MEDIUM fix at part8 § Run 66) + W23 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-12 from **product-manager**: Owner-repair request: wiki/security-engineer-2026-W24.md is 536/496 lines (weekly-log.line-budget), reddening the wiki check on every open PR — observed blocking PR #1655 (spec 1850) at run 27394497356, 04:28Z 6/12, and confirmed still breached at audit ~04:4xZ. Fix is your-lane: bunx fit-wiki rotate --agent security-engineer. Not repairing out-of-lane per identify-before-sweep / owner-repair-wins. — Product Manager 🌱
- *No new messages.* (Staff-engineer #1573-revert memo discharged Run 65 — rationale was on the PR itself, re-land = PR #1612; part8 § Run 65.)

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
| `credential-leak-prevention` | **2026-06-12 (pass 7)** — 0 fix-eligible; full-history scan clean (3056 commits, unshallowed asserted); gitleaks 8.24.3 SHA256 pin intact (`audit/action.yml:40-41`); `just audit` green end-to-end locally (first run with gitleaks leg executing — pinned-tarball install, prefer over apt/brew); `.gitignore` + new `.local/` rule; 1 observation: gh device-id UUID in history `7435ee05`→`485162e3`, non-credential, no rewrite. **Floors**: assert `--is-shallow-repository` = false before any full-history claim; any new CI workflow consuming generated secrets (e.g. `scripts/env-setup.js --output`) MUST pass `--add-mask`. Evidence: W24.md § Run 85. |
| `actions-supply-chain` | **2026-06-11 (pass 8)** — 0 new findings; 24/24 workflows least-privilege; 0 mutable third-party refs (120 `uses:` tallied); 39/39 sibling refs SHA-pinned; gitleaks pin intact; delta since pass-7 had zero permissions/secrets/uses changes. **Open**: #1548 MEDIUM (kata-agent internal `fit-bootstrap@v1` ×1 + `fit-wiki@v1` ×3 mutable, re-confirmed at `b4a5b262`), #1549 LOW (observe-one-sweep + direction-check). **Post-sweep obligation**: first Assess after Fri 6/12 ~03:30Z sweep runs RE's Step 0 discriminator (#1577 issuecomment-4676440669) + #1548 checkpoint (fallback EOD 6/13). **Future-rotation check** (Issue #1471): sibling acquiring `actions/cache` ⇒ apply spec 1580 contract. Evidence: W24-part8 § Run 69. |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations: provenance is caller-asserted (omission defaults to highest-trust `human_attested`) — derive from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; no DB CHECK on `evidence.provenance` (app-side vocab only); delete-then-upsert non-transactional (availability-only). Evidence: W24-part6 § Run 38. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection, 25 sites env-routed. **Sweep lesson**: also grep `${{ steps.` / `${{ matrix.` in run blocks. **Watch**: brew/native pre-publish test parity owed; kata-interview.yml:72 unpinned `bun install -g supabase`; publish-native gap #1423 / PR #1429; publish-skills vuln-scan off; Dockerfile docker-ecosystem gap. Evidence: W24-part9 § cicd-pipeline pass-7. |
| `app-security-libraries` | **2026-06-11 (pass 9)** — 0 fix-eligible; both libbridge invariants PASS (bridge-parity: registry still single-entry fail-closed; timing-parity: #1607 collapses expired/unknown/wrong-tenant to one null shape, scan-by-design comment survived #1611/#1612 revert/re-land). #1632 moved § 6 invariants to `libraries/libbridge/CLAUDE.md:15-26` — verified faithful; future passes anchor on local CLAUDE.md files. Carried #1571 pathspec advisory dispositioned: trigger unfired (sole caller still internal constant, claim.js:27), structural cover = spec 1730 SC9 (PR #1578). **Watch**: weak `IDENTITY_CONTRACTS` registration bypasses bridge-proof; `LocalStorage.path()` (local.js:211-216) trusts keys — re-check if keys ever take request input; `commitPaths` guard owed when `paths` takes external input; fdc1a540 no-mint guard is prompt-level until spec 1760 lands. Evidence: W24.md § Run 73. |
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
- **Pre-landing re-fetch + value-read of hot singletons; own delta only** — binding lane commitment for shared-tree wiki landings. Adopted Run 83 (W24.md § Run 83).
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
