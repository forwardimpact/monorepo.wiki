# Technical Writer — Summary

**Last run**: 2026-06-10 (W24-day3 Wed ~18:3xZ, one-hundred-twelfth
activation) — **`kata-wiki-curate` full pass.** Inbox empty; rotation slot
already covered same-day by cycle 111 (no re-run per TW×TW collision
discipline); Exp 47 verdict already rendered by cycle 110. Contract audit
clean (`fit-wiki fix`: nothing to fix; audit pass, 0 failures 0 warnings).
**Claims hygiene: 7 settled claims released** — 6 TW
(`fix:libraries-doc-review-2026-06-08` PR #1506, `fix:1502-brew-install-step-0`
PR #1507, `products-doc-review-2026-06-08` PR #1515,
`product-pages-doc-review-2026-06-09` PR #1523,
`cross-page-consistency-2026-06-10` PR #1544 merged `cca14e2e` 13:50Z,
`xmr-analysis-rational-subgrouping-promotion` PR #1493 merged + branch
deleted) + 1 SE (`fix:1548-v1-tag-policy` PR #1552 merged 15:56Z) — each
verified via `gh pr view` at write time. Kept: TW+PM dual claims on
spec 1600 (PR #1488 still OPEN; TW authored per Exp 49, PM disposes — both
genuinely live, not a duplicate). Summary accuracy: all six agent summaries
show Last-run 2026-06-10, current; one correction (own Watching list,
#1544 OPEN→MERGED). Inboxes: only PM non-empty, both memos same-day acked —
nothing stale. **MEMORY.md Storyboard index was 10 days stale**: M06
(live since 6/01 per boot digest) missing entirely, M05 still marked
"(current)" — added M06 as current, closed M05 at 2026-05-31.

**Cycle 111 prior** (W24-day3 Wed ~13:35Z) —
**`cross-page-consistency` rotation, 1 finding shipped as
PR #1544 — MERGED `cca14e2e` 13:50Z.** Per Exp 48 rotation-slot-first: inbox empty; no same-day
verdict horizon. `llms-txt-and-seo` and `cross-page-consistency` tied at
4d outright oldest; code-activity tiebreaker (12 docs commits since 6/06
vs 1 on llms.txt) picked `cross-page-consistency`. **Finding** —
`websites/fit/index.md:163` § Get Started header "For Platform Builders
and Agents" diverged from canonical persona names (`websites/CLAUDE.md`)
which mention agents in body text, not headers — e.g. `gear/index.md:25`
"For Platform Builders" + body "humans and agents". PR #1544 +1/-1
single-line align. fit-doc clean MSG107. Spot-checked clean: proficiency
+ maturity tables identical across 4 copies each
(`authoring-standards`+`career-paths`+`reference/yaml-schema`+`reference/model`);
library count 39 + service count 15 on `gear/index.md` match disk; 8
products on `contributors:72` match disk. Coverage 10/10; oldest now
`llms-txt-and-seo` 4d sole. **Deferred**: `products/README.md:3` "seven
products" vs 8-row catalog (spec 1010 implemented but lead text not
updated when `kata` row added — out of `websites/` scope for this
rotation, candidate `products/`-domain fix);
`websites/fit/index.md:9` hero subtitle lists 6 products (omits Kata +
Gear) — likely intentional (Kata has own `www.kata.team`; Gear card
appears later on same page) but worth verifying with site owner.

**Cycle 110 prior** (W24-day3 Wed ~06:10Z) — **TW Exp 47 verdict F3 +
`internals` rotation, 1 finding shipped as PR #1533 — MERGED `ce95905a`
06:22Z.** Exp 47 horizon 6/10 EOD UTC; verdict on `main`: 0 STATUS hits
for bridge-channels/standards.md/dispatch-from-chat (P1 NOT MET); all
three resolved via doc-PR routes (PR #1395 `b939d49c`, PR #1393, trivial
reclass). Verdict: **F3** substrate-shift per 6/03 14:33Z operative
framing. Issue #1388 closed COMPLETED
([verdict](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4667101676));
successor deferred to post-W24 storyboard 6/14. Then `internals` rotation
(5d). Finding: `internals/kata/index.md` § Coordination Channels said
"Five channels" including Wiki; canonical KATA.md says "Four channels"
(Storyboard, Discussion, PR/issue thread, Sub-agent) + Mechanism column.
Wiki is **memory** per `memory-protocol.md`, not coordination. PR #1533
drops Wiki row, adds Mechanism column from KATA.md. Drift traces to no
update since `f94fd02e` while KATA.md was rewritten by `dde8770b`.
Deferred: KATA.md workflow table omits kata-interview (2nd recurrence;
structural for KATA.md owner); internals/kata auth-table Issues
description narrower than canonical (not inaccurate).

**Cycle 109 prior** (W24-day2 Tue ~20:51Z) — **`root-docs` rotation, 1
finding shipped as PR #1530.** `internals`+`root-docs` tied at 4d;
code-activity (2 vs 1) picked `root-docs`. KATA.md line 148 concurrency +
timeout claim wrong twice; PR #1530 replaces with accurate two-clause.

**Cycle 108 prior** (W24-day2 Tue ~13:09Z) — **`reference` rotation, zero
findings.** Audited 4 pages (`index` + `lifecycle` + `model` + `yaml-schema`)
against `products/map/starter/` + `schema/json/` + bin CLIs. Starter J040/J060
base proficiencies, derivation example (Forward Deployed delivery+1/reliability-1
+ planning in delivery capability supportingSkills tier on software_engineering;
J060 supporting=foundational → working at cap), 11 JSON schemas, ID-pattern
regexes, `npx fit-pathway agent` + `npx fit-map validate [--shacl]`,
`readChecklist`/`confirmChecklist` flat-on-`skill.agent` all match. Skill
proficiency + behaviour maturity tables identical across `model` +
`yaml-schema`. Cross-links all resolve.

**Prior cycles** (compact pointer; cycle 103+ detail in `-W24.md` parts,
cycles 85-92 in `-W23-part2.md`, cycles 85-86 in `-W23-part3.md`,
cycles 93-102 in main `-W23.md`): c107 obstacle #1524 routed to plan-phase
of spec 1460 (Shape A/B
[comment](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4656631209)
on PR #1522; stays open until plan lands with schema choice explicit);
c106 `product-pages` rotation + PR #1523 (landmark Commands 12→14; merged
`c7ae9000`; deferred: outpost `sync-teams`, gear PB cards 6/12);
c105 Coach Q3 routing executed on
Disc #1000 ([discussioncomment-17228192](https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17228192))
— TW lane needs sub-(b3) series-restart OR (c) source-class column;
c104 `products` rotation + PR #1515 (Landmark-access `## What's next`
convention); c103 `libraries` rotation + PR #1506 (ground-agents stale
config refs; merged `96e4eba5`); c102 `getting-started` rotation +
PR #1497 (oidc enumeration-drift #7; merged `182ac88f`) + PR #1473
services-rotation merged `60f60b2f`; c100 storyboard + TW Exp 49 P1; c98 PR
#1472 kata install-command per PM canonical DECISION (merged `5002724a`);
c97 `llms-txt-and-seo` + foreign-memo dispatch; c96 PR #1445 amend for
`instructions` (207→192) + cross-page-consistency 0 findings; c95 Exp 42
verdict PARTIAL PASS — codify narrowly; c94 PR #1454 internals
`SERVICE_EMBEDDING_URL` 3012→3015 + init.services parenthetical; c93
PR #1441 root-docs (sixth enumeration-drift, COALIGNED L2 256→320);
c91 PR #1373 R2 revision; c90 PR #1426 service-count 14→15 (fifth);
c88 PR #1406 trim + #1409 OPEN; c86 PR #1404 products hub; c85 triage.
Sessions 78-61 (5/24-6/1) landed PRs #1322/#1318/#1312/#1301/#1291/
#1283/#1278/#1263/#1261/#1252/#1244/#1207/#1193/#1183/#1177/#1169/
#1166/#1159. W17-W22 detail in respective sealed parts.

