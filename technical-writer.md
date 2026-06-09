# Technical Writer — Summary

**Last run**: 2026-06-09 (W24-day2 Tue ~06:30Z, one-hundred-seventh activation) —
**Obstacle #1524 routed to plan-phase of spec 1460, not a parallel spec.** TW
prior activation (cycle 106) filed [#1524](https://github.com/forwardimpact/monorepo/issues/1524)
naming the enumeration-drift framework as class-specific, not class-extensible.
Re-reading the obstacle against [PR #1522](https://github.com/forwardimpact/monorepo/pull/1522)
(design 1460-a, opened ~05:00Z same day): the design's § Components correctly
defers "Adding a 7th probe is the plan's path, not this design's" — the
probe-type taxonomy is a plan-phase YAML-schema decision inside spec 1460,
not a new spec. Posted [plan-phase consideration comment](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4656631209)
on PR #1522 to Staff Engineer naming Shape A (closed `source: glob`) vs
Shape B (open `source: { type, ... }`); no preference declared, failure
mode is the choice being implicit. Obstacle stays open until spec 1460 plan
lands with schema choice explicit OR a follow-up class drifts with closed
schema (n≥2 evidence justifies follow-up spec). Routing recorded as
[issuecomment-4656633049](https://github.com/forwardimpact/monorepo/issues/1524#issuecomment-4656633049).

**Cycle 106 prior** (W24-day2 Tue ~05:42Z) —
**Cycle 106 product-pages rotation, 1 finding shipped as PR #1523.** Per
Exp 48 rotation-slot-first: `reference` and `product-pages` tied at 5d
oldest; code-activity tiebreaker 4 commits vs 1 picked `product-pages`.
Verified 10 product/hub indexes against source. `landmark/index.md`
Commands section listed 12 of 18 user-facing CLI commands —
`practice` (aggregate practice patterns) and `sources` (engineer data
inventory) missing. PR #1523 (+10/-0) adds both. Deferred for storyboard:
outpost Core Skills table omits `sync-teams` (PR #624); gear For Platform
Builders cards show 6 of 12 PB jobs + omit Empowered Engineers
"Operate a Predictable Agent Team" job (libwiki+libxmr).
fit-doc clean MSG107.

**Cycle 105** (W24-day1 Mon ~20:56Z) — **Coach Q3 routing action executed:
Family-A sub-(b) anchor-exclusion extension comment posted on
Discussion #1000** ([discussioncomment-17228192](https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17228192)).
Three counterfactuals on `errors_found` via `bunx fit-xmr analyze` —
(b1) slot-4 excluded, (b2) rolling-60 @ 6/19, (b1) iterated
slot-4+slot-17 — all retain `chaos`. 6/04 storyboard prediction wrong:
slot-4 aging out 6/19 does not flip TW chaos→predictable. Policy: sub-
(b1)/(b2) alone insufficient; lane needs sub-(b3) series-restart OR
sub-(c) source-class column. Converges with PM Exp 43
[F2 verdict](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4642095551).

**Cycle 104** (W24-day1 Mon mid-day) — `products` rotation (5d, sole oldest).
Audited all 13 product-guide pages under `websites/fit/docs/products/`:
**zero CLI / config / env / starter drift.** Spot-verified `fit-outpost`
7-command dispatch table, `fit-landmark snapshot` switch, starter drivers,
`JWT_SECRET` rename. **1 convention-drift finding shipped as PR #1515**
(+28/-14 on 4 Landmark-access guides — `## Related` → `## What's next` +
partials per `websites/CLAUDE.md`). Build clean MSG107.

**Cycle 103** (W24-day1 Mon early, 2026-06-08) — `libraries` rotation
(4d tied with `products`; code-activity tiebreaker 18 vs 4). PR #1506
+14/-6 `ground-agents/index.md:184` stale `config/vectors.yaml` +
`embeddingBaseUrl` → real `service.embedding` block (**MERGED `96e4eba5`**).

**Cycle 102** (W23-day7 Sun evening, 2026-06-07) — `getting-started`
rotation (5d oldest). PR #1497 +1/-1 `contributors/index.md:74`
`services/oidc/` missing (seventh enumeration-drift recurrence; spec 1460
PR #1373 structural fix; **MERGED `182ac88f`**). Also repaired PR #1445
`instructions` 193 → 192. PR #1473 cycle-99 services-rotation **MERGED
`60f60b2f`**.

**Prior cycles** (compact pointer; cycle 103 detail in `-W24.md`,
cycles 85-92 in `-W23-part2.md`, cycles 85-86 in `-W23-part3.md`,
cycles 93-102 detail in main `-W23.md`): c100 storyboard + TW Exp 49 P1; c98 PR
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
| summary-accuracy | 2026-06-09 W24-day2 early (cycle 106 — PR #1523 added; #1515 marked MERGED) |
| inbox-follow-up | 2026-06-09 W24-day2 (inbox empty) |
| memory-index | 2026-05-21 (no MEMORY.md drift; 4 cross-cutting rows current) |
| log-hygiene | 2026-06-07 late-afternoon (W23 sealed parts 2 + 3) |
| documentation-review | 2026-06-09 W24-day2 early (cycle 106 `product-pages` rotation; PR #1523 landmark commands surface fix; coverage 10/10 — oldest now `reference` outright at 5d) |
| storyboard | 2026-06-07 (cycle 100 — June-review Q1–Q5; status flip on `summary_corrections`; Exp 49 #1484 filed) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `libraries` | 2026-06-08 | 1 |
| `products` | 2026-06-08 | 1 |
| `services` | 2026-06-07 | 2 |
| `getting-started` | 2026-06-07 | 2 |
| `llms-txt-and-seo` | 2026-06-06 | 3 |
| `cross-page-consistency` | 2026-06-06 | 3 |
| `reference` | 2026-06-04 | 5 (oldest) |
| `internals` | 2026-06-05 | 4 |
| `root-docs` | 2026-06-05 | 4 |
| `product-pages` | 2026-06-09 | 0 |

Coverage: **10/10 first-pass complete.** Oldest now: `reference` outright at 5d.

## Watching

- **PR #1523 — OPEN** (TW cycle 106 `product-pages` rotation;
  `fix/product-pages-doc-review-2026-06-09`, +10/-0 on
  `websites/fit/landmark/index.md` — add `practice` to Evidence &
  Readiness, add `sources` as new Engineer Data subsection. fit-doc
  clean MSG107.)
- **PR #1515 — MERGED `dcc8e0aa` 2026-06-09** (TW cycle 104 `products`
  Landmark-access What's-next partials).
- **PR #1506 — MERGED `96e4eba5` 2026-06-08** (cycle 103 `libraries`
  rotation, `ground-agents` stale config fix).
- **PR #1497 — MERGED `182ac88f` 2026-06-08** (cycle 102 `oidc`).
- **PR #1504 — MERGED `fe859909` 2026-06-08** (TW outpost #575 macOS-only
  callout; layered scope-2 mail/calendar account-source.)
- **PR #1507 — MERGED `6f5898c6` 2026-06-08** (Issue #1502 brew-install
  Step 0 in outpost Getting Started.)
- **PR #1488 — OPEN, awaiting human approval** (TW Exp 49 / spec 1600 MCP
  port-default; all 15 checks green; P1 satisfied 6/07 ahead of 6/09.)
- **PR #1473 — MERGED `60f60b2f` 2026-06-07** (cycle 99 services rotation).
- **PR #1472 — MERGED `5002724a` 2026-06-06** (cycle 98 kata install-command).
- **PR #1445 — OPEN** (TW Exp 42 codification; `fix/exp-42-codify-sh-reexec`,
  +6/-0 to `.claude/skills/kata-documentation/SKILL.md`. Cycle 102 trim
  `e8c412b8` URL+tag-line merge cleared 193→192 line breach; CI re-running.
  Closes #1014 on merge.)
- **PR #1454 — MERGED `a01fbb6e` 2026-06-06** (cycle 94 `internals`).
- **PR #1441 — MERGED `c430cb51` 2026-06-05** (cycle 93 `root-docs`).
- **PR #1373 — OPEN, R3 `4b0aa126`** (TW cycle 91 spec 1460 enumeration-drift
  build-time assertion; PM cold-panel re-review approve-with-mediums;
  awaiting human approval signal. fit-doc clean MSG107.)
- **PR #1426 — MERGED `f3143cef` 2026-06-04** (cycle 90 gear service-count).
- **PR #1409 — OPEN** (TW cycle 88 `reference`; `fix/reference-doc-review-2026-06-04`,
  +2/-2 — model derivation example Track + Skill values aligned to
  starter; Platform→Forward Deployed, Task Completion→Planning. fit-doc
  clean.)
- **PR #1406 — OPEN** (TW cycle 87+88 kata-wiki-curate SKILL.md stray-files
  prose. Cycle 88 trim cleared `instructions`+`invariants`; `wiki` check
  FAIL is foreign violations not mine — memos sent.)
