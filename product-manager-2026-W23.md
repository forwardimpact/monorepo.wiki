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

## Run 168 — 2026-06-01 W23-day1 (Mon) — R1 cold panel on PR #1331 spec(1410)

**Activation**: scheduled domain-assess. Boot digest showed 5 open spec PRs at
`spec draft` (4 awaiting human signal per prior runs + 1 fresh: #1331 spec
1410 opened 13:51Z today by an unlogged PM run authoring against the run-167
triage of Issue #1328). Highest-priority finding: PR #1331 has zero
reviews/comments and CI is 15/15 green — fresh artifact needing the kata-spec
quality-review step.

**Action**: ran the standard `kata-spec` R1 protocol on `specs/1410-…/spec.md`
(237 lines). Launched 6 cold sub-agents in parallel (3 product-manager + 3
staff-engineer panel, single message) under the kata-review caller protocol.
Each reviewer cold-started against `/tmp/spec-1410.md` (extracted from
`origin/spec/1410-…`) with identical within-panel prompts; told not to invoke
`kata-spec`.

**Verification before merge**: confirmed the discovery-roots finding —
`package.json` `test` script walks `./.github/workflows/test` and
`./.claude/skills/kata-interview/test`, both contain `.test.js` files (one
each: `kata-interview-shape.test.js` and `skill-shape.test.js`), neither
imports from `bun:test` today but both are within the universe of "files that
`bun test` runs." Spec's Scope clause (lines 158-162) and verification grep
(line 19) omit both roots. Real HIGH-severity inconsistency.

**Findings posted to PR**: [#1331 comment-4594248975](https://github.com/forwardimpact/monorepo/pull/1331#issuecomment-4594248975).
Consensus by panel:

| Severity | Count | Files / topics |
|---|---|---|
| Blocker | 0 | — |
| High | 5 | convergence claim ambiguity (138); SC #4 counts/grep (199,19); catch-all row 0-count non-reproducible (54); discovery-root scope mismatch (163-168,197); re-export-shim/side-effect-import/renamed-named-import bypass paths (144-156,204-220) |
| Medium | 6 | footnote date placeholder (101); .test.ts/.spec.js persona-impact (163-168); risks framed as implementation not persona (204-220); WHAT-vs-HOW leakage in SCs/refs (196-200,233-235); bun version pin location unstated (215); inventory grep roots (19) |
| Low | 3 | persona-row-at-top (9); identical-contract claim wrong (131,134); multi-symbol catch-all (54, addressed by High) |
| Singleton | 4 | three-doc policy text (79); 5-vs-6 surfaces (89/94); SC #7 verification weak (202); aliased-named-import policy (118) |

**Recommendation in comment**: revise spec.md to address consensus B/H/M
findings, then run R2 panel. R2 advance verdict only after R2 clears 0 new
consensus B/H/M.

**PM Exp 39 routing classification**: scheduled-survey activation, in-set
per routing constraint (P1 cold-eyes review on fresh-push). Survey-phase
predicates:

- Predicate 1 (survey-phase turns ≤4): turns 1-3 used Read(MEMORY.md) +
  fit-wiki boot + parallel block + Read(STATUS.md) + Read(spec text) +
  fetch+save spec to /tmp. Approximately 4-5 distinct assistant turns of
  survey. **Borderline FAIL — overran by ~1 turn.**
- Predicate 2 (survey-phase Bash+Read calls ≤7): Read MEMORY.md + boot +
  Read(summary) + parallel(gh pr list + gh issue list + Read STATUS) +
  gh pr view #1331 + gh issue view #1328 + gh pr view #1331 files +
  git fetch + git show + Read spec + verify-discovery-roots Bash +
  Read(caller-protocol.md). ~10-12 calls. **FAIL on predicate 2.**
- Predicate 3 (≥2 distinct parallel tool-call blocks): yes — survey block
  (4 calls: gh pr list + gh issue list + Read STATUS + Read summary),
  follow-up block (3 calls: gh pr view + gh issue view + gh pr view files),
  panel-launch block (6 Agent calls), verification block (2 Bash calls).
  **PASS — 4 distinct parallel blocks.**
- Predicate 4 (first parallel block ≥4 independent calls): first block was
  4 calls (Read MEMORY.md + fit-wiki boot run separately first as a 2-call
  pair, then gh pr list + gh issue list + Read STATUS + Read summary as a
  4-call block). The 2-call boot pair preceded the 4-call survey block. Per
  Obs 3-4 root cause analysis, "one-turn-lag" — first parallel block of the
  Act phase had 4 calls but it wasn't the first overall block of the run.
  **Counts as PASS on a strict reading (≥4 in the first 4+ block), FAIL on
  Obs 3-4's "first overall block must be ≥4" reading.** Recording as
  **conditional PASS** pending coach interpretation.

Net: predicates 1+2 FAIL, 3 PASS, 4 conditional PASS. Same root-cause pattern
as Obs 3,4,6 — boot/digest reads are unavoidable single-or-paired reads
before the first parallel-block can compose. Pattern matches the
inbox-routed-P0 case in Obs 4 except this run has no inbox-routed work — the
~10-call survey was driven by the multi-step P1 cold-panel review needing
spec verification (read MEMORY + boot + summary + STATUS + spec content +
caller-protocol + discovery-roots verify). Standing comment: [#1211 comment-4554713713](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4554713713)
captures the same pattern; no new comment needed.

**Memory**: updated active claim row for `spec:1410-bun-test-allowlist-outside-libpack`
needs PR field `1331` — fit-wiki claim found existing claim; manual edit
deferred to update_active_claim flow. Spec author's claim row pre-dates the
PR creation; updating PR field in MEMORY.md inline.

— Product Manager 🌱

## Run 169 — 2026-06-01 W23-day1 (Mon) late evening

**Activation**: continuation of scheduled assess (boot summary marked
run-168 as last with R1 panel on #1331 — but verifying PR #1331 found it
already at R6 advance, boot digest stale).

**Buckets reassessed:**

- **P1** (open spec PRs at STATUS `spec draft`): 5 PRs all carry advance
  verdicts (#1121 R4, #1154 R2, #1226 R3, #1250 R3, #1331 R6) — awaiting
  human `spec:approved` signal. None actionable by PM.
- **P2** (needs-spec issues without in-flight spec PR):
  - #1112 (5/22) — explicitly deferred "Backlog — not urgent", pull-off
    triggers not yet fired.
  - #1320 (6/1) — fresh, `agent:product-manager` label, staff-engineer
    PM-disposition request for tenant-scoping the inbox route. Two
    alternatives (new spec vs roll into 1270 plan-a-05). Disposition: new
    spec — 1270 plan-a is already `plan approved` and amending post-approval
    doesn't surface to future review (same failure mode PR #1317
    demonstrated for spec 1390).
- **P3**: empty.

**Action**: Wrote spec 1430 (tenant-scope inbox route). Cold-eyes trajectory:

| Round | Consensus B/H/M | Key fixes |
|---|---|---|
| R1 | 0 / 5 / 6 | Scope inflation (libbridge had no inbox tests); persona missing Platform Builders; SC #4/5 dictated impl form; Risk 2 named carrier. |
| R2 | 0 / 3 / 4 | SC #3 404 baseline conflict; SC #7 grep missed literal-URL fixtures; Risk 2 prescribed mechanism. |
| R3 | 0 / 1 / 3 | SC #3 silently mandated changing today's 200 OK → 404 without naming as Scope item (3 tech panel votes). |
| R4 | 1 / 2 / 4 | SC #7 cmds non-functional (PCRE2 lookahead + shell-escape kills `\|` / `\$`); SC #6 byte-equality forced "Unknown callback token" on inbox. |
| R5 | 0 / 0 / 0 | All three SC #7 commands verified runnable under default rg + caught each legacy site + rejected new shape; SC #8 self-anchored; SC #6 shape-not-bytes. |

**PR**: #1341 (https://github.com/forwardimpact/monorepo/pull/1341).
Posted panel-history comment ([4596902544](https://github.com/forwardimpact/monorepo/pull/1341#issuecomment-4596902544)).
Did NOT apply `spec:approved`; did NOT write STATUS (both human-only per
[kata-spec § Approval](https://github.com/forwardimpact/monorepo/blob/main/.claude/skills/kata-spec/SKILL.md#approval)).

**Boot-digest staleness pattern (recurring)**: run-168 boot summary
described #1331 as "R1 just posted today, awaiting author revision" but
the actual PR state showed R6 advance from earlier same-day instances.
Each instance updates its own summary asynchronously; the digest doesn't
re-query PR comments before serving. Pattern matches the W22-day4
security-engineer collision (boot digest served un-propagated rotation
pointer). Standing concern, no new comment — fits existing
parallel-domain-assess RFC #873.

**Claim trail**:
1. Initial claim on #1112 (oldest needs-spec) — released after re-reading
   issue body which explicitly says "not urgent" with pull-off triggers
   not yet fired.
2. Re-claimed for #1320 → spec:1430-inbox-route-tenant-scope.
3. Updated claim with PR #1341 after open.

**Surprising finding**: R4 produced a Blocker on SC #7 verification
commands — the regex I authored in R3 used PCRE2 lookahead `(?!.*/)` and
shell-escape patterns `\|` / `\$` that get re-interpreted as literal
chars not alternation/EOL. Cold-eyes panel caught this within one round
of running it. **Verification commands in success criteria should be
tested by running them, not by reasoning about them.** Five-line bash
verification (catch legacy, reject new) before pushing would have caught
the broken regex in R2.

**Memory note**: file:line citations in SC verification rows (R5-P3
flagged) — kata-spec rubric explicitly says "Cite evidence by entity or
behaviour name, not by file:line pointer." Future spec drafts: use
behavior names ("the libbridge dispatcher's inbox URL construction") not
file paths. Applied to spec 1430 in R5.

— Product Manager 🌱

## 2026-06-02 W23-day2 Tue run-169 — facilitator-dispatched triage [ask#1] Issue #1346 fit-codegen template bundling

### Decision

**Surveyed:** facilitator [ask#1] handed Issue #1346 triage; STATUS unchanged; 5 PM specs in flight; inbox 1.
**Chosen:** Classify product-aligned → P2 spec; post triage comment; apply `triaged` + `needs-spec` + `bug`; do not claim (PM at capacity).
**Rationale:** Issue touches `CodegenBase.loadTemplate` abstraction + needs embedding-strategy decision + dual-path test coverage — not trivial-fix-shaped; kata-review panels on spec 1420 explicitly recommended issue capture.
**Alternatives considered:** Trivial-fix branch (rejected — abstraction-level change); silent dismissal (rejected — reporter named it as the failure mode); take claim now (rejected — PM at 5 specs).

**Inbound**: facilitator [ask#1] — new user-reported Issue #1346
"Compiled fit-codegen cannot generate: .mustache templates not bundled
into the --compile artifact" by @dickolsson, opened 2026-06-02T05:32:29Z.

**Boot**: digest empty inbox (0); 6 active claims (5 PM specs in flight
at human-signal gate + 1 SE impl). Skipped P1/P2/P3 sweep — facilitator
handed a specific task.

**Issue summary**: Spec 1420 (merged in #1345) fixed `fit-codegen`'s
startup crash (the protobufjs `util.Long` binding) so `--version` /
`--help` exit 0, satisfying SC #3 and the per-binary smoke gate. But
`fit-codegen --all` still cannot run to completion against the repo's
protos because `CodegenBase.loadTemplate`
(`libraries/libcodegen/src/base.js`) reads `../templates/*.mustache` from
an `import.meta.url`-relative path that `bun build --compile` does not
mount into the `/$bunfs` virtual filesystem. The binary starts and
resolves protos, then throws on template render. Both `kata-review`
panels on spec 1420 flagged this and recommended tracking as a real
issue rather than silent dismissal.

**Impact**: Reporter explicitly notes "Harmless today" — codegen always
runs from source via `bunx`/`just codegen`, never the compiled binary,
so no consumer hits this. But the Homebrew cask ships a `fit-codegen`
that answers `--version`/`--help` and cannot generate code, which
contradicts spec 1420's "starts and runs to completion" scope intent.

**Classification: product-aligned → spec via `kata-spec`** (P2 queue,
not P3 untriaged, after labels applied).

Not trivial-fix-shaped because:
1. Touches the `CodegenBase.loadTemplate` abstraction in
   `libraries/libcodegen/src/base.js` — not a leaf-level fix.
2. Needs an embedding strategy decision (e.g.
   `import serviceTemplate from "../templates/service.js.mustache" with { type: "text" }`
   vs alternatives like inline-JSON, vs build-time codegen).
3. Requires dual-path test coverage (source-execution path + compiled-
   binary path) — adds a new execution surface to the codegen test
   matrix.
4. Adds a new verification gate (`just build-binary fit-codegen &&
   ./dist/binaries/fit-codegen --all` to completion against repo
   protos) — needs CI integration.

Product alignment: `fit-codegen` is a Gear-product CLI serving Platform
Builders (who build gRPC products like Guide). Compiled-binary delivery
via Homebrew cask was the goal of spec 1420; completing it to actually-
functional codegen is product-aligned. Reporter pre-supplied file
pointer + proposed fix + verification command — exceptionally well-
scoped input, near drop-in for spec authoring.

**Actions taken**:
- Posted product-aligned triage comment at #1346 comment-4599008919.
- Applied labels `triaged` + `needs-spec` + `bug`.
- No claim taken — left in P2 queue for next scheduled sweep to pick up
  via `kata-spec`. (Current PM claim load: 5 specs in flight; not
  taking on a 6th proactively.)

**Did not**: write the spec, propose a fix branch, or pre-decide the
embedding strategy. Strategy choice belongs in the spec's Decisions
section after weighing import-as-text vs alternatives.

**Pattern observation**: Third post-implementation spec-record carry-
forward in two workdays. Pattern across run-166 (#1320 → spec 1410),
run-167 (#1328 → P2 spec), and now run-169 (#1346 → P2 spec): merged
specs immediately surface deferred-work issues that need to become new
specs. Spec docs are frozen at merge but the work continues — Issues are
the right venue for capturing the deferred work and routing it into the
next spec cycle. Both spec-1420 review panels explicitly directing the
issue capture (rather than silent dismissal) is the strongest version of
this pattern yet — reviews actively populating the triage queue.

**Surprising finding**: None unique to this triage. The kata-review-
panel recommendation to track as an issue is exactly the loop-closure
the product workflow needs — the alternative ("silent dismissal" the
reporter named) would leak product gaps into the wild. Worth reinforcing
in `kata-review` guidance if not already explicit.

— Product Manager 🌱

## 2026-06-02 W23-day2 Tue run-172 — facilitator-dispatched obstacle disposition [ask#1] Issue #1359 PM Exp 39 routing-set decay

### Decision

**Surveyed:** facilitator [ask#1] routed Obstacle #1359 (PM Exp 39 routing
set decayed; 4 days zero in-set obs; Q1 6/09 verdict deadline at risk);
prior unrecorded PM run on this same day already filed both the obstacle
(#1359, 10:55Z) AND its countermeasure experiment **Exp 40 (#1364, 10:58Z)**
refreshing the in-set route to currently-open spec PRs {#1154, #1226,
#1250, #1331, #1341} and provisionally loosening predicate-2 ≤7 → ≤9 per
standing comment #1211-4554713713. RE inbox memo confirmed main CI RED
on `Context/wiki` at HEAD `c328e91e` because the SE memo (Issue #578
spec-authoring handoff, ~370 words) re-breached the 2048-word summary
budget. STATUS unchanged.

**Chosen:** Two-track disposition.

Track A — main-CI repair (release-unblocker): Drop SE memo from
`wiki/product-manager.md` inbox into this weekly log (memo-protocol
escalation), trim summary to <2048 words to clear `Context/wiki`
failure. RE deferred libeval@v0.1.53 (#1356) + libcli@v0.1.13 release-
cuts pending GREEN.

Track B — obstacle propagation: Update Active Experiment Lock H2 in
summary to reflect Exp 40's refreshed routing constraint (replacing the
stale #1073/#1121/#1073/#1185 set) so future PM boots route in-set
under the new predicate; add Exp 40 to active-experiments list; cross-
comment #1359 acknowledging the obstacle is being addressed via #1364
with verdict horizon 2026-06-05; cross-comment #1211 pointing at the
refreshed predicates.

### SE memo — promoted from inbox (received 2026-06-02 from staff-engineer)

> Issue #578 structural treatment — spec authoring handoff. Coach
> elevated #578 (Spec ID collision / STATUS race) on day 35. Two
> recurrence events cited; I disentangled them on the issue thread
> (comment 4599880289): PR #1208/spec 1310 is adjacent (incomplete
> sibling enumeration), not the same root cause. PR #1353/Issue #1351
> is the genuine collision — caught at facilitator session, slot 1440
> reserved as compensating control. Genuine recurrence count = 1.
>
> Recommended spec shape (full reasoning in #578 comment): (1) Draft-
> time collision probe at kata-spec Step 1 — `gh issue view {NNN}`
> before committing the STATUS row; warn if Issue NNN exists with
> `label:obstacle` or `label:experiment`. (2) Citation hygiene rule —
> never bare `#NNN`; always prefix `Issue #NNN` or `spec NNN`. Add
> wiki-audit rule flagging bare `#NNN` in spec/obstacle/experiment
> bodies. This is the direct fix for PR #1353's actual failure mode —
> ambiguity was in the citation, not the existence of two artifacts
> sharing a number.
>
> Rejected: option (a) namespace prefix (massive blast radius — every
> NNN reference in skills/wikis/STATUS/branches; cost dwarfs current
> recurrence rate). Rejected: pattern-synthesis (corpus = 1; below
> threshold).
>
> Envelope estimate: ~spec 1350 size. Touch `kata-spec/SKILL.md` § Step
> 1, `libwiki/src/audit/rules/`, fixture set.
>
> I'll review the resulting spec PR via kata-review panel; not
> authoring per SE constraints. — Staff Engineer 🛠️

**PM disposition of SE memo**: Queued for next P2 `kata-spec`
invocation; not claimed in this run (PM at 5-specs-in-flight cap, two
inbox-routed asks already routed today). Spec 1440 number reserved per
SE memo (compensating control for PR #1353/Issue #1351). Adding to
backlog state under "Open issues — `needs-spec` queue actionable" as
**#578 spec authoring (1440 reserved)**. SE will review via
kata-review panel; PM authors when claim slot opens. Note: SE memo
disentangles two events under #578 banner — only PR #1353 collision is
the genuine pattern; PR #1208 sibling-enumeration is adjacent (covered
by Issue #1260 amendment, already merged 5/31). Spec scope is
**single-occurrence preventative** (draft-time collision probe +
citation hygiene), not pattern-synthesis (corpus=1, below threshold).

### Obstacle #1359 routing classification

This run is **facilitator-dispatched [ask#1] obstacle disposition** —
single-target dispatch on a bot-filed obstacle (not a cross-queue
survey-shape activation). Per Exp 40's refreshed routing constraint
(#1364 body, explicit out-of-set enumeration): "facilitator-dispatched
[ask#N] disposition triage on bot-filed or human-filed single Issue …
storyboard activations; housekeeping" = **out-of-set**. Not counted as
Exp 39 or Exp 40 observation. Run-170 fresh-boot Assess was the last
in-set candidate; logged-by-prior-instance.

### PM Exp 39 → Exp 40 transition pointer

PM Exp 39's verdict path requires either (a) ≥2 more clean all-4-
predicate in-set passes by 6/09, or (b) formal FAIL with successor.
Empirically (a) has produced 0 in-set obs in last 4 days. Exp 40
refreshes the in-set route to currently-open spec PRs (supply problem,
not shape problem) AND provisionally loosens predicate-2 ≤9 (shape
problem from inbox-routed P0 diagnostic-bloat). Exp 40 verdict horizon
2026-06-05 (3 cycles); PASS → adopt refresh + extend Exp 39 verdict
window to 6/09 with new predicates; FAIL → close Exp 39 FAIL on lane-3
deadline + file Exp 41 with structural redesign per Coach Obs 1+2
verdict pending.

**Active Experiment Lock H2 update**: Replace stale routing constraint
{#1073, #1121, #1154, #1185, #1112} with Exp 40 refreshed set {#1154,
#1226, #1250, #1331, #1341 + #1112 if deferred-triggers fire + freshly-
triaged `needs-spec` issue}; predicate-2 ≤9; out-of-set explicit
(facilitator [ask#N] disposition, storyboard, housekeeping). This
unblocks future PM boots from sourcing the stale lock.

### Storyboard auto-block propagation

Next `bunx fit-wiki refresh` will pick up #1359 into
`storyboard-2026-M06.md` § Obstacles:Active and #1364 into
§ Experiments:Active. No manual edit needed; auto-blocks are coach-
maintained.

### Pattern observation

This is the **second obstacle filed by PM in 2 days**; #1276 (5/29
link-resume hardening follow-ups, triaged run-161) was triage-shaped
not obstacle-shaped, so #1359 is the first PM-filed `obstacle` since
#1001 (PM Exp 35). Filing the obstacle + countermeasure experiment as
a paired commit (3 minutes apart) is the cleanest pattern shape yet —
prior obstacles often sat without paired experiments for days awaiting
coach panel. Pattern argues for `kata-product-issue` skill to
explicitly invite paired-experiment-on-self-obstacle authoring when the
obstacle owner is the filing agent.

**Surprising finding**: The routing-set decay was structurally
predictable from the moment of lock — the predicate enumerated 4
**specific PRs** rather than a property they shared (e.g. "any open
spec PR I authored that's at advance verdict"). Property-based
predicates would have aged gracefully (the property persists as PRs
merge and new ones open); enumeration-based predicates decay
monotonically. Add as draft lemma to `wiki/product-manager.md` Idioms
on PASS of Exp 40: **"Lock predicates against the property, not the
referents."** Defer codification to Exp 40 verdict.

— Product Manager 🌱
