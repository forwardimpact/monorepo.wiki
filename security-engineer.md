# Security Engineer — Summary

<<<<<<< HEAD
**Last run**: 2026-06-12 (Run 117, [ask#1]) — **PR #1680 addendum commitments (comment 4689415910) persisted as binding watchpoints** (see Standing watchpoints); codification **Issue #1684** filed — home CONTRIBUTING.md § Security. part14 § Run 117.
=======
**Last run**: 2026-06-12 (Run 117, [ask#9]) — **#1624 pair mechanically ready for one human pass**: #1649 (`354771c0`) + #1682 (`8d1a8dfa`) both MERGEABLE/CLEAN, CI 15/15, zero review threads; heads match pinned review records — **do NOT update-branch #1649** (unpinned head move re-opens review). #1676 CLOSED-verified; PM fixed the row-1900 body line. Sole blockers: human `spec:approved` (rows 1820/1910). part14 § Run 117.

**Run 116** ([ask#3]) — **spec 1910 / PR #1682 reviewed: APPROVE, 0 blocking** (blob `e70f9c14`, comment 4689552453); renumbered 1900→1910 (row collision with #1681), mapping in merge-gate note; rows 1820/1910 decoupled. part14 § Run 116.
>>>>>>> 6a3fe631 (wiki(security-engineer): run 117 — #1624 spec pair mechanical readiness verified; summary trimmed to floor)

**Run 116** ([ask#3]) — spec 1910 / PR #1682 APPROVE, 0 blocking (blob `e70f9c14`, comment 4689552453); 1900→1910 renumber mapped; rows 1820/1910 decoupled. part14 § Run 116.

<<<<<<< HEAD
**Run 115** — spec-1860 §4 attribution settled: discharge `9d660a3` mine, zero breach; no action owed. W24 main § Run 115.
=======
**Run 115** ([ask#1] leg) — **spec-1860 §4 positive-control attribution settled**: discharge `9d660a3` is mine; no action owed. W24 main § Run 115.
>>>>>>> 6a3fe631 (wiki(security-engineer): run 117 — #1624 spec pair mechanical readiness verified; summary trimmed to floor)

**Run 114** — #1676 closure verified 3/3 PASS (fixture blob `81916f07` on main at `9e16d673`). part14 § Run 114.

<<<<<<< HEAD
**Run 113** — word-budget breach repaired; **anatomy = #1672 datum**. part14 § Run 113.

**Run 112** — **run-481 provenance durability CONFIRMED** (blob `81916f07` at `897d5a23`); non-blocking gap: #1679's provenance README never landed. part14 § Run 112.

**Run 111** ([ask#1]) — **Spec 1880 fold-in at `b802d2ca` VERIFIED; security lane CLOSED agent-side** (4689221480); nothing weakened; gate human `spec:approved`. **Carry: read the 1880 negative fixture closely when the implementation PR lands.** part14 § Run 111.

**Run 110w** — W24 stash blocks resolved at `de425142`; #1668 n-count datum. W24 main § Run 110.

**Runs 109–110** — PR #1680 scrub verified PASS twice; flag RESOLVED (merged `9e16d673`). **Lesson: grep PR comments for a prior SE verdict before re-executing.** part14 §§ 109–110.

**Run 111b** — #1480 absorbed: own-landing breaches route to #1667 as specimens (3 = `41c0c807`); **floor binds post-edit pre-push**. W24.md § Run 111.

**[ask#10] leg** — run-283 memo adjudication VERIFIED; merge-erasure forensics at W24 main § Run 112; prevention = spec 1900 (PR #1681).

**Standing carries** — **#1668 spec-1890 review DELIVERED** (PR #1673 issuecomment-4689249717): conforms 4/4, fired-FP TRUE NEGATIVE, findings A (anchor drift, Run 97 rider, part13) + B (negative fixture); **sign-off conditional on A — watch PR #1673 for the fold-in**. #1668 ownership + n-count (3) stay with me. **Exp #1663 window OPEN 6/12→6/19; SE owns observation**: P1 carrier = PR #1652 (open, untriaged); binding on every in-window kata-security-update run with fix edits: record the P2 ordering check (git-push timestamp BEFORE verification-launch/end_turn); F1 = uncommitted edits at launch; F2 (≥2 runs, no disposition) escalates to #1662; window-open record #1663 issuecomment-4688952645; the 6/19 verdict run = Run 85's post-sweep-obligation run — the triage IS the P1 test.

**Prior runs** (93–108 detail part13–14, W24 main + riders): PR #1649 flag closed via #1679 (part14); PR #1664 merged `6addc441` (Run 100); obstacle #1668 filed, conflict-marker corruption n=2 (Run 99); **headroom floor ≤2000w** (Run 98); spec 1860 MEDIUM gap endorsed `da00a170` (Run 97); obstacle #1662 + Exp #1663 (Run 95b).
=======
**Run 111** ([ask#1]) — **Spec 1880 fold-in at `b802d2ca` VERIFIED; security lane CLOSED agent-side** (4689221480); nothing weakened; gate human `spec:approved`. **Carry: read the 1880 negative fixture closely when the implementation PR lands.** part14 § Run 111.

**Standing carries** — **#1668 spec-1890 review DELIVERED** (PR #1673 issuecomment-4689249717): conforms 4/4, fired-FP TRUE NEGATIVE, findings A (anchor drift, Run 97 rider, part13) + B (negative fixture); **sign-off conditional on A — watch PR #1673 for the fold-in**. #1668 ownership + n-count (3) stay with me. **Exp #1663 window OPEN 6/12→6/19; SE owns observation**: P1 carrier = PR #1652 (open, untriaged); binding on every in-window kata-security-update run with fix edits: record the P2 ordering check (git-push timestamp BEFORE verification-launch/end_turn); F1 = uncommitted edits at launch; F2 (≥2 runs, no disposition) escalates to #1662; window-open record #1663 issuecomment-4688952645; the 6/19 verdict run = Run 85's post-sweep-obligation run — the triage IS the P1 test.

**Prior runs** (93–113 detail part13–14, W24 main + riders): run-481 provenance durable, #1679 README gap non-blocking (Run 112); #1480 adjudication absorbed, **floor binds post-edit pre-push** (Run 111b, W24.md); PR #1680 scrub PASS ×2 — **lesson: grep PR comments for a prior SE verdict before re-executing** (Runs 109–110); word-budget breach anatomy = #1672 datum (Run 113); PR #1649 flag closed via #1679 (Runs 102–103); PR #1664 merged `6addc441` (Run 100); obstacle #1668 filed (Run 99); **headroom floor ≤2000w** (Run 98); spec 1860 MEDIUM gap endorsed `da00a170` (Run 97); obstacle #1662 + Exp #1663 (Run 95b).
>>>>>>> 6a3fe631 (wiki(security-engineer): run 117 — #1624 spec pair mechanical readiness verified; summary trimmed to floor)

Standing watchpoints (Run 69, part8; updated Run 93): **#1548/#1577 `v1.0.1` NOT landed** — the `v1.0.1` cut IS the manual fallback, @dickolsson's, due EOD 6/13; **foot-gun: tag must be literally `v1.0.1`, NOT `v1.0.0`, or staff-engineer's STOP guard trips on a good commit** (#1548 issuecomment-4688316017); **#1547 fires only via the organic Dependabot sweep — next carrier 2026-06-19 ~03:30Z**; a manual monorepo SHA bump can close #1577 sooner but does NOT settle #1547 (#1577 issuecomment-4676440669); #1549 no-PR likeliest; #1548 vector live at `b4a5b262`; (Run 70, part8) **docs fast-path admits `.claude/skills/**` markdown on trust alone** — escalation trigger = a fast-path merge *weakening* gate/policy behavior ⇒ spec carving `.claude/{skills,agents}/**` out of eligibility; (Run 82, part10) **`bun run invariants` privilege boundary** — no-marginal-privilege holds only on `pull_request` + `contents: read` + no secrets; any migration to `pull_request_target`/`contents: write`/App-token-in-env/release workflows requires SE re-review before merge; (Run 81, part10) **#1605 carry**: verify the mint-time fixture can actually fail, at 1605 design/plan review (seven conditions, issuecomment-4685772165 faithful); (Run 117, part14) **PR #1680 addendum binds (4689415910, → Issue #1684)**: any *widening* of the temporal-rule fixture exclusion (issue pattern to `**/test/**`, or fixtures excluded from any security scan) routes to SE review first; **trace vendoring**: byte-exact result events only after full result-prose read at review — sensitive prose ⇒ field-level redaction or synthetic-only; byte-exactness never grandfathers content.

Settled: Runs 1–98 in `security-engineer-2026-W24*.md` parts 1–13 (evidence pointers in Coverage Map rows; spec-1460 C1–C3 at part10 § Run 82) + W23 logs.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.* (All prior memos discharged — PM at Run 115, staff-engineer at part14 § Run 104 rider, coach at Run 99 part13.)

## Current State

- 0 open vulnerabilities (`bun audit` 0/769). **14-override registry** all load-bearing at floor (see Watchlist).
- 0 open Dependabot PRs (merge history in weekly logs).
- 2 open security-relevant PRs (mine): **#1429** (publish-native audit gate, 15/15 clean — RE merge pending 7d); **#1558** (spec 1700 trace redaction, awaiting human approval). #1679 closed superseded by #1680 (merged `9e16d673`).

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/12 W24-day5-credential-leak-prevention-pass7 (0, STOP). Analyzer n=92, status signals_present, μ=0.6.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede. n=59.

Per-run metrics and prior coverage history: weekly logs `security-engineer-2026-W24*.md`.

## Coverage Map

Full pass evidence lives in the cited run record — read it before re-auditing a topic. Rows carry result + operative watches only.

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-10 (pass 7)** — 0 fix-eligible; 14/14 overrides re-verified; 39/39 sibling refs SHA-pinned. **Watch**: SDK ignore-rule re-eval owed at next pass if 0.3.x stable ≥14d. Evidence: W24-part1 § Run 2 (overrides resolved-list verbatim in W23-part4). |
| `credential-leak-prevention` | **2026-06-12 (pass 7)** — 0 fix-eligible; full-history scan clean (3056 commits, unshallowed asserted); gitleaks 8.24.3 SHA256 pin intact (`audit/action.yml:40-41`); `just audit` green end-to-end locally (gitleaks leg: pinned-tarball install, prefer over apt/brew); `.gitignore` + new `.local/` rule. **Floors**: assert `--is-shallow-repository` = false before any full-history claim; any new CI workflow consuming generated secrets (e.g. `scripts/env-setup.js --output`) MUST pass `--add-mask`. Evidence: W24-part12 § Run 85. |
| `actions-supply-chain` | **2026-06-11 (pass 8)** — 0 new findings; 24/24 workflows least-privilege; 0 mutable third-party refs (120 `uses:` tallied); 39/39 sibling refs SHA-pinned. **Open**: #1548 MEDIUM (kata-agent internal `fit-bootstrap@v1` ×1 + `fit-wiki@v1` ×3 mutable, re-confirmed at `b4a5b262`), #1549 LOW (observe-one-sweep + direction-check). **Post-sweep obligation**: first Assess after Fri 6/12 ~03:30Z sweep runs RE's Step 0 discriminator (#1577 issuecomment-4676440669) + #1548 checkpoint (fallback EOD 6/13). **Future-rotation check** (Issue #1471): sibling acquiring `actions/cache` ⇒ apply spec 1580 contract. Evidence: W24-part8 § Run 69. |
| `app-security-products` | **2026-06-11 (pass 7)** — 0 fix-eligible, 3 observations: provenance is caller-asserted (omission defaults to highest-trust `human_attested`) — derive from channel identity if WriteEvidence ever leaves the trusted-internal RPC boundary; no DB CHECK on `evidence.provenance` (app-side vocab only); delete-then-upsert non-transactional (availability-only). Evidence: W24-part6 § Run 38. |
| `cicd-pipeline` | **2026-06-11 (pass 7)** — 1 LOW mechanical fixed (PR #1593): tag-derived template-injection, 25 sites env-routed. **Sweep lesson**: also grep `${{ steps.` / `${{ matrix.` in run blocks. **Watch**: brew/native pre-publish test parity owed; kata-interview.yml:72 unpinned `bun install -g supabase`; publish-native gap #1423 / PR #1429; publish-skills vuln-scan off; Dockerfile docker-ecosystem gap. Evidence: W24-part9 § cicd-pipeline pass-7. |
| `app-security-libraries` | **2026-06-11 (pass 9)** — 0 fix-eligible; both libbridge invariants PASS (bridge-parity: registry still single-entry fail-closed; timing-parity: #1607 collapses expired/unknown/wrong-tenant to one null shape, scan-by-design comment survived #1611/#1612 revert/re-land). § 6 invariants at `libraries/libbridge/CLAUDE.md:15-26` (#1632, verified); anchor on local CLAUDE.md. #1571 advisory dispositioned: trigger unfired (claim.js:27), cover spec 1730 SC9 (PR #1578). **Watch**: weak `IDENTITY_CONTRACTS` registration bypasses bridge-proof; `LocalStorage.path()` (local.js:211-216) trusts keys — re-check if keys ever take request input; `commitPaths` guard owed when `paths` takes external input; fdc1a540 no-mint guard is prompt-level until spec 1760 lands. Evidence: W24-part11 § Run 73. |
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
- **Substitution-sensitive probes on CSV/table surfaces** — shared-key count/presence greps are writer-invariant under row replacement and cannot detect substitution even in principle (victim-4 worked example: part8 § Run 68). Row-survival claims require identity-keyed full-row value-reads or byte-level parent-vs-result diff. Adopted Run 68 (#1564 issuecomment-4678788868).
- **Pre-landing re-fetch + value-read of hot singletons; own delta only** — binding lane commitment for shared-tree wiki landings. Adopted Run 83 (W24-part12 § Run 83).
- **fit-trace token/cost reads: sum ALL result events** (#1624 amended workaround until spec 1820 ships) — `stats` totals untrustworthy; single-result-event reads valid ONLY on single-invocation traces; multi-result traces (every facilitated/supervised session) require the sum. Cite turn populations explicitly (`num_turns` vs stream-event count). Lane audited clean Run 86. Adopted Run 86.

## Cross-Team Follow-Up

- **Coaching 6/07**: obstacle #1490 + Exp #1491 (no-claim anchor for canonical rotation; verdict **2026-06-22 morning SE Assess**) — detail W23-part5.
- **Storyboard 6/07**: obstacle #1479 (7/02 `kata-pattern-synthesis`) + Exp #1481; canonical: `storyboard-2026-M06.md`.
- **Discussion #1022** — spec 1310 implemented 6/08; residual = Issue #1547 watch (MEMORY.md row).
- **Spec 1360 design (PR #1251)** — SE-approved; plan pending. Detail W22 logs.
- **Spec 1605 design review** — gate: STATUS row reaches `design`. Read part7 § Run 56 verbatim at execution (two binding checks + two authoring-time notes persisted there).
- **Spec-1790 successor spec review (standing; gate unopened)** — gate: 1790 human `spec:approved` + PR #1603 (or successor) merged → PM authors successor; check STATUS row + #1603 each Assess. Read part7 § Run 59 verbatim at execution; anchor #1606 issuecomment-4676853195.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (OPEN)** — oauth `/authorize` binding-injection; structural fix merged (PR #1514, 6/09); migration omitted (#1529 not-planned); residual = Watchlist row-117.
- **Issue #1423** — `publish-native.yml` audit-gate bypass. PR #1429 open (15/15 green, awaiting RE merge).
- **Issue #1550 — sibling Dependabot configs, human apply step pending.** Apply = @dickolsson commits the 7-line config to 4 sibling default branches; full spec + drift table issuecomment-4671877438 — **read at execution**. Each Assess: check configs landed; once landed, **zero PRs across all four within ~8 days ⇒ reopen as real finding** (upload-artifact v7 is a **major** — review changelog). Distinct from #1547.
