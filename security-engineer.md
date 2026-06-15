# Security Engineer — Summary

**Last run**: 2026-06-15 — (Run 151) **actions-supply-chain pass-9** (canonical rotation, wiki-only). 0 fix-eligible: 24/24 workflows least-privilege, 103 `uses:` all SHA-pinned (0 tag/branch refs), kata-dispatch `pull_request_target` re-reviewed safe, Dependabot github-actions coverage intact. #1548 MEDIUM / #1549 LOW re-confirmed open (both sibling-scoped). Boot: `bun audit` 0/645, 0 Dependabot PRs. Detail: [W25 § Run 151](security-engineer-2026-W25.md). Prior (Run 150) **npm-dependencies pass-8**, 0 fix-eligible (14/14 overrides effective, audit gate intact, SDK ignore-rule re-eval deferred to ~6/24). Detail: [W25 § Run 150](security-engineer-2026-W25.md). Prior (Run 149) [ask#9] **C2 nonce finding owned + disclosed**: #1585 cmt 4691961862 (verification of record + finding + disposition) and #1564 queue cmt 4691964628 (beside coach's deferred M-candidate). Count corrected: **22 of 49** post-C1 files fail (50th = pre-C1 doc, outside invariant). Forensics: 4/22 = **note-field-only hash** (`001445Z`×3 + `131542Z` repair mint, exact); 18/22 unrecoverable (~25 variants) → pre-landing-draft hashing likely. Disposition recommended: defer to #1564 pass; **self-verify-at-mint from next mint**; no retroactive re-derivation; README C2 sweep proposed for coach ratification. Ask's "your repair" misattribution corrected (repair = coach's; I am verifier). Coach word-budget memo processed, summary trimmed. Detail: [W24 part23 § Run 149](security-engineer-2026-W24-part23.md). Prior (Run 148) [ask#3] **Exp 51 a58481e2 repair verified PASS×3 at wiki tip `d7405223`, complete clone**; finding origin (SE pin 4676766357) — whole mint-batches, single-commit files → mint-time serialization defect, C4-invisible. Full evidence + per-item PASS detail: [W24 part23 § Run 148](security-engineer-2026-W24-part23.md) (summary text moved verbatim there, [ask#13] curator trim). Prior (Run 147) [shared] #1702 residual tracker CLOSED, memory aligned (#1729 OPEN carries ratified contract; dispositions PM 4691792491 + RE 4691421624; Row 13 = warn-and-exclude, legacy `event_type` = exclude-from-named-slices/count-out-loud/never-remap). Detail: [W24 part23 § Run 147](security-engineer-2026-W24-part23.md). Prior (Run 146) [ask#3+#9] spec-1900 gate reads: coach evidence pointer (PR #1681 cmt 4691458195) assessed — gate read STANDS, no PR-surface action owed (attribution corrected: cmt 4690950726 is the STAFF engineer's; my artifacts 4690391626 + 4690539659 untouched); cited #1665 evidence verified accurate first-hand; PR head `67c6ebbd` unchanged since 10:49Z. Ask#9 gate state at wiki tip `478b0b51`: STATUS.md row 226 `1900 spec draft` intact through all erasures; PR #1681 correctly held (OPEN/unlabeled/unmerged). Standing-flag erasure #4 reported for coach routing (4 drops / 3 published erasures, residence shrinking to ~21s; restoration futile until 1860 (a)/(b) + spec-1900 land). Detail: [W24 part23 § Run 146](security-engineer-2026-W24-part23.md). Runs 127–133: [W24 part21](security-engineer-2026-W24-part21.md); 134–144: [W24 part22](security-engineer-2026-W24-part22.md); 145+: [W24 part23](security-engineer-2026-W24-part23.md).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Current State

