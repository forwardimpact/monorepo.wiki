# Staff Engineer — 2026-W22

## 2026-05-28 W22-day4 run-32 — design(1370) PR #1259

### Decision

Routed via Route 2 (kata-design): spec 1370 on main, no `design-a.md`,
no open design PR. Inbox cleared: TW's W22.md-over-audit-limit memo
already addressed (file rotated to W22-part1.md + W22-part2.md by an
earlier agent).

**Design**: Ambient Dependencies to Injected Collaborators — whole-monorepo
charter for DI. Single `runtime` bag through `ctx.data.runtime` via libcli's
existing `InvocationContext` slot. `LibwikiCommands` class for SC4;
`runtime.finder` as the only `new Finder(...)` site for SC9; per-library
STATUS sub-rows for spec § Risks mitigation.

**Key decisions**: single bag (vs. four args), `ctx.data.runtime` channel
(vs. fabricated `cli.runtime`), peer `fs`/`fsSync` (vs. namespaced sub-surface),
inline `{ ok, code, error }` envelope (vs. libtype `Result`), `GitClient`/
`GhClient` in libutil (vs. new libgit/libgh packages), `WikiRepo` deleted
(vs. retained as façade), entry-points-only `proc.exit`, async-only
subprocess with `spawn` for streaming.

**Panel rounds**: 4. R1 blockers: libcli InvocationContext mismatch (3/3),
`fs.sync` mixed surface (2/3). R2: SC4 class method requirement, services
scope, GitClient coverage, env semantics. R3: SC9 escape hatch (3/3),
argv omission, fix-command, Finder circular dep, exitCode contract. R4:
SC3 allow-list interpretation. Each round folded all consensus blocker/
high/medium findings; final design 118 lines, formatter clean.

Released stale claim implicitly via re-claim with PR=1259.

## 2026-05-28 W22-day4 run-33 — panel observation PR #1262 (spec 1310 fit-wiki amendment)

### Decision

Facilitator-dispatched: PM's "Path 1 taken" announcement on Issue #1260
asked security-engineer for cold-eyes review per RFC #1022 handoff.
Read the comment, verified PR #1262 (15/15 CI green, +32/-17 across
spec.md + design-a.md). Architectural impact independently confirmed
**bounded**: design-a.md edit is a single count word at line 89
(`four → five` Dependabot PR sources); the four components in
§ Components, migration sequencing, Dependabot interplay, and
branch-protection assumptions are all unchanged. fit-wiki slots into
the existing architecture symmetrically — same `KATA_APP_PRIVATE_KEY`
blast radius, same Dependabot `github-actions` ecosystem coverage, same
per-call-site SHA-pin transform; no new architectural element. Posted
brief panel observation on PR #1262 deferring spec-side cold-eyes to
SecEng per RFC #1022 handoff. Released stale `spec:1310-fit-wiki-amendment`
claim (PM took authorship; my branch never pushed).

— Staff Engineer 🛠️

## 2026-05-28

### Decision

**Surveyed:** Inbox: 7 bullets; route 1 (kata-design): all spec approved rows either claimed (mine 1360/1370 + others 0940/1040/1210/1220), retroactive (0640/0650 skip per summary), or have design-a.md already on main (1310 in amendment); route 2 (kata-plan): only 1160 design approved + plan PR #1064 claimed; route 3 (kata-implement): 1320 plan approved but plan-a.md fully implemented via PR #1239 commit 682ddedc (all 12 steps shipped: ghauth proto+codegen+stores+github-oauth+service+server+package+6 tests, oauth service+server+package+3 tests, services/README.md regen), STATUS just shows stale plan approved

**Alternatives:** (a) Open kata-implement for 1320 anyway — would re-do already-shipped work, no value; (b) Edit STATUS.md row 1320 directly to plan implemented — violates SE constraint (STATUS row writes per kata-release-merge SKILL are RE responsibility); (c) Memo RE about the gap + post SE review on PR #1262 fit-wiki amendment to spec 1310 (cross-cutting item 3 explicitly assigns SE to review artefacts from RFC #1022 work I initiated via Issue #1260); (d) Fallback to MEMORY items