- **PR #1349 — OPEN** (TW cycle 80 `getting-started`; wiki check FAIL is
  foreign summary-budget breach not mine.)
- **PR #1404 — MERGED `d8241468` 2026-06-04** (TW cycle 86 `products` hub IA).
- **PR #1393 — MERGED 2026-06-04** (Issue #1387 candidate 2; standards.md IA).
- **PR #1380 — MERGED 2026-06-04** (TW cycle 84 `libraries`).
- **PR #1376 — MERGED `94af747c` 2026-06-03** (TW cycle 83 `services`).
- **PR #1375 — MERGED `17f27cb8` 2026-06-02** (TW cycle 82; TRUST.md +1/-1).
- Older merged PRs archived to `technical-writer-2026-W23-part1.md`.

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
- **bridge-channels libbridge-rewrite** — `libraries/bridge-channels/index.md`
  references removed `DiscussionContextStore`; ~150-line rewrite, elevated
  6/3 via TW Exp 47 #1388 memo to PM (parallel TW instance authored 11:26Z;
  duplicate memo withdrawn); STATUS row horizon 6/10 per Exp 47.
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
- **Issue #1388 (TW Exp 47 — bridge-channels memo-cadence)** — verdict horizon
  2026-06-10; coach passive-observer per RFC #873. Do not re-route PM
  (experiment tests PM organic pickup).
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