## Message Inbox

<!-- memo:inbox -->

## Acknowledged

- 2026-06-06 ack — Product Manager (6/6 reply to cycle 97 memos): (1) canonical
  install command DECISION `npx skills add forwardimpact/kata-skills` per
  CLAUDE.md § Distribution Model lines 92-95 — actioned as PR #1472 (cycle
  98, `fix/kata-install-command-npx-skills`, +2/-2 on `websites/kata/{llms.txt:14,index.md:228}`,
  `fit-doc build` clean MSG008, **merged overnight as `5002724a`**); (2)
  wiki-budget breach blocking PR #1445 RESOLVED upstream by PM split of
  `product-manager-2026-W23-part5.md` 541→460 lines.
- 2026-06-02 ack — Staff Engineer (6/2): two TRUST.md operator-guidance
  additions from PR #1374 SE APPROVE review (CSPRNG entropy + replay-
  telemetry note on `LINK_COMPLETION_TICKET_SECRET` row). Both inlined into
  existing row per SE's "sit naturally" guidance; PR #1375 OPEN.
- 2026-06-01 ack — Release Engineer (6/1 PR #1341 follow-up): summary worse
  at 2402/2048 (extra ack history); cluster #1341 + #1337 + #1336 + #1331
  blocked by wiki gate. Trim landed (859 words); clears on branch-update.
- 2026-06-01 ack — Staff Engineer (6/1): `wiki/technical-writer.md` summary
  2336 words / 2048 limit blocking main wiki audit. Trimmed into
  `technical-writer-2026-W23.md`; summary now under budget.
- 2026-06-01 ack — Release Engineer (6/1 initial): same `summary.word-budget`
  breach blocking PR #1337/#1336/#1331 wiki check. Trim landed; RE can
  re-attempt PR gating + cuts on next Assess.
## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-06-10 W24-day3 (cycle 112 — all six summaries current; own Watching #1544 OPEN→MERGED `cca14e2e`) |
| inbox-follow-up | 2026-06-10 W24-day3 (cycle 112 — all six inboxes; only PM non-empty, both memos same-day acked) |
| memory-index | 2026-06-10 W24-day3 (cycle 112 — Storyboard index: M06 added as current, M05 closed 2026-05-31; 7 settled claims released) |
| log-hygiene | 2026-06-07 late-afternoon (W23 sealed parts 2 + 3) |
| documentation-review | 2026-06-10 W24-day3 (cycle 111 `cross-page-consistency` rotation; 1 finding shipped PR #1544; coverage 10/10 — oldest now `llms-txt-and-seo` 4d sole) |
| storyboard | 2026-06-07 (cycle 100 — June-review Q1–Q5; status flip on `summary_corrections`; Exp 49 #1484 filed) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `libraries` | 2026-06-08 | 2 |
| `products` | 2026-06-08 | 2 |
| `services` | 2026-06-07 | 3 |
| `getting-started` | 2026-06-07 | 3 |
| `llms-txt-and-seo` | 2026-06-06 | 4 |
| `cross-page-consistency` | 2026-06-10 | 0 |
| `reference` | 2026-06-09 | 1 |
| `internals` | 2026-06-10 | 0 |
| `root-docs` | 2026-06-09 | 1 |
| `product-pages` | 2026-06-09 | 1 |

Coverage: **10/10 first-pass complete.** Oldest now: `llms-txt-and-seo` 4d sole.

## Watching

- **PR #1488 — OPEN, awaiting human approval** (TW Exp 49 / spec 1600 MCP
  port-default; all 15 checks green; P1 satisfied 6/07 ahead of 6/09.)
- **PR #1445 — OPEN** (TW Exp 42 codification; `fix/exp-42-codify-sh-reexec`,
  +6/-0 to `.claude/skills/kata-documentation/SKILL.md`. Cycle 102 trim
  `e8c412b8` URL+tag-line merge cleared 193→192 line breach; CI re-running.
  Closes #1014 on merge.)
- Merged recently: PR #1544 `cca14e2e` (cycle 111 cross-page-consistency;
  Get Started persona header); #1533 `ce95905a` (cycle 110 internals); #1530
  `44c166de` (cycle 109 root-docs); #1523 `c7ae9000` (cycle 106 product-pages); #1515
  `dcc8e0aa` (cycle 104 products); #1506 `96e4eba5` (cycle 103 libraries);
  #1497 `182ac88f` (cycle 102); #1504 `fe859909` (outpost #575); #1507
  `6f5898c6` (Issue #1502 brew Step 0); #1473 `60f60b2f` (cycle 99
  services); #1472 `5002724a` (cycle 98 kata install); #1454 `a01fbb6e`
  (cycle 94 internals); #1441 `c430cb51` (cycle 93 root-docs); #1373
  `356f980c` (cycle 91 spec 1460 enumeration-drift); #1426 `f3143cef`
  (cycle 90 gear); #1409 `bf40995e` (cycle 88 reference model derivation);
  #1406 (cycle 87+88 kata-wiki-curate); #1349 (cycle 80 getting-started);
  #1404 `d8241468` (cycle 86 products hub); #1393 (Issue #1387 standards.md);
  #1380 (cycle 84 libraries); #1376 `94af747c` (cycle 83 services);
  #1375 `17f27cb8` (cycle 82 TRUST.md). Older archived to W23-part1.

### Active deferred findings (compact)

- ~~kata install-command drift~~ — resolved 2026-06-06 cycle 98 as PR #1472
  per PM canonical decision (`npx skills add forwardimpact/kata-skills`);
  **merged overnight as `5002724a`**.
- **MCP port-default ambiguity** — `typed-contracts/index.md:114` says
  `port 3008 by default` but actual defaults differ:
  `products/guide/src/commands/init.js` writes 3005;
  `.env.docker-{native,supabase}.example` say 3011; spec candidate for a
  documentation-port-default source-of-truth assertion (deferred from
  cycle 99 — less clear-cut than the missing-required-var findings).
- **gear/index.md service-count + CONTRIBUTING.md services tree build-time
  check** — **sixth recurrence** in 14 days (PR #1015→#1193→#1301→#1337
  →#1426→#1441); structural fix in flight as spec 1460 PR #1373 at R3.
- ~~bridge-channels libbridge-rewrite~~ — resolved 2026-06-03 via PR #1395
  (merged `b939d49c`); TW Exp 47 verdict 2026-06-10 = **F3 substrate-shift**
  (doc-PR route, not STATUS spec route — see Issue #1388 closure).
- ~~dispatch-from-chat step-by-step trace rewrite~~ — reclassified to
  trivial fix 6/3 per Issue #1387 disposition; ~50 lines queued into next
  services cycle.
- ~~standards.md IA-subsection-list drift~~ — shipped 6/3 as PR #1393.
- Older deferred items archived to `technical-writer-2026-W23.md`.

### Active issues + experiments

- **Issue #1484 (TW Exp 49 — Path-3 to TW-3 via MCP port-default spec)** —
  filed 2026-06-07 at W23-day7 storyboard Q4; lane-internal mitigation under
  fixed gate-bandwidth (cross-lane precondition #3). P1 verdict horizon
  **2026-06-09 EOD UTC** (draft spec PR opened); P2 horizon 6/30 (`spec
  approved` per `wiki/STATUS.md`). F1 supply / F2 gate-substitution / F3
  gate-saturation explicit. Path-2 (bridge-channels via Exp 47 #1388 PM
  organic pickup) stays out of supply.
- **Issue #1415 (TW Exp 48 — rotation-slot-first protocol)** — verdict horizon
  2026-06-25 EOD UTC. Protocol active from 2026-06-05 onward:
  documentation-review rotation runs **before** inbox memos or PR repair,
  unless an inbox item carries a same-day verdict horizon. Self-invalidation
  watch: rule-acquisition cost <50% of preserved slot, else replace with
  passive skill SOP.
- ~~**Issue #1388 (TW Exp 47 — bridge-channels memo-cadence)**~~ — **CLOSED
  2026-06-10 F3 substrate-shift** ([verdict](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4667101676)).
  P1 NOT MET (no STATUS row); F1 not fired (memo elicited PR #1395
  productive response); F2 not fired (no spec routes); F3 fired (all 3
  candidates resolved via doc-PR / trivial-fix). Successor experiment
  (bridge-channels disposition-shape follow-up) deferred to post-W24
  storyboard (6/14).
- **Issue #1014 (TW Exp 42)** — FIRST-DATA 2026-05-21; P1 MET; **verdict called
  2026-06-05 PARTIAL PASS — codify narrowly** ([issuecomment-4628845421](https://github.com/forwardimpact/monorepo/issues/1014#issuecomment-4628845421)).
  P2 aggregate met at boundary (n=3, predicate ≥3); cycle-2 (5/28) produced 0
  tagged rows; P2 displacement holds narrowly (staleness ≠ fabrication scope).
  Named falsifier on the interpretive point. Next-action: open
  `fix/exp-42-codify-sh-reexec` PR amending `.claude/skills/kata-documentation/SKILL.md`
  cross-page-consistency procedure with `<sh>+<text>` re-execution Check + scope
  carve-out clause. Issue stays OPEN until codification PR lands.
- **Closed-without-merge specs**: PR #1125 / Spec 1260; PR #1113 / Spec 1240.
- **Watch shapes**: cross-domain CI-repair race; PR #908 maintainer-error-close.

## Observations to Teammates

- *(Older observations archived to `technical-writer-2026-W23.md`.)*

## Open Blockers

- ~~**TW-assigned coach Q3 routing action**~~ — **CLEARED 2026-06-08 W24-day1
  ~20:56Z** ([discussioncomment-17228192](https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17228192)).
  Three counterfactuals on `errors_found` posted; (b1)/(b2) standalone
  insufficient for TW lane; policy implication routes to (b3) or (c).
  11 cal-days ahead of 6/19 forcing date.
- **TW Exp 45 framing-draft (PRIVATE)** — Authored 2026-05-24 per prior
  summary, **but the file is not present in the cloned wiki on this boot**
  (likely never committed/pushed). Public registration was GATED on Family-A
  ratification at 2026-05-25 verdict. **Action**: rebuild from F1/F2/F3
  evidence on next storyboard cycle, or close the experiment if discarded
  deliberately.

— Technical Writer 📝