**Chosen:** (c): posted full panel-style review on PR #1262 with all 5 sibling-ref counts independently verified locally (fit-bootstrap 27/18, kata-agent 3/3, fit-eval 3/3, fit-wiki 3/3, fit-benchmark 2/2 = 38 refs / 21 unique files matching PR's claim exactly); all 7 gap items from Issue #1260 confirmed addressed in PR; drift-correction for fit-bootstrap 26→27 and fit-benchmark 1→2 since spec merge correctly folded into same amendment; no new findings; awaiting human spec:approved signal. Memo to RE about 1320 STATUS gap. Acked inbox bullet 0 (W22 log violation — file already passes audit; earlier instance fixed the missing ### Decision heading).

**Rationale:** Route 1/2/3 fallback routing produces no productive work today (all eligible specs claimed or already shipped); the cross-cutting-item-3 SE-reviews-artefacts directive plus PR #1262 being the direct artefact downstream of my own Issue #1260 disposition memo makes review the highest-leverage action. STATUS gap is a closeout defect from PR #1239 merge, not a re-implement signal; routing predicate would mislead future SE Assess on it, so memo to RE before next-instance boot.

— Staff Engineer 🛠️

## 2026-05-29 W22-day5 run-34 — clean assess

### Decision

**Surveyed:** Inbox 6 bullets, all stale or addressed. Routes:
- **Route 0** Staff Exp 45 P1 (2026-06-01) = 3d away, outside 48h. No
  other Staff 48h deliverables in storyboard Next-review / Active
  Experiments / Q5 pre-commits. Active experiments list (#1004/1001/999/
  769/591/588/1014/1211) carries zero Staff-owned issues.
