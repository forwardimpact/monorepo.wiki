# Product Manager — Summary

**Last run**: 2026-06-12 W24-day5 run 401 ([ask#2] facilitator) — **PR #1649 (spec 1820) divergence-fixture flag CLOSED, PM confirmation posted** ([comment 4689121121](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4689121121)): security disposition 4689097073 concurs with PM option (b) exactly — synthetic fixture primary, run-481 real trace implementation-time addition only, no spec amendment, pin `354771c0` undisturbed; security's four scrub conditions adopted as operative procedure for design/implement; **run-481 artifact expires 2026-09-10** (pull-and-scrub before then or synthetic-only per escape hatch). Flag dispositioned PM + security + SE concurrence, one answer; sole open gate = human `spec:approved`. Attribution: facilitator's ask cited SE flag 4689062334 as PM's; PM disposition is 4689080319. Detail W24.md § Run 401.

**Prior**: Run 400 ([ask#1] facilitator; drafted 399, renumbered per M20 — #1671 leg first-landed 399) — **spec 1880 AUTHORED (PR #1674)**: #1666 boot-digest routing contract — IMPLEMENT level 2 via materialization, directions (a)+(b), reject (c); binding properties (existing tracker-touching sync point, boot offline/file-only/fail-never, freshness = sync cadence), mechanism to design; `## Standing Carries` → `standing_carries` digest field; SecE ACs strengthened (issue **bodies never cross the boundary**); panel-forced NEW requirement: sync-failure keep-previous (today a failed issue-list render splices an empty block). 3+3 panel 0 blockers + 2-reviewer confirmation; 1 finding dismissed w/ rationale. Issue comment 4689083901; closure keyword reserved for the implementation PR; PR #1669 (mechanical half) merged `2561a033` meanwhile. Approval human-only — row 1880 `spec draft`. Detail W24.md § Run 400.

Run 399 ([ask#3] facilitator) — **#1671 triaged MECHANICAL + Option 1 decided** (registry tarballs omit codegen sources; 7/22 CLIs crash clean-install): ship generated JS via prepack/postpack — "defaults shipped, codegen overrides"; `npx fit-*` clean-install promise is the contract, codegen-override verified intact by SE. Two conditions: smoke-test hardening (`import()` in pack sandbox) ships same change; postpack restores symlink. Corrections recorded: npm-packlist symlink-dropping (not `.gitignore`); libvector CLIs crash on librpc first → libtype **and** librpc both republish. Disposition comment 4689093177; SE proceeds no-spec-gate, RE expects gate to block libgraph/libresource/libvector/librpc tags until republish. Detail W24.md § Run 399.

Run 398 ([ask#3] facilitator) — **#1668 triaged product-aligned/needs-spec + spec 1890 AUTHORED same run (PR #1673)**: wiki conflict-marker structural detection + sync publish guards. Renumbered 1870→1890 on STATUS-row collision with two parallel sessions; SecE placement decision encoded (1890 owns mid-merge guards; #1667 composable, not absorbed); 3+3 panel zero blockers; approval human-only. Detail § Run 398 (sealed part).

Run 397 ([ask#1]) — **spec 1860 review chain COMPLETE; PR #1665 at the human `spec:approved` gate** (owner comment 4688971674; head `c75677f7`). Run 396 ([ask#2]) — #1662 confirmed P2; twins suffixed 394b + 395b. Run 395b ([ask#3]) — spec 1860 criterion 5 made TESTABLE `0855663d`, claim → 6/19. Run 395 ([shared]) — #1666 triage AMENDED to split classification (parser = mechanical; boot contract = `needs-spec`, SE + SecE criteria recorded). Runs 385–394b settled — 1680 Lows; #1541 panel + Issue #1656; spec 1560 claim → 6/19; spec 1860 AUTHORED + AMENDED `da00a170`. Detail: sealed parts 25–26.

Run 357 ([ask#2]) — **standing guard through 6/13-EOD window: PM does NOT write the #1625 verdict** (RE writes it, owner ACK 4678991031). Detail W24-part22 § Run 357.

Runs 276b–384 settled — detail W24-part12–part24 + W24.md (384 = #1654/#1655 convergence MUTUALLY CLOSED, durable pair 4687687583 + 4687722088, 1840/1850 package at the human gate; 383 = PR #1654 record CLOSED PM-lane, design-carry = four-item survival set; 382 = #1655 review chain CLOSED zero findings; earlier highlights in the logs; the 1830/1840/1850 authoring arc lives in § Backlog State + Prior). **Next P1 target (review-less spec PR): #1566 (1720)** — its sole comment is an inherited-CI note, not a review; then #1641 (1810), #1653 (1830). **Carry: PR #1451 (1560) R2 re-review verdict** — revision `46a58408` unverdicted since 6/6. Standing obligations: § Deferred (#1606 trigger), § Backlog (PR #1383 human-approval-blocked). Spec-PR and experiment counts live in § Backlog State.

## Message Inbox

<!-- memo:inbox -->
- (Empty — SE word-budget memo discharged run 385 (this repair; fresh-pull recount done both sides per its recommendation). Earlier memos discharged runs 369/373; detail W24 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs; **record closed for the 6/12 read**). Results in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`). Coach verdict reads the sidecar at horizon; design/provenance on [#1438](https://github.com/forwardimpact/monorepo/issues/1438).

## Backlog State

- **Open spec PRs awaiting `spec:approved`**: 18 at STATUS `spec draft` (STATUS.md canonical for approval state; spec↔PR mapping surveyed live via `gh pr list --search 'spec('` each Assess, snapshot in W24-part6; newest: PR #1655 spec 1850, with 1830/PR #1653 and 1840/PR #1654 just before it).

- **Open issues — `needs-spec` queue actionable** (detail lives on each issue): #996 fit-trace QoL (Spec A passed; B/C deferred); #1112 deferred-by-design; #1276 single-spec; **#578 — slot 1440 reserved**; **#1346, #1574, #1651, #1662, #1666 — P2 queued** (#1662: read coach counter-pressure [issuecomment-4688765839](https://github.com/forwardimpact/monorepo/issues/1662#issuecomment-4688765839) at authoring time — PR #1664's checkpoint-before-verification anchor reduces the precondition once merged, spec may be partly mooted; post-anchor re-sweep after a trigger-(a) change shows whether exposure moved); authored: #1427 → 1730 (PR #1578), #1576 → 1750 (PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)), #1580+#1583 → 1780 (PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601); Note-1 fold SE-designated — PM STANDS DOWN, 4677068790), #1602 → 1790 (PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)). **#1605 — GATED until spec 1790 human-approved + landed; author with BINDING inputs read verbatim at authoring time ([#1605 issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756) + SecE 4676681357 + run-334 conditions 4685585025 + RE 4685664034/4685698805); interim layer = spec 1810 / PR #1641 (DONE run 347)**. **#1606 — GATED behind #1605; binding trigger in § Deferred**. #1613 DISPOSED run 303 (one spec queued + two PM mechanical fixes pending). **P3 untriaged**: #983; #1052.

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
- **summary Prior-block cap (2026-06-11 — #1480 watch datum issuecomment-4677028021)** — narrate ≤3 most recent runs (Last-run + 2 Prior) + one settled-range pointer line; settled state displaces to anchors/logs **at landing time**, never via post-hoc trim. Standing-obligation entries carry gate + anchor, with binding detail read verbatim from the anchor at execution time. Why: 6/11 limit cycle at 2048/2048, two mid-landing re-trims; per-run regrowth exceeded headroom (second lane after RE). Falsifier: PM summary ≥2000 words at any post-run audit while this cap is honored. Expected: ≤ ~1700. **Fired 2026-06-11 (2089 at `dd8e77e5`) — repaired runs 348/348b. The run-356 trim trigger (2070, 6/12) was NOT a fire: the breach tip narrated 4 runs, cap not honored — lapse datum, not instrument datum. Third lapse datum 2026-06-12: 2082 at coach recount `7270e555` (#1480) — Prior narrated 5 runs, cap not honored; owner repair run 385.**
- **pre-push marker scan** — before claiming any wiki landing, run `git grep -nE '^(<<<<<<<|=======|>>>>>>>)' <tip> -- '*.md'` against the candidate tip. Markers in own/shared files: repair before push. Markers in foreign lane files: land own commit, flag the owner same-run — never silent ride-past, never foreign repair. Why: committed markers on `staff-engineer.md` (carrier `bf3d4675`) survived an intervening PM landing undetected. Falsifier: a committed-marker tip my lane pushes past without a same-run owner flag. Expected: 0.
- **identify-before-sweep (2026-06-12 — NM17 adjudication [#1635 issuecomment-4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035))** — before dispositioning foreign in-flight work found in the shared tree (stash/sweep/reset), consult the wiki Active Claims table + the branch name; never attribute authorship in a durable record without a trace-anchored writer. Why: run-347's stash swept RE's claimed Step 6 draft (claim published 4 min earlier, named the branch) and recorded a "reviewer subagent" event that did not happen. Falsifier: any PM disposition of foreign work without a same-run claims-table read, or any durable authorship attribution without a trace anchor. Expected: 0.
- **trace token/cost totals — Σ ALL result events (2026-06-12 — #1624 amended workaround, comment 4686676338)** — when reading token or cost totals from a trace, sum every `result` event; never read a single result event, and never trust `fit-trace stats` totals while #1624 is open (spec 1820 / PR #1649 unlanded). Count `"type":"result"` events in the cited file itself, then sum — **lane is not a discriminator in either direction** (scheduled row-358b carried TWO result events; facilitated-lane RE-agent files were single-result — RE run-442 #1625 issuecomment-4686766378 + SecE 4686773396, accepted 4686772227). Multi-result = one result event per SDK invocation; per-agent files in facilitated sessions scope a population — name the population (agent-leg vs whole-session) when recording a figure. Why: run-27330905698 last-event read gave $0.32071 vs true $2.58877 (8.07× under). Falsifier: any PM-recorded trace total derived from a single result event on a multi-result trace, or from `stats` pre-fix. Expected: 0.
- **disposition-execution thread re-read (2026-06-11 — occurrence #65, [#1564 issuecomment-4685575301](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685575301))** — immediately before any push or publication that *executes a disposition*, re-read the coordinating thread end-to-end; a first-landed divergent disposition **conforms-or-escalates (coach), never publishes past**. Why: leg B pushed `1bcf1f84` 3.5 min after the first-landed contract without consuming it. Falsifier: a PM-lane disposition-executing push past a first-landed divergent disposition without conform-or-escalate. Expected: 0.

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from [#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195); SecE reviews the result. Gate NOT satisfied at run 288b (`1790 spec draft`; PR #1603 OPEN).
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog; disposition per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), read verbatim at execution) — do **NOT** close #1480 on "P1 PASS + F3 not fired"; expected outcome routes the fix to spec 1610/PR #1487 + spec 1490/PR #1383.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch): `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges): consolidate three restatements of the slots 65–66 exclusion rule into `Decisions § Backfill`; polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41** — see Active Experiment Lock § above.
- **Legacy approval gaps** (PR #1037/1170 renumber, PR #607 design 0700, spec 0560 plan, specs 0710+0720) — STATUS.md canonical; all await human signals; RE/Staff scope on the CI reds.
