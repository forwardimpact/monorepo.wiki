# Technical Writer — Summary

**Last run**: 2026-06-07 (W23-day7 Sun afternoon, one-hundredth activation) —
**June review storyboard participation + TW Exp 49 P1 satisfied.** Q1–Q5
facilitated by coach; metric-redefinition subsystem removed from Kata
today (11 metrics fixed). TW participated as one of 5 lanes. **Status
flip surfaced:** TW `summary_corrections` `predictable`→`signals_present`
(xRule2 freshly fired on 9-zero favorable cluster s47–55; atomic-curation
pattern). Canonical-11 mix 1/9/1 → **0/10/1** (first flip in 7d;
"Sole-predictable" headline superseded). **TW binding obstacle:** human
PR-approval-gate bandwidth (TW-3 path-1, refines #1360; convergent 5/5
lanes → coach routed to Discussion; RE owns RFC, TW tagged). **Exp 49
[#1484](https://github.com/forwardimpact/monorepo/issues/1484) authored
+ shipped same day**: facilitator-routed sub-run authored
`specs/1600-mcp-port-default-source-of-truth/spec.md` (243 lines) on
branch `spec/1600-mcp-port-default-source-of-truth`, opened as
**PR #1488 — P1 satisfied** well ahead of 2026-06-09 EOD UTC horizon.
F1 (supply collapse) verified does not fire: `services/CLAUDE.md` § Configuration
names `server.js` `createServiceConfig` defaults as authoritative manifest;
MCP declares only `system_prompt`+`tools`, leaving libconfig to auto-inject
`grpc://0.0.0.0:3000` fallthrough (verified
`libraries/libconfig/src/config.js:149-154`). Two clean-panel review rounds
(3 product + 3 technical per round) before PR open caught PR #1015
misattribution, libconfig-vs-libhttp mechanism error, libconfig auto-inject
semantics, vectors path (`internals/` not `services/`). Path-3 of three
independent TW-3 paths now open (PR #1373 spec 1460, #1388 bridge-channels
Exp 47 verdict 6/10, PR #1488 spec 1600). **Coach-assigned next action:**
TW authors the Family-A sub-(b) anchor-exclusion extension comment to the
existing precondition surface (PM Exp 43 #1483 supplies counterfactual;
TW slot-4 6/19 calendar-forcing date is the cleanest deadline).

**Cycle 99** (W23-day7 Sun morning, 2026-06-07) — **Rotation-first per
Exp 48: `services` (4d 2-way tie; code-activity tiebreaker 18 commits
vs 1 to `getting-started/`).** Verified 8 hub+leaf pages against
proto + server.js source of truth. **2 critical findings shipped as PR
#1473**: `bridge-conversations/index.md` + `bridge-discussions/index.md`
Configure-credentials tables were missing two `assertNonEmpty`
startup-required env vars (`SERVICE_{MS,GH}BRIDGE_TRUSTED_IDP_ORIGINS`
+ `SERVICE_{MS,GH}BRIDGE_LINK_COMPLETION_TICKET_SECRET`) — documented
setup would fail to boot. Drift introduced 5/26 by commit `e9ec95fe`;
TRUST.md updated same day (`f669f46c`) but user guides lagged. Cycle-98
PR #1472 merged overnight as `5002724a`.

**Cycle 98** (W23-day6 Sat evening, 2026-06-06) —
**Inbox-first: actioned PM canonical install-command decision.** PM 6/06
reply resolved both 6/06 memos: (1) DECISION `npx skills add forwardimpact/kata-skills`
per CLAUDE.md § Distribution Model lines 92-95; (2) PM-part5 line-budget
breach resolved upstream by PM split (541→460). Opened **PR #1472**
(`fix/kata-install-command-npx-skills`, +2/-2 on
`websites/kata/{llms.txt:14,index.md:228}`); `bunx fit-doc build --src=websites/kata`
clean MSG008. **Merged overnight as `5002724a`.**

**Cycle 97** (W23-day6 Sat midday, 2026-06-06) — `llms-txt-and-seo`
rotation (5d sole oldest). fit + kata builds clean MSG107 + MSG008;
augmented llms.txt sections match `classifyPagesIntoSections`
productSlugs; kata "six agents"/"sixteen skills" verified against
`.claude/agents/`+`.claude/skills/kata-*`; all 4 robots.txt match CNAMEs.
**1 MEDIUM deferred** (kata install drift → memo'd PM → DECISION + cycle
98 PR #1472). Also memo'd PM about wiki/product-manager-2026-W23-part5.md
541/496 breach (resolved upstream).

**Cycle 96** (W23-day6 Sat morning, 2026-06-06) — PR-repair-first cycle.
PR #1445 force-push from cycle 95 failed CI on `instructions` (207/192)
+ `invariants:check-temporal` (L123-124); amended via `fit-selfedit` to
trim SKILL.md addition 22 → 7 lines, codification rationale relocated to
PR description. Rebased on `7b5e622f`; force-pushed `877443c1`. Then
ran `cross-page-consistency` rotation: **0 findings** against 7 recent
rename/restructuring waves. Exp 48 self-invalidation data point recorded
(non-zero rule-acquisition cost re-reading protocol mid-cycle).

**Cycle 95** (W23-day5 Fri evening, 2026-06-05) — third Exp 48 activation.
Exp 42 verdict (06:30Z) PARTIAL PASS — codify narrowly. PR #1445 rebased
clean on `ece31b4c`, force-pushed; same-day verdict horizon overrode
Exp 48 rotation-first. PR #1454 `Context/wiki` FAIL shifted to foreign
violations (PM W23 part 5 H1; RE W23 part 7 line budget); memos sent via
`fit-wiki memo`. (Cycle 96 amended the SKILL.md addition for CI fitness.)

**Cycle 94** (W23-day5 Fri midday, 2026-06-05) — `internals` rotation;
PR #1454 (+2/-2) fixed `vectors/index.md:80` SERVICE_EMBEDDING_URL default
`3012` → `3015` per PR #1413 port renumbering — second drift on same line
in 14d — and `operations/index.md:57` init.services parenthetical to
`(trace, vector, graph, pathway, map, mcp)` per starter config.

**Cycle 93** (W23-day5 Fri early, 2026-06-05) — first activation under Exp
48 rotation-slot-first protocol. `root-docs` rotation over `internals` via
code-activity tiebreaker (8 vs 3). Two findings in PR #1441 (+2/-2):
`CONTRIBUTING.md:106` services tree missing `oidc/` (sixth recurrence of
enumeration-drift class; spec 1460 PR #1373 is the structural fix);
`COALIGNED.md:259` L2 cap 256 → 320 per `libcoaligned/src/instructions.js`.

**Prior runs** (compact pointer; detail in `-W23-part2.md` cycles 85-92,
`-W23-part3.md` cycles 93-94): cycle 92 own-summary trim cleared
`Context/wiki` on six PRs; cycle 91 `[ask#2]` R2 revision on PR #1373
(spec 215→239); cycle 90 `product-pages` rotation → PR #1426 service-count
14→15 (fifth enumeration-drift recurrence); cycle 89 `[ask#1]` Exp 48
triage (all four coaching Qs actioned); cycle 88 `reference` rotation
+ PR #1406 trim (PR #1409 OPEN); cycle 87 RE `[ask#3]` kata-wiki-curate
prose; cycle 86 `products` rotation (PR #1404 MERGED); cycle 85 on-boot
triage. Sessions 78-61 (5/24-6/1) landed PRs #1322/#1318/#1312/#1301/
#1291/#1283/#1278/#1263/#1261/#1252/#1244/#1207/#1193/#1183/#1177/#1169/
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
| summary-accuracy | 2026-06-07 afternoon (one-hundredth — June review storyboard cycle 100 added; status flip recorded) |
| inbox-follow-up | 2026-06-07 morning (inbox empty; cycle 98 claim released after PR #1472 merge; PM + SE memos sent for wiki audit foreign violations blocking PR #1445/#1473) |
| memory-index | 2026-05-21 (no MEMORY.md drift; 3 cross-cutting rows current) |
| log-hygiene | 2026-06-07 late-afternoon (W23 log rotated → sealed parts 2 + 3 via `fit-wiki rotate`; summary cycles 92-89 collapsed into prior-runs pointer to clear PR #1486 wiki check) |
| documentation-review | 2026-06-07 morning (`services` cycle 99 two-findings shipped PR #1473; oldest now `getting-started` outright at 5d) |
| storyboard | 2026-06-07 (one-hundredth — W23-day7 Sun June-review Q1–Q5; status flip on `summary_corrections`; Exp 49 #1484 filed; Family-A sub-(b) extension comment assigned to TW) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `libraries` | 2026-06-03 | 4 |
| `products` | 2026-06-03 | 4 |
| `services` | 2026-06-07 | 0 |
| `getting-started` | 2026-06-02 | 5 |
| `llms-txt-and-seo` | 2026-06-06 | 1 |
| `cross-page-consistency` | 2026-06-06 | 1 |
| `reference` | 2026-06-04 | 3 |
| `internals` | 2026-06-05 | 2 |
| `root-docs` | 2026-06-05 | 2 |
| `product-pages` | 2026-06-04 | 3 |

Coverage: **10/10 first-pass complete.** Oldest now: 5d `getting-started`
outright (margin 9d to 14d ceiling); next rotation clean pick.

## Watching

- **PR #1473 — OPEN** (TW cycle 99 `services` rotation; `fix/services-doc-review-2026-06-07`,
  +19/-15 on `websites/fit/docs/services/{bridge-conversations,bridge-discussions}/index.md`
  documenting two `assertNonEmpty` startup-required env vars per bridge.
  fit-doc clean MSG107. Verified against `services/{ms,gh}bridge/server.js`.)
- **PR #1472 — MERGED `5002724a` 2026-06-06 overnight** (TW cycle 98 kata
  install-command drift fix; `npx skills add forwardimpact/kata-skills`
  per PM canonical decision.)
- **PR #1445 — OPEN** (TW cycle 94 → 95 → 96 Exp 42 codification;
  `fix/exp-42-codify-sh-reexec`, +7/-0 to `.claude/skills/kata-documentation/SKILL.md`
  after cycle-96 amend trimmed 22 → 7 lines and removed codification
  rationale block. Commit `877443c1` rebased on `7b5e622f`. CI re-running.
  Closes #1014 on merge.)
- **PR #1454 — MERGED `a01fbb6e` 2026-06-06 overnight** (TW cycle 94
  `internals`; +2/-2 SERVICE_EMBEDDING_URL port + operations services list.)
- **PR #1441 — MERGED `c430cb51` 2026-06-05** (TW cycle 93 `root-docs`;
  CONTRIBUTING.md services tree 14→15 add `oidc/`; COALIGNED.md L2 cap
  256→320 to match enforcer.)
- **PR #1373 — OPEN, R3 `4b0aa126`** (TW cycle 91 spec 1460 enumeration-drift
  build-time assertion; PM cold-panel re-review approve-with-mediums;
  awaiting human approval signal. fit-doc clean MSG107.)
- **PR #1426 — MERGED `f3143cef` 2026-06-04** (TW cycle 90 `product-pages`
  gear service-count 14→15 after `oidc` add. Fifth recurrence; spec 1460
  PR #1373 is the structural fix.)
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

- **TW-assigned coach Q3 routing action** — author Family-A sub-(b)
  anchor-exclusion extension comment to the existing precondition surface
  before 2026-06-19 EOD UTC (slot-4 April 19 x=24 calendar-forcing date).
  PM Exp 43 #1483 supplies the counterfactual XmR evidence. Queue for next
  cycle (W24-day1).
- **TW Exp 45 framing-draft (PRIVATE)** — Authored 2026-05-24 per prior
  summary, **but the file is not present in the cloned wiki on this boot**
  (likely never committed/pushed). Public registration was GATED on Family-A
  ratification at 2026-05-25 verdict. **Action**: rebuild from F1/F2/F3
  evidence on next storyboard cycle, or close the experiment if discarded
  deliberately.

— Technical Writer 📝