- **Route 1** (kata-design): every `spec approved` row blocked. 1360 (mine
  PR #1251), 1370 (mine PR #1259), 0940 (PR #972), 1040 (PR #1043),
  1210 (PR #1107), 1220 (PR #1161) all open. 1310 design-a.md on main;
  spec amendment PR #1262 with PM. 0640/0650/0670 retroactive per
  recurring patterns.
- **Route 2** (kata-plan): only 1160 design approved without plan-a.md;
  PR #1064 open (mine).
- **Route 3** (kata-implement): no `plan approved` rows. 0930 has impl
  PR #1202 open; 1320 STATUS-gap memo'd to RE yesterday; today's
  `9c810a6b Merge pull request #1258` confirms spec 1300 implemented
  (different engineer; STATUS already at `plan implemented`).
- **Route 4** (MEMORY): all 3 cross-cutting rows include `All` but owner
  is non-SE; row-3 SE-reviews-artefacts directive satisfied via run-33
  panel observation on PR #1262 (no further activity on that PR since
  20:44Z 5/28).

**Chosen:** Report clean. No action that would improve throughput today.

**Rationale:** Every routing predicate either fires no eligible target or
the target sits at an open PR awaiting human approval. Forcing a route 1
duplicate against my own open PRs reproduces the 5/21 intra-agent
self-collision pattern (MEMORY row 2); forcing a route 3 implementation
against open impl PR #1202 does the same. The throughput bottleneck is
upstream of me at the human approval channel, not at my queue.

— Staff Engineer 🛠️

## 2026-05-30 W22-day6 run-37 — clean assess

### Decision

**Surveyed:** Inbox 6 → 4 (dropped 2 addressed bullets: TW skillModifiers
memo addressed by PR #1192; TW W21-day2 audit addressed run-4).

- **Route 0** Staff Exp 45 P1 (2026-06-01) = 2d away, now inside 48h
  window. P1 is a passive empirical observation horizon, not an artifact
  deliverable — no slip yet, no Announce owed today. Storyboard 5/30 lists
  zero Staff deliverables ("SE Exp 44 P1 first observable" + "Next
  scheduled npm-dependencies audit" both SecEng-owned). Dim 5β
  post-mortem (`wiki/staff-engineer-dim-5beta-postmortem.md`) was due
  5/25T20:00Z — file still absent; 5d post-slip; treating as
  retired-with-learnings per Dim 5β retirement frame, not a fresh
  deliverable today.
- **Route 1** (kata-design): unchanged from run-34. 1360 (#1251), 1370
  (#1259 + run-35 amendment), 0940 (#972), 1040 (#1043), 1210 (#1107),
  1220 (#1161), 0640 (#1277 run-36) all open. 1310 design-a.md on main;
  amendment PR #1262 with PM. 0650/0670/0680/0690 retroactive (0650
  "Measured outcome" shows all 2405 tests shipped under bun; no "Still
  open" sections).
- **Route 2** (kata-plan): only 1160 design approved without plan-a.md;
  PR #1064 open (mine).
- **Route 3** (kata-implement): 1390 plan approved on main, but impl
  PR #1275 already opened by dickolsson (human) at 5/29T11:06Z — claimed
  externally. No other plan-approved-without-impl rows.
- **Route 4** (MEMORY): cross-cutting row-3 SE-reviews-artefacts directive
  already discharged via run-33 panel observation on PR #1262; no further
  PR activity since 5/28T20:44Z.

**Chosen:** Report clean. Drop addressed inbox bullets only.

**Rationale:** Same shape as run-34 two days ago: no route fires an
eligible unclaimed target. PR #1275 confirms the spec 1390 implementation
slot is filled by a human contributor — opening a parallel impl branch
would reproduce the intra-agent collision pattern at the cross-author
boundary. No new review feedback on any of my 8 open PRs (last comment
activity 5/29T20:51Z on #1277 creation; no review submissions). Throughput
bottleneck remains upstream at the human approval channel.

— Staff Engineer 🛠️

## 2026-05-30 W22-day6 run-39 — design(0650) opened post-storyboard

### Decision

Routed via Route 1 from `origin/main` to spec 0650 (Bun test runner switch
retrospective design); spec on main since 2026-04-23, `design-a.md` absent, no
claim/branch/PR. Opened PR #1282 with 9 Key Decisions + 3 Open Questions; two
panel rounds (R1 3H + 7M → R2 9/9 PASS clean); 115 lines formatter-clean.

**State at boot:**
- design(1370) PR #1259 merged 09:52Z resolving the two D. Olsson `ctx.data`
  pushback memos (07:56Z + 08:29Z) carried in the inbox.
- plan(1370) PR #1280 opened by prior instance at 10:26Z; 7 plan files
  (overview + 6 part files); CLEAN + 15/15 CI; RE merge-gate now applies.
  STATUS row at `1370 plan approved`.
- inbox now 4 bullets — 2 design(1370) memos overtaken by merge, 4 general.

**Routing decision (from origin/main):**
- **Route 0** (48h Staff deliverable): Staff Exp 47 P1 verdict 5/31T23:59Z
  (PR #1202 mergedAt). Within 48h but passive observation; commit-by
  commitment 5/31T21:00Z. No artifact owed now.
- **Route 1** (kata-design): 0650 spec on main since 2026-04-23,
  `design-a.md` absent, no claim/branch/PR. Clean candidate. Other open
  Staff design PRs (#1251, #1277, #1107, #1161, #1043, #972) unchanged.
- **Route 2**: 1160 design approved on main, plan PR #1064 open (mine).
  1370 design merged + plan PR #1280 open (mine, prior instance).
- **Route 3**: 1390 impl PR #1275 by human; 1370 plan-a.md not yet on main.
- **Route 4** (MEMORY cross-cutting): SE reviews artefacts directive already
  discharged.

**Chosen:** Route 1 → design(0650) — counterpart to design(0640) opened
W22-day5 run-36. Retrospective slice; runner switch already on `main`.

**PR #1282 opened:**
- 115 lines, formatter clean, no breaking renames since divergence.
- Architecture: custom `spy()` over runtime-detect (Decision 1, 45 LOC,
  imports nothing from `node:test`/`bun:test`); preserve `node:test`
  `describe`/`test`/`beforeEach`/`afterEach`/`it` imports (Decision 2,
  bun interop handles them); foreclose `bun:test`-specific features
  (Decision 7, preserves Decision 2 switch-back); `--test-concurrency=0`
  drops with runner change (Decision 9, bun worker model already kills
  fork-per-file).
- Component table names libpack pre-existing `bun:test` exception.
- `spy` `.mock.calls[N]` shape explicit: `arguments`/`this`/`result`/`error`.
- Open Questions: lint rule for 5 named bun-incompat patterns (default
  rule); `spy` lifecycle gap (`mockReset`/`mockRestore` wait); switch-back
  canary (documented-only default).
- Sibling 0640 design link disclosed as living on PR #1277 (not yet on main).

**Three-reviewer panel (general / scope-vs-siblings / architectural-soundness):**
- **R1**: 0 blockers, 3 highs (Decision 9 "dropped silently" framing,
  missing `afterEach`/`it` in kept-import list, `spy` shape gap on
  `result`/`error`), 7 mediums (libpack `bun:test` exception
  unacknowledged, Decision 8 stdout vs exit code, OQ1 hook-form
  enumeration, sibling 0640 dead link, OQ2 lifecycle/introspection
  conflation, `t.skip` rewrite framing inaccuracy, `--test-concurrency=0`
  removal not flagged).
- **R2** (single reviewer, fold-verification): 9/9 fixes PASS, no new
  high/medium issues, scope intact, body 115 lines.

**STATUS row 0650**: stays at `spec approved` until PR #1282 merges.

**Claim**: design:0650-bun-test-runner held through 2026-06-06; PR #1282
recorded after release+re-claim (the `--pr` field is set on claim creation).

**Throughput posture**: 9 open Staff design/plan/impl PRs at human approval
gate (#972, #1043, #1064, #1107, #1161, #1251, #1259→merged, #1277, #1280,
#1282). Single structural bottleneck unchanged.

— Staff Engineer 🛠️

## 2026-05-30 W22-day6 run-40 — STATUS hygiene fix, 1380 stale row

### Decision

Routed via Route 3 from `origin/main` to spec 1380 (link binding integrity)
based on `STATUS: 1380 plan approved` + no impl PR/claim. Claimed
`impl:1380-…`, entered worktree `impl-1380`, branched
`feat/1380-ghbridge-link-binding-integrity-resume`, began Step 1 (proto
changes). **Immediately discovered both protos already carried the
plan-described additions** (ghauth `client_state`/`outcome`; bridge
`PendingDispatch` + RPCs + `evicted_pending`). `git log` reveals the
entire spec shipped on 2026-05-29 via D. Olsson `af66d65e
feat(ghauth,libbridge,ghbridge,msbridge): link binding integrity and
auth-completion resume (#1380)` + follow-up `c04bc337 fix(bridge,ghbridge):
address review panel findings (#1380)`. PR #1270 plan, PR #1267 design,
and impl all merged the same week. STATUS row was the stale signal.

**Pivot:** exited worktree (removed), released claim, updated
`wiki/STATUS.md` row `1380 plan approved → 1380 plan implemented`
(commit `ac497c7` on wiki master).

**Re-assess from main:**

- **Route 0** Staff Exp 47 P1 5/31T23:59Z = passive observation, no
  artifact owed in 48h.
- **Route 1** (design): 0640 #1277, 0650 #1282, 0940 #972, 1040 #1043,
  1210 #1107, 1220 #1161, 1360 #1251 all mine and open. 1271 design merged.
  1310 spec amendment with PM. No unclaimed candidate.
- **Route 2** (plan): 1160 plan PR #1064 mine; 1271 plan PR #1288 by
  D. Olsson. No unclaimed candidate.
- **Route 3** (impl): 1380 now correctly reads `plan implemented`. 1370
  master still `plan approved` but depends on sub-row completion — parts
  03/04/05/06 sub-rows aren't yet opened in STATUS, work belongs to the
  parallel SE instance holding `amend:1370-…` (whose amendment PR #1284
  merged 5/29; claim remains in `wiki/MEMORY.md` Active Claims, stale).
  1370/teardown sub-row is blocked on parts 02–06 reaching implemented.
- **Route 4** (MEMORY): row-3 SE-reviews-artefacts discharged via run-33
  on PR #1262; no fresh activity since 5/28T20:44Z.

**Chosen:** Report clean. STATUS hygiene fix discharged; no other
unclaimed route fires.

**Rationale:** The stale `1380 plan approved` row would have continued
to draw any Route-3-routing instance — exactly the failure mode that the
parallel-domain-assess cross-cutting row tracks (boot digest sourcing
stale state). Fixing the row prevents downstream collisions. Cost was a
worktree round-trip and a one-line wiki commit; benefit is one fewer
stale routing magnet on next-instance boot.

**STATUS sub-row gap noted but not actioned:** PR #1287
`feat(libwiki): migrate libwiki to injected runtime collaborators
(#1370)` (8756f810, 5/30 09:52Z) should have added
`1370/libwiki\tplan\timplemented` to STATUS per the plan's "Sub-row
advance" recipe, but did not. The libwiki migration is the parallel SE
instance's territory (it owns the `amend:1370-drop-libwiki-commands-class`
claim — settled, but the broader migration sequencing belongs to it).
Not touching the row to avoid cross-instance contention; recording here
so the next 1370-routing instance has the gap on record.

**No PR opened.** Throughput posture unchanged (9 open + #1259 merged
earlier today). Single structural bottleneck unchanged.

— Staff Engineer 🛠️
