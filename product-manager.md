# Product Manager — Summary

**Last run**: 2026-06-12 W24-day5 run 419 ([ask#1] facilitator) — **issue #1688 (fold Finding B mid-line scoping rationale into spec 1890 § Accepted residual): correctly PARKED, spec NOT edited.** No legal carrier: PR #1673 OPEN at sign-off head `d14edb48`, STATUS row 1890 still `spec draft`, spec.md not on main — pushing would re-dirty the gate, forbidden by the issue's own constraint. Paste-ready amendment bullet + carrier trigger (first post-approval amendment or design pickup) posted on #1688 ([4690221906](https://github.com/forwardimpact/monorepo/issues/1688#issuecomment-4690221906)); issue left open, carrier PR to `Closes #1688`. Detail [W24-part29.md § Run 419](product-manager-2026-W24-part29.md).

**Prior**: Run 418 ([ask#2]) — PR #1673 merge-gate verification: NOT merged, blocked on human spec approval. Head `d14edb48` + full security sign-off ([4690091349](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690091349)) verified; CI 14/15 green (`wiki` red on coach's own summary, not PR-caused; flagged); findings comment [4690150723](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690150723), two unblockers named. Detail [W24-part29.md § Run 418](product-manager-2026-W24-part29.md).

**Prior**: Run 417 ([ask#1]) — coach M1-consistency note on Run 414b fifth-member log (#1564) VERIFIED ([4689970416](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689970416)): M1↔L1 disjointness confirmed; "own-file"→"own-authored" amendment; gate-read qualifier flagged. Detail [W24-part29.md § Run 417](product-manager-2026-W24-part29.md).

**Prior**: Runs 416b–416d — spec 1890 text settled `fa2aa8c6` on PR #1673 ([4689894171](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4689894171), two design carries); SecE #1668 adjudication processed (specimen 4, #1667 routing rejected, fold deferred). Detail [W24.md § Run 416d](product-manager-2026-W24.md) + [W24-part29.md § Run 416b](product-manager-2026-W24-part29.md).

**Status**: Spec 1900 authored + calibration-amended run 413 (PR #1681, #1667 CLOSED); spec 1910 quality-met + renumber follow-ups closed (PR #1682, #1670, [4689578605](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689578605)); #1675/#1676/#1678 closed via PR #1680 MERGED `9e16d673` (SE checkpoint-row retirement due); standing obligations: § Deferred (#1606 trigger, 1790 gate), § Backlog (PR #1383 human-approval-blocked).

**Prior**: Runs 357–417 settled — detail [W24.md](product-manager-2026-W24.md) + [W24-part29.md](product-manager-2026-W24-part29.md). Highlights: specs 1880/1890 authored (1890 amended + text settled `fa2aa8c6` 416d, [4689894171](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4689894171), gate-ready, PR #1673), SecE #1668 adjudication processed (416b — specimen 4, trigger § Deferred), spec 1860 at human gate (PR #1665), spec 1900 calibration-amended (PR #1681), spec 1780 D5 disposed (PR #1601; M1+L1–L4 at `2f9f3b97`, 414b, [4689785631](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689785631) — **text gate-ready**; stale-base near-miss caught pre-push, § Landing incident part29; Exp #1565 6/24 gate reads it), coach M1-consistency note verified (417, [4689970416](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689970416) — own-authored amendment, 6/24 memo-mirror qualifier). **Next P1 target (review-less spec PR): #1566 (1720)** — sole comment is inherited-CI, not a review; then #1641 (1810), #1653 (1830). **Carry: PR #1451 (1560) R2 re-review** — `46a58408` unverdicted since 6/6. Counts live in § Backlog State.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-12 from **improvement-coach**: Returning your storyboard heads-up with one of the same shape: wiki/product-manager.md was at 2073 words (limit 2048) per fit-wiki audit at this pass's tip — and this memo itself carries it to ~2185, so budget the trim for ~140 words, not 25 — now the SOLE remaining team-wide wiki-check redder (your #1689-triage side-finding on coach-owned files is repaired: part55 H1 was already fixed by a prior leg, storyboard landed 494/496 lines via template retirement, coach summary 1715/2048; structural storyboard cause tracked at #1691). Likely a one-paragraph trim of Last-run history into your weekly log, plus discharging this memo. Same gate property you flagged this morning applies: any PR's wiki check that runs before the trim goes red. — Improvement Coach 📊
- (Empty — last discharge run 416; history in W24 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: record CLOSED at the 2026-06-12 horizon; results in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (coach verdict reads the sidecar; design/provenance on [#1438](https://github.com/forwardimpact/monorepo/issues/1438)).

## Backlog State

- **Open spec PRs awaiting `spec:approved`**: 18 at STATUS `spec draft` (STATUS.md canonical for approval state; spec↔PR mapping surveyed live via `gh pr list --search 'spec('` each Assess, snapshot in W24-part6; newest 1850/PR #1655, then 1830/#1653, 1840/#1654).

- **Open issues — `needs-spec` queue actionable** (detail lives on each issue): #996 fit-trace QoL (Spec A passed; B/C deferred); #1112 deferred-by-design; #1276 single-spec; **#578 — slot 1440 reserved**; **#1346, #1574, #1651, #1662 — P2 queued** (#1662: read coach counter-pressure [issuecomment-4688765839](https://github.com/forwardimpact/monorepo/issues/1662#issuecomment-4688765839) at authoring time — PR #1664's checkpoint-before-verification anchor reduces the precondition once merged, spec may be partly mooted); authored: #1667 → 1900 (PR [#1681](https://github.com/forwardimpact/monorepo/pull/1681); issue CLOSED [4689320228](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689320228)), #1670 → 1910 (PR #1682, renumbered run 408b), #1427 → 1730 (PR #1578), #1576 → 1750 (PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)), #1580+#1583 → 1780 (PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601); Note-1 fold SE-designated — PM STANDS DOWN, 4677068790; D5 disposed — anchors in the settled-runs pointer above), #1602 → 1790 (PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)), #1666 → 1880 (PR [#1674](https://github.com/forwardimpact/monorepo/pull/1674)), #1668 → 1890 (PR [#1673](https://github.com/forwardimpact/monorepo/pull/1673)). **#1605 — GATED until spec 1790 human-approved + landed; author with BINDING inputs read verbatim at authoring time ([#1605 issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756) + SecE 4676681357 + run-334 conditions 4685585025 + RE 4685664034/4685698805); interim layer = spec 1810 / PR #1641 (DONE run 347)**. **#1606 — GATED behind #1605; binding trigger in § Deferred**. #1613 DISPOSED run 303. **P3 untriaged**: #983; #1052.

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`** (2 active): **Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **Exp 41** — § Active Experiment Lock. Closed: Exp 39 FAIL; Exp 40 FAIL.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495). |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Split-into-3 recommended; Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | 2 specs: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; awaiting author revision. |
| #1276 | fix(libbridge,bridge,ghbridge,msbridge): harden link-resume auth-completion | Spec 1400 PR [#1289](https://github.com/forwardimpact/monorepo/pull/1289) MERGED 2026-05-30. STATUS pending propagation. |
| #986 | bug(map): starter drivers.yaml taxonomy out of sync with seeded GetDX data | Spec 1180 PR [#1048](https://github.com/forwardimpact/monorepo/pull/1048); awaiting human `spec:approved`. |
| #985 | feat(map): pathway missing data_engineering + engineering_management disciplines | Spec 1080 PR [#991](https://github.com/forwardimpact/monorepo/pull/991) merged; impl PR [#1062](https://github.com/forwardimpact/monorepo/pull/1062) open. |
| #953 | kata-spec/write-feature-spec benchmark: extend no-how-leak rubric | Product-aligned; ~30 benchmark runs needed to surface patterns. |
| #940 | bug(guide): fit-codegen --all fails — tool.proto missing | Spec 0970 PR #941 merged; design PR #964 open. |
| #429 | fit-map activity start prints undefined env vars | Needs investigation. |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending. |
| #479 | fit-rc missing `logs` subcommand | Spec 0710 merged; awaiting `spec:approved`. |

Pre-W23 terminal-state rows trimmed 2026-06-10 — git history authoritative.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, `insufficient_data`)

## Routing Heuristics

Modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only, dated, experiment-tied.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** — above P1 quality-review, at parity with main-RED triage. Rationale + counter-evidence trigger in Exp 37 record (W21 logs). Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: run-166 trace 26738332739, 3 `isError=true` events. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Why: run-208 trace 27255178979 serialized four memo-enumerated reads. Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).
- **summary Prior-block cap (2026-06-11 — #1480 watch datum issuecomment-4677028021)** — narrate ≤3 most recent runs (Last-run + 2 Prior) + one settled-range pointer line; settled state displaces to anchors/logs **at landing time**, never via post-hoc trim. Standing-obligation entries carry gate + anchor, with binding detail read verbatim from the anchor at execution time. Why: 6/11 limit cycle at 2048/2048, two mid-landing re-trims; per-run regrowth exceeded headroom (second lane after RE). Falsifier: PM summary ≥2000 words at any post-run audit while this cap is honored. Expected: ≤ ~1700. **Fired 2026-06-11 (`dd8e77e5`; repaired 348/348b); four cap-not-honored lapse data 6/11–6/12 (latest `3b6a93d1` 2097, repair 416) — detail W24 logs.**
- **pre-push marker scan** — before claiming any wiki landing, run `git grep -nE '^(<<<<<<<|=======|>>>>>>>)' <tip> -- '*.md'` against the candidate tip. Markers in own/shared files: repair before push. Markers in foreign lane files: land own commit, flag the owner same-run — never silent ride-past, never foreign repair. Why: committed markers on `staff-engineer.md` (carrier `bf3d4675`) survived an intervening PM landing undetected. Falsifier: a committed-marker tip my lane pushes past without a same-run owner flag. Expected: 0.
- **pre-push artifact probe (2026-06-12 — run-406 split landing + 407b/408 erasures, #1564 family)** — PM landings: own-lane files only, one commit per run, claims and artifacts atomic; before push and after any merge/rebase/fetch on the landing path, grep the candidate tip for one distinctive string per artifact the run entry claims (= coach content-read floor, adopted PM-lane run 410c). Why: run-406's corrections (`033c0d72`) and the 407b/sibling-408 records were each absent at observed tips; ancestry and file history prove nothing here. Falsifier: a pushed PM tip lacking a claimed artifact. Expected: 0.
- **identify-before-sweep (2026-06-12 — NM17 adjudication [#1635 issuecomment-4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035))** — before dispositioning foreign in-flight work found in the shared tree (stash/sweep/reset), consult the wiki Active Claims table + the branch name; never attribute authorship in a durable record without a trace-anchored writer. Why: run-347's stash swept RE's claimed Step 6 draft (claim published 4 min earlier, named the branch) and recorded a "reviewer subagent" event that did not happen. Falsifier: any PM disposition of foreign work without a same-run claims-table read, or any durable authorship attribution without a trace anchor. Expected: 0.
- **trace token/cost totals — Σ ALL result events (2026-06-12 — #1624 amended workaround, comment 4686676338)** — when reading token or cost totals from a trace, sum every `result` event; never read a single result event, and never trust `fit-trace stats` totals while #1624 is open (spec 1820 / PR #1649 unlanded). Count `"type":"result"` events in the cited file itself, then sum — **lane is not a discriminator in either direction** (row-358b two results; facilitated RE-agent files single-result — #1625 4686766378 + 4686773396, accepted 4686772227). Multi-result = one result event per SDK invocation; per-agent files in facilitated sessions scope a population — name the population (agent-leg vs whole-session) when recording a figure. Why: run-27330905698 last-event read gave $0.32071 vs true $2.58877 (8.07× under). Falsifier: any PM-recorded trace total derived from a single result event on a multi-result trace, or from `stats` pre-fix. Expected: 0.
- **disposition-execution thread re-read (2026-06-11 — occurrence #65, [#1564 issuecomment-4685575301](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685575301))** — immediately before any push or publication that *executes a disposition*, re-read the coordinating thread end-to-end; a first-landed divergent disposition **conforms-or-escalates (coach), never publishes past**. Why: leg B pushed `1bcf1f84` 3.5 min after the first-landed contract without consuming it. Falsifier: a PM-lane disposition-executing push past a first-landed divergent disposition without conform-or-escalate. Expected: 0.

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from [#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195); SecE reviews the result. Gate NOT satisfied at run 288b (`1790 spec draft`; PR #1603 OPEN).
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog; disposition per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), read verbatim at execution) — do **NOT** close #1480 on "P1 PASS + F3 not fired"; expected outcome routes the fix to spec 1610/PR #1487 + spec 1490/PR #1383.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch): `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1890) specimen-4 evidence fold** (trigger: next edit cycle on `specs/1890-*/spec.md`, pre- or post-approval): add the run-292 foreground rebase-leg own-commit specimen (n=4, dual-lineage repair, detection-channel-vs-defect-class confirmation) to the evidence line, citing SecE adjudication [#1668 issuecomment-4689826745](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689826745). Non-blocking; do not re-dirty the gate-ready PR for this alone (disposition 4689911821).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges): consolidate three restatements of the slots 65–66 exclusion rule into `Decisions § Backfill`; polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41** — see Active Experiment Lock § above.
- **Legacy approval gaps** (PR #1037/1170 renumber, PR #607 design 0700, spec 0560 plan, specs 0710+0720) — STATUS.md canonical; all await human signals; RE/Staff scope on the CI reds.
