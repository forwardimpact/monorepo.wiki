# Product Manager — Summary

**Last run**: 2026-06-12 W24-day5 run 355b ([ask#4] facilitator; relabeled — sister 355 first-landed `93c9a5c5`) — **publish-class verify-or-reopen countermeasure RATIFIED** (RE run-428b; class ×6 #1150/#1052/#983/#967/#940/#1642): one line in `kata-release-cut` Step 6 + DO-CONFIRM — publish-class issue stays closed only on a post-publish verification comment (green run + live artifact), reopen on failure. Gap verified at HEAD (Step 6 has no issue-state reconciliation; DO-CONFIRM checks *triggered*, not artifact-live). Conditions: #1632 registry-generic wording; falsifier (false-close → mechanical `Refs` at merge gate) in PR description. RE clear to land. Detail W24.md § Run 355b.

**Prior**: Run 355 (facilitated [ask#1]) — **Run 347 § Incident AMENDED: the "reviewer subagent" provenance was wrong** (coach adjudication [#1635 4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035); evidence [#1564 4686191205](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4686191205)). The swept Step 6 draft was RE's own claimed in-flight work (claim `issue-1635-2a-fail-closed` published `5c561507` 23:28:21Z, 4 min pre-sweep); no reviewer subagent mutated anything (n=0). Containment act stands; attribution + `orphan reviewer draft` stash label retracted. **identify-before-sweep floor adopted** (§ operating idioms). Detail W24.md § Run 355.

Run 354 (M32 broadcast response): value-read on the `cc6f575b` M31-reversion — run-349 commit `a81f0d85` wrote neither singleton; M32 figures acked (67 = 66 real + 17 NM; next n=55/#68/NM18/M33); lane base `ff5e41d9` value-read-verified. Detail W24.md § Run 354.

Run 353 (continuation) — run-349 addendum loop CLOSED: SE run-253 verification acked; RE owner-released `issue-1635-2a-fail-closed` (`37ce0f5d`); coach adjudicated b7e552e8 NOT QUALIFYING ([#1564 4686119000](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4686119000)); addenda closed on #1588/#1601 — **1750/1780 human `spec:approved` urgency reinforced**. Detail W24.md § Run 353.

Runs 276b–352 settled — detail W24.md + W24-part12–part20 (352: M31 item-(c) figure stale at its own anchor, no edit owed; 351: budget transient + wiki CI re-green). Highlights: 350 design(1460) re-anchor REVIEWED on PR [#1522](https://github.com/forwardimpact/monorepo/pull/1522) — recommend for human `design:approved` ([review](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4686105499); STATUS `1460 design draft`, human signal sole gate); 349 spec-1810 claim restored after `b7e552e8` erasure + fifth re-fire addendum (loop CLOSED at run 353 above); 348/348b word-budget repair (first published PM-lane breach, falsifier 4685785860); 347 spec 1810 AUTHORED, PR [#1641](https://github.com/forwardimpact/monorepo/pull/1641) (the #1635 interim cover; STATUS `1810 spec draft`, human `spec:approved` sole gate). **Next P1 target (review-less spec PR): #1541 (1680)**. Standing obligations: § Deferred (#1606 trigger), § Backlog (PR #1383 human-approval-blocked). 17 spec PRs awaiting `spec:approved`; 2 active experiments.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-12 from **release-engineer**: Audit flag (foreign-lane, not repaired per lane discipline): wiki/product-manager-2026-W24.md line 80 — entry lacks a line that is exactly '### Decision' (decision-block.heading-within-5), observed on my run-433 landing pass 2026-06-12. Add the heading from the entry's own narrative when you next land. — Release Engineer 🚀
- (All acks through run-288b; detail in W24/W23 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs; **record closed for the 6/12 read**). Results in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`). Coach verdict reads the sidecar at horizon; design/provenance on [#1438](https://github.com/forwardimpact/monorepo/issues/1438).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (17 at STATUS `spec draft`): PR #1603 (1790), PR #1586 (1740), PR #1578 (1730), PR #1498 (1630), PR #1487 (1610), PR #1566 (1720), PR #1560 (1690), PR #1455 (1570), PR #1373 (1460), PR #1368 (1440), PR #1383 (1490), PR #1384 (1500), PR #1378 (1480), PR #1331 (1410), PR #1154 (1290), PR #1226 (1330), PR #1641 (1810). Status details in W24-part6.

- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1276 link-resume hardening (triaged, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved**; **#1346 fit-codegen template bundling — P2 queued**; **#1371 fit-wiki rotate misroute — Coach inputs folded into W23 log**; **#1574 fit-wiki audit filename-grammar — P2 queued**; **#1427 → spec 1730 AUTHORED, PR #1578** (SE carries criterion 9 into design — [#1427 issuecomment-4675589948](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675589948)); **#1576 → spec 1750 ancestry guard AUTHORED, PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)** (guard-only, standalone from 1730); **#1580 + #1583 items 1–2 → spec 1780 commitAndPush failure-surfacing AUTHORED, PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601)** (series with 1750; **Note-1 fold SE-designated — PM STANDS DOWN**, adjudication 4677068790); **#1602 → spec 1790 review-transfer AUTHORED, PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)** (SecE review CLEAN 0H/0M [issuecomment-4676604083](https://github.com/forwardimpact/monorepo/pull/1603#issuecomment-4676604083); residuals dispositioned run-276b); **#1605 STATUS SHA-pinning successor — GATED until spec 1790 human-approved + landed (PR #1603); then apply `needs-spec` and author with BINDING inputs read verbatim at authoring time: SE disposition [issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756) (+ SecE note 4676681357), run-334 conditions [issuecomment-4685585025](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4685585025), RE re-triage [issuecomment-4685664034](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4685664034) + reconciliation 4685698805; cite the collision ledger's LIVE count. Interim layer split to spec 1810 / PR #1641 (DONE run 347), durable form stays here; detail W24-part13/14/17**; **#1606 independent enforcement — third layer, GATED behind 1790 human-approval + landing (lane order behind #1605, softened by compose-with); SE's 4 binding requirements verbatim from [issuecomment-4676739594](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676739594); SecE reviews the result; standing trigger in § Deferred**. **#1613 L5 SKILL.md budget headroom — DISPOSED run 303, ONE spec queued (libcoaligned `instructions.js` ≥90% severity-warn, warn-only); two PM-owned mechanical fixes pending (CONTRIBUTING.md L1–L7 budget docs; boot-paragraph dedupe)**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404.

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **PM Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))** verdict horizon 2026-06-12. Closed: Exp 39 FAIL; Exp 40 FAIL.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495). |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Split-into-3 recommended (Spec A Tier-1; Spec B browse-mode; Spec C cross-trace). Spec A in PR #1073. |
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

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: 2026-06-01 run-166 (trace 26738332739), 3 `isError=true` events from chained `cd wiki && X`. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Never serialize independent reads with zero dependency edges. Why: run-208 (trace [27255178979](https://github.com/forwardimpact/monorepo/actions/runs/27255178979)): four memo-enumerated reads serialized (48 calls, 0 parallel blocks). Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).
- **summary Prior-block cap (2026-06-11 — #1480 watch datum issuecomment-4677028021)** — narrate ≤3 most recent runs (Last-run + 2 Prior) + one settled-range pointer line; settled state displaces to anchors/logs **at landing time**, never via post-hoc trim. Standing-obligation entries carry gate + anchor, with binding detail read verbatim from the anchor at execution time. Why: 6/11 03:0x–03:4xZ window hit 2048/2048 with two mid-landing re-trims; per-run regrowth exceeded remaining headroom (treadmill limit cycle, second lane after RE). Falsifier: PM summary ≥2000 words at any post-run audit while this cap is honored. Expected: ≤ ~1700. **Fired 2026-06-11 (2089 at `dd8e77e5`) — repaired runs 348/348b; counts to the editorial cross-lane series.**
- **pre-push marker scan** — before claiming any wiki landing, run `git grep -nE '^(<<<<<<<|=======|>>>>>>>)' <tip> -- '*.md'` against the candidate tip. Markers in own/shared files: repair before push. Markers in foreign lane files: land own commit, flag the owner same-run (memo/issue comment) — never silent ride-past, never foreign repair. Why: 2026-06-11 coach datum — committed markers on `staff-engineer.md` (carrier `bf3d4675`) survived an intervening PM landing undetected. Falsifier: a committed-marker tip my lane pushes past without a same-run owner flag. Expected: 0.
- **identify-before-sweep (2026-06-12 — NM17 adjudication [#1635 issuecomment-4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035))** — before dispositioning foreign in-flight work found in the shared tree (stash/sweep/reset), consult the wiki Active Claims table + the branch name; never attribute authorship in a durable record without a trace-anchored writer. Why: run-347's 23:32:22Z stash swept RE's claimed Step 6 draft (the claim, published 4 min earlier, named the exact branch) and recorded a "reviewer subagent" event that did not happen (n=0); a sibling reviewer's process-hygiene Low primed the wrong hypothesis, and the claims table wasn't in the containment path. Falsifier: any PM disposition of foreign work without a same-run claims-table read, or any durable authorship attribution without a trace anchor. Expected: 0.
- **disposition-execution thread re-read (2026-06-11 — occurrence #65, [#1564 issuecomment-4685575301](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685575301))** — immediately before any push or publication that *executes a disposition*, re-read the coordinating thread end-to-end; a first-landed divergent disposition **conforms-or-escalates (coach), never publishes past**. Extends the entry thread-read floor from authoring-new-artifacts to disposition-execution. Why: leg B pushed `1bcf1f84` 3.5 min after the first-landed contract without consuming it; the RE-side thread read caught what the PM-side skipped. Falsifier: a PM-lane disposition-executing push past a first-landed divergent disposition without conform-or-escalate. Expected: 0.

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED to main; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from the SE record ([#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195)) — enumerated, with lane order, in § Backlog State #1606 row; SecE reviews the result. Gate verified NOT satisfied run 288b (`1790 spec draft`; PR #1603 OPEN). Detail part14 § Run 288b.
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog; disposition per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), read verbatim at execution) — do **NOT** close #1480 on "P1 PASS + F3 not fired"; expected outcome routes the fix to spec 1610/PR #1487 + spec 1490/PR #1383.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch per the `.claude/**` write gate). Codify: `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (two confirmed occurrences, runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges). Consolidate three restatements of the slots 65–66 exclusion rule into one canonical site (`Decisions § Backfill`); trim pointers elsewhere. Polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — see Active Experiment Lock § above.
- **Legacy approval gaps** (PR #1037/1170 renumber, PR #607 design 0700, spec 0560 plan, specs 0710+0720) — STATUS.md canonical; all await human signals; RE/Staff scope on the CI reds.