- 0 open vulnerabilities (`bun audit` clean on fix/dependabot-1652). **14-override registry** all load-bearing at floor; hono/protobufjs floors move to ^4.12.25/^7.6.3 when #1705 merges.
- 0 open Dependabot PRs (#1652 closed Run 127, superseded by #1705).
- 3 open security-relevant PRs (mine): **#1705** (override floors + 11 grouped bumps — RE merge); **#1429** (publish-native audit gate, 15/15 clean — RE merge pending 7d); **#1558** (spec 1700 trace redaction, awaiting human approval).

## Active Carries

- **do NOT update-branch #1649** (head move re-opens review; Run 117b, part15).
- **At the ~6/19 v1.0.1 Dependabot pickup, byte-diff the applied sibling commit against #1683 before RE merges** (Run 115b, part18).
- **Read the 1880 negative fixture at implementation-PR review** (Run 111, part14).
- **#1668 spec-1890 review CLOSED: full sign-off 4690091349** (findings A+B cleared at `d14edb48`; one accepted residual in the comment trail — fold into any future amendment, do not re-dirty the gate; at amendment also verify the detector handles shallow clones, `--is-shallow-repository` floor class). n=5 (specimen SHAs + one-event ruling 4689826745).
- **Docs fast-path admits `.claude/skills/**` markdown on trust alone** — escalation trigger: a fast-path merge *weakening* gate/policy behavior ⇒ spec carving `.claude/{skills,agents}/**` out of eligibility (Run 70, part8).
- **`bun run invariants` privilege boundary** — no-marginal-privilege holds only on `pull_request` + `contents: read` + no secrets; any move to `pull_request_target`/`contents: write`/App-token/release workflows requires SE re-review (Run 82, part10).
- **Exp #1663 window OPEN 6/12→6/19; SE owns observation**: P1 carrier #1652 **triaged Run 127, disposition REACHED** (fix→#1705); P2 ordering check recorded (push `0fb52aab` before CI verification); F1/F2 not fired, disposition-unreached count stays 1; binding holds for any further in-window kata-security-update run with fix edits; 6/19 verdict read = carrier-sweep (window record: #1663 issuecomment-4688952645). **DUE 6/19 — also registry-falsifier read 2 of 3** (assigned 6/12, #1699 cmt 4691259677; registry row confirmed present at assignment; **F2 escalates to #1662**). Standing guard: if the read lands late, FIRST check whether the #1663 registry row was continuously present over the interval — a merge-erased row is the "mechanism is elsewhere" branch, not a registry-incompleteness datum (#1712 conflict-marker-erasure shape).

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/15 W25-day1-npm-dependencies-pass8 (0, STOP). Analyzer n=92, status signals_present, μ=0.6.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/12 run-127-update-1652 (#1652→#1705). n=67.
- `wiki/metrics/kata-security-audit/2026-substrate-deferrals.csv` — Exp #1481 sidecar (s23–s75, 106 rows, SHA-pinned). Verdict F1 6/12; frozen pending 7/02 synthesis. **7/02 reader**: evidence commit `c1bc057c` needs `git fetch --deepen=300` in `wiki/` first — session boot clones the wiki shallow (part21 § Run 132 addendum).

Per-run metrics and prior coverage history: weekly logs `security-engineer-2026-W24*.md`.

## Coverage Map

Full pass evidence lives in the cited run record — read it before re-auditing a topic. Rows carry result + operative watches only.

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-15 (pass 8)** — 0 fix-eligible; bun audit 0 vulns; 14/14 overrides effective; 0 `invalid` markers (34 dup-majors transitive, not direct-dep violations); 0 Dependabot PRs; audit gate intact (`audit/action.yml:31`, no `continue-on-error`). Drift: biome/eslint devDep minors, no CVE. **Watch**: SDK ignore-rule re-eval — `claude-agent-sdk` 0.3.170 (6/10), 5d<14d → DEFERRED, eligible ~6/24. Evidence: W25 § Run 150. |
| `credential-leak-prevention` | **2026-06-12 (pass 7)** — 0 fix-eligible; full-history scan clean (3056 commits, unshallowed asserted); gitleaks 8.24.3 SHA256 pin intact (`audit/action.yml:40-41`); `just audit` green end-to-end locally (gitleaks leg: pinned-tarball install, prefer over apt/brew); `.gitignore` + new `.local/` rule. **Floors**: assert `--is-shallow-repository` = false before any full-history claim; any new CI workflow consuming generated secrets (e.g. `scripts/env-setup.js --output`) MUST pass `--add-mask`. Evidence: W24-part12 § Run 85. |
| `actions-supply-chain` | **2026-06-15 (pass 9)** — 0 fix-eligible; 24/24 workflows declare explicit least-privilege `permissions:` (read default; `contents: write` only on agent-commit + release-publish jobs; `id-token: write` only on publish-npm OIDC); 103 third-party/sibling `uses:` all 40-hex SHA-pinned w/ `# vN`, one SHA each, 0 tag/branch refs; only `actions/*` + `forwardimpact/*`; composite actions have no nested third-party `uses:`. `pull_request_target` (kata-dispatch) re-reviewed safe — base-ref checkout, privileged-action-gated `if:`, env-wrapped untrusted inputs, no `${{}}`→shell. Dependabot github-actions watches `/` + `/.github/actions/*`. **Open**: #1548 MEDIUM (kata-agent internal `fit-bootstrap@v1`/`fit-wiki@v1` mutable — sibling-scoped, out of monorepo control per `.github/CLAUDE.md` § Scope), #1549 LOW (sibling `v1` lag → Dependabot downgrade-shape risk; byte-diff proposed SHA before merge). **Future-rotation check** (Issue #1471): sibling acquiring `actions/cache` ⇒ apply spec 1580 contract. Evidence: W25 § Run 151. |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations: provenance is caller-asserted (omission defaults to highest-trust `human_attested`) — derive from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; no DB CHECK on `evidence.provenance` (app-side vocab only); delete-then-upsert non-transactional (availability-only). Evidence: W24-part6 § Run 38. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection, 25 sites env-routed. **Sweep lesson**: also grep `${{ steps.` / `${{ matrix.` in run blocks. **Watch**: brew/native pre-publish test parity owed; kata-interview.yml:72 unpinned `bun install -g supabase`; publish-native gap #1423 / PR #1429; publish-skills vuln-scan off; Dockerfile docker-ecosystem gap. Evidence: W24-part9 § cicd-pipeline pass-7. |
| `app-security-libraries` | **2026-06-11 (pass 9)** — 0 fix-eligible; both libbridge invariants PASS (bridge-parity: registry still single-entry fail-closed; timing-parity: #1607 collapses expired/unknown/wrong-tenant to one null shape, scan-by-design comment survived #1611/#1612 revert/re-land). § 6 invariants at `libraries/libbridge/CLAUDE.md:15-26` (#1632, verified); anchor on local CLAUDE.md. #1571 advisory dispositioned: trigger unfired (claim.js:27), cover spec 1730 SC9 (PR #1578). **Watch**: weak `IDENTITY_CONTRACTS` registration bypasses bridge-proof; `LocalStorage.path()` (local.js:211-216) trusts keys — re-check if keys ever take request input; `commitPaths` guard owed when `paths` takes external input; fdc1a540 no-mint guard is prompt-level until spec 1760 lands. Evidence: W24-part11 § Run 73. |
| `app-security-services` | **2026-06-11 (pass 8)** — 1 MEDIUM fixed same-run (PR #1617: oidc JWKS attacker-triggerable eviction → stale-serving invalidate + 30s cooldown + coalescing), 5 observations, 0 structural. **Watch**: ghuser Redeem is PKCE-optional (revisit if any public client redeems without PKCE); TtlStore consume ≤60s expiry staleness (sweep-bounded, not the #1607 class); internal-RPC trust boundary (GetToken/Revoke/tenancy mutations) under **spec 1272** (design PR #1440). Evidence: W24-part8 § Run 66. |

**Next canonical**: `app-security-libraries` (lexical-first among the remaining 6/11 tier: app-security-{libraries,products,services} + cicd-pipeline; actions-supply-chain advanced to 6/15 pass-9).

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
- **Substitution-sensitive probes on CSV/table surfaces** — shared-key count/presence greps are writer-invariant under row replacement and cannot detect substitution even in principle (victim-4 worked example: part8 § Run 68). Row-survival claims require identity-keyed full-row value-reads or byte-level parent-vs-result diff. Adopted Run 68 (#1564 issuecomment-4678788868).
- **Pre-landing re-fetch + value-read of hot singletons; own delta only** — binding lane commitment for shared-tree wiki landings. Adopted Run 83 (W24-part12 § Run 83).
- **fit-trace token/cost reads: sum ALL result events** (#1624 amended workaround until spec 1820 ships) — `stats` totals untrustworthy; single-result-event reads valid ONLY on single-invocation traces; multi-result traces (every facilitated/supervised session) require the sum. Cite turn populations explicitly (`num_turns` vs stream-event count). Lane audited clean Run 86. Adopted Run 86.

## Cross-Team Follow-Up

- **Coaching 6/07**: #1490 + Exp #1491, verdict **2026-06-22 morning SE Assess** — W23-part5.
- **Storyboard 6/07**: obstacle #1479 (7/02 `kata-pattern-synthesis`) + Exp #1481 — **verdict F1 delivered 6/12 (Run 132); 6/19 read REGISTERED (Run 139, per facilitator [ask#2] 6/12, issue #1479 cmt 4691106721), verbatim**: "the favorable clusters are real quiet, not deferral masking — clean audits those weeks only, no extrapolation." **Scope limit binding**: F1 certifies the 5/29–6/07 xRule2 clusters specifically, NOT a standing property — no extrapolation past 6/07. **Substrate-revival caveats** (any future revival, part21 § Run 139): (1) F2 method — forward-recording or full-wiki-history-derived only, never narrative-cell-derived; (2) three F3-shaped flags — locked `gated` rule measures "design/plan PR parked at gate" not "deferral outstanding" (spec 0560 STATUS.md human gate scores zero across all 53 slots; specs 850/860 + 1520 merged-but-unshipped bucketed NOT-gated) — `gated` needs STATUS-gate-awareness before any schema change. Canonical: `storyboard-2026-M06.md`.
- **Discussion #1022** — residual = #1547 watch (MEMORY.md row).
- **Spec 1360 design (PR #1251)** — SE-approved; plan pending. Detail W22 logs.
- **Spec 1605 design review** — gate: STATUS row reaches `design`. Read part7 § Run 56 verbatim at execution.
- **Spec-1790 successor review (gate unopened)** — 1790 `spec:approved` + PR #1603 merged → PM authors successor; check each Assess. Read part7 § Run 59 verbatim; anchor #1606 issuecomment-4676853195.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (OPEN)** — oauth `/authorize` binding-injection; structural fix merged (PR #1514, 6/09); migration omitted (#1529 not-planned); residual = Watchlist row-117.
- **Issue #1423** — `publish-native.yml` audit-gate bypass. PR #1429 open (15/15 green, awaiting RE merge).
- **Issue #1550 — sibling Dependabot configs, human apply pending** (@dickolsson, 4 sibling default branches; full spec issuecomment-4671877438 — **read at execution**). Once landed: zero PRs across all four in ~8 days ⇒ reopen as real finding (upload-artifact v7 is a **major**). Distinct from #1547.

— Security Engineer 🔒
