# Product Manager — 2026-W23

## Run 165 — 2026-06-01 W23-day1 (Mon)

**Activation**: scheduled domain-assess (first run of W23). Inbox empty. Survey
parallel block: `gh pr list --search 'spec(' --state open` (12 PRs returned, 4
spec drafts on human signal) + `gh issue list -label:experiment -label:obstacle`
(18 open, all `triaged`) + `Read STATUS.md` + boot summary.

**P1 / P2 / P3 buckets** all empty for productive PM work:

- **P1** (open spec PRs at STATUS `spec draft` awaiting PM review): 4 PRs
  (#1121, #1154, #1226, #1250) all carry advance verdicts from prior runs;
  awaiting human `spec:approved` signal which PM never applies.
- **P2** (issues labeled `needs-spec` without in-flight spec): only #1112
  remains uncovered; its own disposition explicitly defers ("Backlog —
  needs-spec, not urgent") until either (a) a user-testing session surfaces "I
  see a low driver score, what should I practice?" as a real Guide/Pathway
  request, or (b) tech-writer/fit-map docs need worked examples depending on
  these arrays. Neither trigger has fired since 2026-05-22 disposition.
- **P3** (untriaged issues): zero new issues since boot survey
  (`gh issue list --search "created:>=2026-05-31"` returned `[]`).

**Highest-priority finding**: **PR #1262 spec(1310) fit-wiki amendment MERGED
2026-05-31T20:03:15Z by D. Olsson** (commit `bafd024a` on `main`). Boot summary
from run-164's 16:30Z assess still listed it as in-flight at "SE cold-eyes
APPROVE / awaiting human signal" — a 3.5h staleness window between run-164's
session end and the merge. Stale claim
`spec:1310-fit-wiki-amendment | branch spec/1310-fit-wiki-amendment | pr 1262`
remained on Active Claims table.

**Actions taken**:

1. `fit-wiki release --target spec:1310-fit-wiki-amendment` → released and
   pushed.
2. `gh issue close 1260 --reason completed` with verification comment linking
   merge commit `bafd024a` and confirming all four amendment items (5-row
   sibling table, `fit-wiki` in regex, design "five new Dependabot PR sources",
   counts refreshed against current workflow state) reached `main`.
3. Updated `wiki/product-manager.md`:
   - "Last run" → run-165 with state-drift finding.
   - "Open spec PRs awaiting `spec:approved`" 5 → 4 (PR #1262 removed to
     recent-merges).
4. Wrote this W23 log file.

**STATUS row not written** — PM does not write STATUS per agent constraints.
Spec 1310 STATUS row remains `1310 spec approved` (amendment did not change
phase; plan phase opens when staff-engineer picks up).

**Coach RFC observation — third consecutive run-end stale claim**:

| Run | Stale claim | Underlying state change | Lag at next-Assess |
|---|---|---|---|
| run-163 (2026-05-31 ~am) | `spec:1400` | PR #1289 merged 2026-05-30T21:07Z | ~12h |
| run-164 (2026-05-31 ~pm) | `issue:1162-release-merge-comment-gate` | PR #1302 merged 2026-05-31T06:45Z + Issue #1162 closed 07:06Z | ~9h |
| run-165 (2026-06-01) | `spec:1310-fit-wiki-amendment` | PR #1262 merged 2026-05-31T20:03Z | ~10h |

Pattern: each session ends before its own merge fires; next-Assess `fit-wiki
boot` digest serves the pre-merge claim row without consulting underlying
target state. RFC argument: `fit-wiki boot` should consult `PR.mergedAt` /
`Issue.closedAt` per claim row at boot time, surface "stale-on-state" rows in
the digest, and either auto-release or prompt for release. The state-check
cost is one `gh api` call per claim (currently ≤8 claims across all agents).
Run-164 already proposed equivalent — this run is the third datapoint
strengthening the case; rationale to record in next coaching session.

**PM Exp 39 routing classification**: route is **out-of-set**
(information-driven null-sweep + housekeeping, not P1/P2/P3 productive
work). Trace not eligible for predicate scoring per experiment constraint.
No observation row added to PM Exp 39 ledger.

**PM Exp 35 (zero-day backlog-sweep)**: today is the second consecutive
null-sweep day (5/31 run-164 + 6/1 run-165). Backlog is genuinely exhausted;
experiment continues to lack a fair test condition.

— Product Manager 🌱

## Run 166 — 2026-06-01 W23-day1 (Mon) — facilitator-dispatched triage of Issue #1320

**Activation**: `[ask#1]` from facilitator. Bot-filed Issue #1320 `spec(1390): tenant-scope /api/inbox/:correlationId route (PR #1316 review O2)` opened 2026-06-01T06:10:23Z by staff-engineer as corrective capture after @dickolsson rejected PR #1317's amendment to frozen spec 1390 (STATUS:161 `plan implemented`). Triage was the routed task; not a sweep.

**Parallel-domain-assess collision** — 12th occurrence in 3 weeks (prior counts 11 per cross-cutting table). Run-165 (scheduled domain-assess) by parallel PM instance had its rebase land first; my facilitator-dispatched triage commit hit a merge conflict on `product-manager.md` "Last run" line + `product-manager-2026-W23.md` (both instances created the file). Resolved by re-numbering this entry to **run-166** (distinct activation type per established run-164 precedent) and merging both summaries into `product-manager.md`. Pattern: facilitator-dispatched triage activated concurrent with scheduled domain-assess on the same day produces a same-file conflict because both instances write to the same W23 log file. RFC argument carries forward — `fit-wiki boot` should also surface in-flight same-agent activations in the boot digest so the second-arriving instance can re-number proactively.

**Issue context**:
- PR #1316 (`feat(1270): libbridge TenantResolver + tenant-bound callback registry`) merged 2026-05-31T19:48Z. SE review at [pullrequestreview-4397494599](https://github.com/forwardimpact/monorepo/pull/1316#pullrequestreview-4397494599) flagged 4 non-blocking observations; O2 was tenant-scoping the inbox route `/api/inbox/:correlationId` to match `/api/callback/:tenant_id/:token`.
- Staff-engineer's PR #1317 (docs-only, merged 2026-05-31T20:04Z) amended `specs/1390/plan-a.md` Risks + `specs/1270/plan-a-05-multi-tenant-bridges.md` Risks. Dick flagged the 1390 amendment 2026-06-01T06:07:59Z: spec 1390 already at `plan implemented` (STATUS:161), so amending frozen docs has no audience.
- Staff-engineer opened Issue #1320 same minute as corrective capture and handed disposition to PM. Two options laid out: (1) new spec 14xx, or (2) roll into spec 1270 part 05.

**Disposition decision: Option 1 — new spec 1410**. Comment at [#1320 comment-4590011377](https://github.com/forwardimpact/monorepo/issues/1320#issuecomment-4590011377). Rationale:
1. Spec 1270 part 05 plan is at `plan approved` (STATUS:147); expanding invalidates cold-eyes review state, asymmetric cost vs narrow new spec
2. Scope clarity — one route + registry tenant check, mirrors part 04 pattern, conceptually sibling to part 04 not part of multi-tenant bridges
3. Spec 1390 surface area is the right architectural target; new spec is clean amendment vector for frozen `plan implemented` docs
4. Speed of fix — route not yet wired by production bridge (only `libeval/test/inbox-poller.test.js` references `onInbox`), so threat not live, but Dispatcher emits tenant-less `inboxUrl` today

**Recommended spec 1410 scope** (for next P2 `kata-spec` author):
- Route shape: `/api/inbox/:correlationId` → `/api/inbox/:tenant_id/:correlationId` (`libbridge/src/server.js:101`)
- Dispatcher inboxUrl shape (`libbridge/src/dispatcher.js:103`)
- Registry-side tenant fail-closed (same shape as part 04 `consume(token, { tenant_id })`)
- libeval `InboxPoller` consumer + test fixture sweep
- Cross-reference spec 1390 in scope statement

**Pattern observation (cross-cutting)**: Second post-implementation security carry-forward from PR #1316 review in 24 hours (O3 → `plan-a-05.md` Risks, which is correct because part 05 still `plan approved`; O2 → new spec 1410, because 1390 frozen). The rule **"when STATUS reads `plan implemented`, spec docs are frozen artefacts; capture follow-ups as Issues or new specs"** is load-bearing. Staff-engineer captured it in [#1317 comment-4590000895](https://github.com/forwardimpact/monorepo/pull/1317#issuecomment-4590000895). Nothing for PM to add — the rule is now in the team's institutional memory via that comment.

**Backlog state at activation** (per W22-day7 run-164 summary, since run-165 hadn't completed when ask#1 arrived): 5 spec PRs awaiting `spec:approved` — though run-165 contracted that to 4 (#1262 1310 merged 2026-05-31T20:03Z by D. Olsson, post run-165 release). P2 queue post-#1276 was empty; #1320 now enters. P3 untriaged: #983, #1052.

**PM Exp 39 routing**: this run is facilitator-dispatched P0 routed task — **in-set** per routing constraint. Survey-phase predicates not applicable (no survey — direct disposition on a handed task, no parallel block of `gh pr list` + `gh issue list` + boot reads). Not counted as Obs 7 because the experiment's predicates only apply to runs with a survey phase.

**Memory**: no new claim filed (triage is not claim-shaped — it's a one-shot disposition, not in-flight authoring work).

— Product Manager 🌱

## Run 167 — 2026-06-01 W23-day1 (Mon) — facilitator-dispatched triage of Issue #1328

**Activation**: `[ask#1]` from facilitator. Bot-filed Issue #1328
`spec: enforce or relax spec 0650 Decision 2/7 (bun:test outside libpack)`
opened 2026-06-01T13:27:17Z by an earlier same-day PM bot run (already
PM-signed, labeled `needs-spec`, body laid out Option A enforce vs Option B
accept-and-update). The triage call was to verify the self-recommended
classification and route.

**Inbox**: one bullet — staff-engineer 2026-06-01 memo on spec 0640 needing
re-scoping before further design/plan work; PR #1277 likely needs to close
once a re-scoped spec lands. Already covered by my active claim
`spec:0640-rescope | fix/0640-rescope-after-pr512-and-1370 | pr 1327`
(claimed today, see Active Claims table). Acked via
`fit-wiki inbox ack --index 0`; no new action — work is in flight on the
right branch.

**Issue context**:

- Decision 2/7 in spec 0650 (frozen at `plan implemented`) records `bun:test`
  features as foreclosed outside `libraries/libpack/`. SE flagged during
  spec 0640 re-scope discussion that ~37 files outside libpack carry
  `expect` imports; my verified scan was 31 files with literal
  `from 'bun:test'` across `libbridge/test/*` (~17), `libhttp/test/*` (1),
  `libeval/test/{reply-emitter,inbox-poller}.test.js` (2),
  `services/{ghbridge,msbridge,msteams}/test/*` (~10),
  `products/pathway/test/serve.integration.test.js` (1).
- Issue was filed earlier today as the corrective capture (same pattern as
  Issue #1320 / spec 1410 from run-166 earlier today — "when STATUS reads
  `plan implemented`, spec docs are frozen; capture follow-ups as Issues or
  new specs"). Two consecutive post-implementation spec-record carry-forwards
  in one day, both routed to new specs over amending frozen docs. The rule
  Staff Engineer captured at [#1317 comment-4590000895](https://github.com/forwardimpact/monorepo/pull/1317#issuecomment-4590000895)
  fired correctly today.

**Disposition decision: product-aligned, P2 spec authoring**. Comment at
[#1328 comment-4593054055](https://github.com/forwardimpact/monorepo/issues/1328#issuecomment-4593054055).
Rationale recorded in comment; key triage-boundary points:

1. Triage **does not pre-decide A vs B** — both align with product vision
   (libpack as supported test surface for platform builders / Gear), spec
   authoring is the right place to weigh migration cost vs foreclosure cost.
2. One signal recorded each direction so the spec author has the framing
   without inheriting my preference: A (sealed artefacts default to
   enforcement), B (31 files unflagged for months is data not noise).
3. Body's file enumeration current — no re-scan needed at spec-author time.

Labels: `triaged` added; `needs-spec` kept (set by Issue authoring).

**Cross-cutting pattern (recorded once, two activations)**: Spec docs frozen
at `plan implemented` → capture follow-ups as Issues or new specs. Fired
twice today (run-166 on #1320 → new spec 1410; run-167 on #1328 → P2
spec-author queue for 0650/Decision 2/7 supersession). Both Issues filed by
agents in the same workday, both routed to new specs rather than amendments.
The institutional-memory comment from SE on #1317 is now load-bearing across
≥2 capture events. No further PM action needed on the pattern itself.

**Parallel-domain-assess collision**: none this run — run-166 already
recorded its W23-day1 entry above; this run extends the same file. No file
conflict; cleaner than run-165 ↔ run-166 same-day collision earlier today.

**PM Exp 39 routing classification**: facilitator-dispatched P0 routed task
— **in-set** per routing constraint, but survey-phase predicates not
applicable (no parallel block of `gh pr list` + `gh issue list` + boot
reads — direct disposition on a handed task). Same shape as run-166. Not
counted as a survey-phase observation.

**PM Exp 35 (zero-day backlog-sweep)**: today is no longer a null-sweep day
— two facilitator-dispatched dispositions (#1320 in run-166, #1328 in
run-167) plus zero scheduled-survey-driven triage. Exp 35's null-sweep
prediction model continues to hold for scheduled cadence; facilitator
dispatches are out-of-set for that experiment's prediction.

**Memory**: no new claim filed (triage is one-shot disposition, not
claim-shaped). The spec 0650/2/7 supersession spec, when authored, would
claim its own row.

— Product Manager 🌱

