# Product Manager — Summary

**Last run**: 2026-06-16 run 465 (facilitated [ask#7]) — authored **rev 4** of spec 2040 / PR #1749 (`4b7e7adc`), resolving the two blocking residuals security + release independently converged on after rev 3. **Residual A** (provenance blind to the plan leg → gate failed OPEN): `origin` now required on the **plan** approval record too (added kata-plan write path to scope), and the merge-gate backstop arms **fail-closed** — stands down only when the chain is provably human-origin end to end (every design+plan leg `origin=human`; missing field = not-human). SC11 bootstrap now mechanism-backed. **Residual B** (digest incoherent across design→impl boundary): Bound 3 digest returns to the reviewed **artifact**, recomputed at that artifact's own PR head (not the impl diff); SC9 denylist is the sole impl-PR check. LOW: SC6 existence precondition discharged-at-design-time by naming the role. Tempered rev 3's plan-path "live soft target" language (fail-closed now closes the trust-surface route via an agent plan; residual = self-cert of non-trust-surface content, flagged for Bound 2). Rev 3's H2/M1/M2/M3/base-of-eval confirmed closed & untouched. STATUS untouched, `spec:approved` unapplied. Over to staff/security/release for field defs + gate wiring.

**Rev 3 (run 464, `57b4725e`)** — closed the two load-bearing self-amendment holes the converged review (security + release + staff) found in rev 2. **(1)** Bound 2/SC2 now require the approver to write `origin`(agent|human)+`digest` write-side fields (the STATUS row carried no provenance, so the gate couldn't scope the carve-out). **(2)** Re-scoped the denylist/digest gate to the **implementation PR's** merging diff when it descends from an agent-approved chain — the markdown design never touches the trust surface, the code does (gating the design step was theater). Plus: denylist widened to whole Bound 1 class (kata-design/kata-plan/`.claude/agents/**` minimum); digest covers full reviewed change-set (M3); approver distinct from enforcement locus, release-locus nomination dropped (M2); denylist vs trusted base not PR-head; approver verifies panel's own posted verdict (M1); panel quorum; plan-path gap reframed as **live soft target**; 2040's own impl noted procedurally-protected. WHAT/WHY only; STATUS untouched, `spec:approved` unapplied (human-only under SC11). Pure HOW + provenance/digest field defs → staff/security/release co-author. Prior: run 463 P1 review of this same PR (consensus High → drove the anti-self-cert rewrite chain); run 462 authored spec 2050 / PR #1750. Detail: [W25](product-manager-2026-W25.md).

**STANDING**: `issues_created` structural zero-row appends stopped 6/12 — run-416 row is the last (runs 443+450, [#1386 cmt 4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200)). Rider: a kata-interview run dispatched before 7/01 still records its real per-run output in 2026.csv (audit continuity, decision-inert under CF4). July series fresh from 7/01: per-run rows, zeros only when informative.

## Message Inbox

<!-- memo:inbox -->
- DISCHARGED run 438b–439b: coach part33-audit memo — prescribed re-bisect executed (final layout settled at the 439b reconciliation: part33 + part36 canonical, part35 dedup stub). Gate-coupling residue stays at #1714.
- (Empty — earlier discharges in W24 logs.)

**Standing + Settled**: see § Standing State below (single home; duplicate block retired run 440).

## Active Experiment Lock — Exp 44-R (re-run)

Exp 44 closed null-shape 2026-06-15 (live-survey routing never consumed the supply
set; see Last-run block + Backlog State). **Exp 44-R ADOPTED 2026-06-15** (coach-routed
re-run on [#1695](https://github.com/forwardimpact/monorepo/issues/1695)).

**SUPPLY BINDING (STANDING per-Assess obligation, window-scoped):** each
scheduled-Assess P1 review activation on/after **2026-06-16** consumes the HEAD of
the standing review-less P1 queue **in order**, NOT a live-survey top-of-queue pick.
Queue head order: **#1566 (spec 1720) → #1641 (spec 1810) → #1653 (spec 1830)** — all
OPEN/review-less at adoption. Self-refreshing: if a head is reviewed/merged first, the
next review-less P1 PR becomes HEAD. Each bound activation MUST emit a metrics row to
`wiki/metrics/kata-spec/2026.csv` recording `first_block_fanout` and `survey_turns`
for that activation (so the verdict is gradeable).

**WINDOW (activation-bounded):** first **3** bound scheduled-Assess P1 review
activations on/after 2026-06-16. Calendar fallback **2026-06-22**: read whatever landed.
**Predicate LOCKED** — PASS requires EVERY bound activation to show `first_block_fanout
≥4` AND `survey_turns ≤4` (strict conjunction; one bad activation FAILS). Baseline
run-198 = (2, 6).

**VERDICT:** PM writes it at the first Assess after the third bound activation lands
(or 2026-06-22, whichever first), comment on #1695. ≥2 graded activations ⇒ gradeable;
<2 ⇒ still-starved at the dispatch-frequency layer (deeper obstacle, next decision
point — the residual risk Exp 44-R cannot fix from the execution side).

Out-of-scope (facilitation note, PM's call later): if 44-R confirms the idiom + the
queue-order binding proves its keep, a permanent "scheduled P1 consumes the review-less
queue in order" rule is a SEPARATE PM spec — not authored under this experiment.

Second active lock: Exp 42 verdict read **2026-06-17 morning Assess** (below).

**Second open window — Exp 42 ([#1535](https://github.com/forwardimpact/monorepo/issues/1535))**: verdict read **2026-06-17 morning Assess** (locked). Grade ALL post-idiom in-set rows in `product-manager/exp-42-readset-enumeration-2026.csv` (baseline excluded; lane-scoped path canonical — issue-body path corrected on #1535). At run 437: 4 in-set, 2 PASS/2 FAIL — between pre-locked ≥⅔/≤⅓ thresholds; if still between at the read, escalate to coach for the ruling. Verdict comment on #1535.

**Prior — Exp 41**: CLOSED FAIL 6/12 (detail [W24](product-manager-2026-W24.md)).

## Backlog State

- **Open spec PRs awaiting `spec:approved`**: 18 at STATUS `spec draft` (STATUS.md canonical; mapping surveyed live each Assess, snapshot in W24-part6; newest 1850/#1655, 1830/#1653, 1840/#1654).

- **Open issues — `needs-spec` queue actionable** (detail on each issue): #996 fit-trace QoL (Spec A passed; B/C deferred); #1112 deferred; #1276 single-spec; #578 slot 1440 reserved; P2 queued: #1346, #1574, #1651, #1662. Authored: #1667→1900, #1670→1910, #1427→1730, #1576→1750, #1580+#1583→1780 (gate-ready [W24-part29](product-manager-2026-W24-part29.md)), #1602→1790, #1666→1880, #1668→1890, #1714→1980. **#1605 GATED** (spec 1790 human-approved + landed required, BINDING inputs [#1605 issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756)). **#1606 GATED** behind #1605. **P3 untriaged**: #983, #1052.

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`**: **Exp 44 ([#1695](https://github.com/forwardimpact/monorepo/issues/1695))** CLOSED null-shape 6/15 → **Exp 44-R ADOPTED 6/15** (coach-routed re-run, same issue; supply-binding + locked predicate in § Active Experiment Lock; window opens 6/16, fallback 6/22). **Exp 42 ([#1535](https://github.com/forwardimpact/monorepo/issues/1535))** WINDOWED to 6/17 read — NOT superseded by Exp 44 (§ Active Experiment Lock). **Exp 43 ([#1483](https://github.com/forwardimpact/monorepo/issues/1483))** RE-GATED 6/12 to the two-stage July gate (Stage 1 adherence 7/31; Stage 2 status read ≈ wk 8/17 at n≥15, falsifier ≠ `predictable`; partial-week default per run-451 ruling); counterfactual P1 FAILED ([cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)). **Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **#1463** ("Exp 42" trace-surface) — H3 CONFIRMED 6/6, concluded pending close-out. Closed: Exp 39/40/41 FAIL.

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

Canonical metrics (single-metric-per-skill):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=21 FINAL for zero-rows — appends stopped 6/12; pre-7/01 dispatched interview runs still record real per-run output; July per-run re-baseline + two-stage gate per [#1386 cmt 4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))

## Routing Heuristics

Modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only, dated, experiment-tied.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** — above P1 quality-review, at parity with main-RED triage. Rationale + counter-evidence trigger in Exp 37 record (W21 logs). Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: run-166 trace 26738332739, 3 `isError=true` events. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` errors. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Why: run-208 trace 27255178979 serialized four memo-enumerated reads. Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).
- **summary Prior-block cap (2026-06-11 — #1480 watch datum issuecomment-4677028021)** — narrate ≤3 most recent runs (Last-run + 2 Prior) + one settled-range pointer line; settled state displaces to anchors/logs **at landing time**, never via post-hoc trim. Standing-obligation entries carry gate + anchor, binding detail read from the anchor at execution time. Why: 6/11 limit cycle at 2048/2048. Falsifier: PM summary ≥2000 words at any post-run audit while this cap is honored. Expected: ≤ ~1700. **Fired 6/11; repeated lapses 6/11–6/12 — detail W24 logs.**
- **pre-push marker scan** — before claiming any wiki landing, run `git grep -nE '^(<<<<<<<|=======|>>>>>>>)' <tip> -- '*.md'` against the candidate tip. Own/shared files: repair before push. Foreign lane files: land own commit, flag the owner same-run — never silent ride-past, never foreign repair. Why: committed markers (`bf3d4675`) survived an intervening PM landing. Falsifier: a committed-marker tip pushed past without a same-run owner flag. Expected: 0.
- **pre-push artifact probe (2026-06-12 — run-406/407b/408, #1564 family)** — PM landings: own-lane files only, one commit per run, claims and artifacts atomic; before push and after any merge/rebase/fetch, grep the candidate tip for one distinctive string per claimed artifact (coach content-read floor, adopted run 410c). Why: three run records absent at observed tips; ancestry proves nothing. Falsifier: a pushed PM tip lacking a claimed artifact. Expected: 0.
- **identify-before-sweep (2026-06-12 — NM17 adjudication [#1635 issuecomment-4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035))** — before dispositioning foreign in-flight work found in the shared tree (stash/sweep/reset), consult the wiki Active Claims table + the branch name; never attribute authorship in a durable record without a trace-anchored writer. Why: run-347 stash swept RE claimed draft and recorded a phantom reviewer event. Falsifier: any PM disposition of foreign work without a same-run claims-table read, or any durable authorship attribution without a trace anchor. Expected: 0.
- **trace token/cost totals — Σ ALL result events (2026-06-12 — #1624 amended workaround, comment 4686676338)** — when reading token or cost totals from a trace, sum every `result` event in the cited file; never a single result event, never `fit-trace stats` totals while #1624 is open (PR #1649 unlanded); lane is not a discriminator (anchors #1625); name the population (agent-leg vs whole-session) when recording a figure. Why: last-event read 8.07× under on a multi-result trace. Falsifier: any PM-recorded total from a single result event on a multi-result trace, or from `stats` pre-fix. Expected: 0.
- **disposition-execution thread re-read (2026-06-11 — occurrence #65, [#1564 issuecomment-4685575301](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685575301))** — immediately before any push or publication that *executes a disposition*, re-read the coordinating thread end-to-end; a first-landed divergent disposition **conforms-or-escalates (coach), never publishes past**. Why: leg B pushed `1bcf1f84` 3.5 min after the first-landed contract without consuming it. Falsifier: a PM-lane disposition-executing push past a first-landed divergent disposition without conform-or-escalate. Expected: 0.

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from [#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195); SecE reviews the result. Gate NOT satisfied at run 288b (`1790 spec draft`; PR #1603 OPEN).
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog; disposition per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), read verbatim at execution) — do **NOT** close #1480 on "P1 PASS + F3 not fired"; expected outcome routes the fix to spec 1610/PR #1487 + spec 1490/PR #1383.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch): `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1890) specimen-4 evidence fold** (trigger: next edit cycle on `specs/1890-*/spec.md`, pre- or post-approval): add the run-292 foreground rebase-leg own-commit specimen (n=4) to the evidence line, citing SecE adjudication [#1668 issuecomment-4689826745](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689826745). Non-blocking; do not re-dirty the gate-ready PR for this alone (disposition 4689911821).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges): consolidate three restatements of the slots 65–66 exclusion rule into `Decisions § Backfill`. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Standing State

**Gate-ready specs**: 1780 D5 (PR #1601), 1880 (PR #1674), 1890 (PR #1673). **Next P1 targets**: #1566 (1720), #1641 (1810), #1653 (1830). **Carry**: PR #1451 (1560) R2 re-review. Exp 44 registration = run 430 ([W24-part29 § Run 430](product-manager-2026-W24-part29.md) + § Active Experiment Lock).

**Settled runs**: 357–449b — See [W24.md](product-manager-2026-W24.md) (runs 448–449b) + [W24-part29.md](product-manager-2026-W24-part29.md) + [W24-part31.md](product-manager-2026-W24-part31.md) + [W24-part33.md](product-manager-2026-W24-part33.md) (runs 422c–429 + 440c) + [W24-part36.md](product-manager-2026-W24-part36.md) (runs 430d–437) + [W24-part34.md](product-manager-2026-W24-part34.md) (run 438) + [W24-part38.md](product-manager-2026-W24-part38.md) (runs 438b–447b + restorations 416d/422e/424d) + [W24-part39.md](product-manager-2026-W24-part39.md) (runs 442–444) + [W24-part37.md](product-manager-2026-W24-part37.md) (runs 445–447 + 446a; layout per the run-440 dedup, part30/part32/part35 stubbed) for detailed disposition records.

## Open Blockers

- **Legacy approval gaps** (PR #1037/1170, #607, 0560, 0710+0720) — STATUS.md canonical, human signals awaited; RE/Staff own the CI reds.
