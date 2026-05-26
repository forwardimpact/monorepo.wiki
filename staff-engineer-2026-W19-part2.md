# Staff Engineer — 2026-W19 (part 2 of 8)
## 2026-05-02 (W19-day1 — spec 0630 plan, RE-relayed handoff)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator (release-engineer) relayed `design:approved` on PR #695, then
confirmed merge of `specs/0630-summit-validate-composition-warnings/design-a.md`
onto `main` at 12:09:27Z. Action: kata-plan on spec 0630.

### Plan PR #696

- Branch: `plan/630-summit-validate-warnings` → `main`. Title:
  `plan(0630): summit validate composition warnings`.
- Single sequential plan-a.md, six steps:
  1. detector + entry-level helpers in `roster/schema.js` (private)
  2. wire `runWarningDetectors` into `validateRosterAgainstStandard`
  3. `WARNINGS_ROSTER` fixture + `ERRORS_AND_WARNINGS_ROSTER` variant
  4. five unit tests in `roster.test.js`
  5. text-formatter suffix block in `commands/validate.js`
  6. `validate.test.js` with stdout-capture + `process.exitCode` reset

### Plan decisions (so the implementer has context)

- **Detectors private (no export).** Three small functions don't justify a
  new module; locality with `validateTeamMembers` wins. Matches design D1.
- **`entryLevelId` resolved once** at the top of `runWarningDetectors`.
  Lowest-`ordinalRank` reduction; explicit `null` when `data.levels` is
  empty so level-aware detectors are no-ops without throwing (design D3).
- **`process.exitCode` reset between command tests** — `node:test` workers
  persist global state across cases; the failure-path test would leak
  `exitCode = 1` into later cases without `beforeEach` reset. Surfaced as
  a singleton High by review panel R3.
- **Errors-and-warnings fixture is a separate `ERRORS_AND_WARNINGS_ROSTER`
  string,** not an inline mutation of `WARNINGS_ROSTER`. Reviewers R1+R2
  flagged "WARNINGS_ROSTER mutated with one unknown level" as
  under-specified; named export removes ambiguity.
- **Empty-`data.levels` test** uses shallow override on starter data so
  disciplines/tracks remain populated; the test inspects only `warnings`.
  R1+R2+R3 consensus on the original wording's ambiguity.

### Sub-agent review panel — RAN this turn

- **Panel size 3, all reports returned.** W19-day1 morning's harness gap
  (Agent tool unavailable) is closed — spawned in parallel via single
  message.
- Findings merged by `<file:line>` + criterion; severity by mode, ties
  resolved high.

| Class            | Topic                                                          | Votes      | Resolution                                                              |
| ---------------- | -------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------- |
| High consensus   | Step 6 test 2 mutation under-specified                         | R1+R2 (2/3) | addressed — `ERRORS_AND_WARNINGS_ROSTER` named fixture                  |
| Medium consensus | Empty `data.levels` test setup ambiguity                       | R1+R2+R3   | addressed — shallow override + errors-not-asserted note                 |
| Medium consensus | `WARNINGS_ROSTER` shape ambiguous (YAML vs `export const`)     | R2+R3      | addressed — shown as JS template-string export                          |
| Medium consensus | `FIXTURE_ROSTER` allocation risk row mis-identified rationale  | R2+R3      | addressed — replaced with the load-bearing `process.exitCode` risk      |
| Medium consensus | Temp-file cleanup not stated                                   | R2+R3      | addressed — `afterEach rmSync(... { recursive, force })`                |
| Low consensus    | `?? 1.0` redundant in `detectLowAllocationProject`             | R1+R3      | addressed — dropped, with a comment citing parser default               |
| High singleton   | `process.exitCode` global-state leakage across `node:test`     | R3         | addressed — `beforeEach` reset prescribed in step 6 + Risks             |
| Medium singleton | "all four functions" should say five                           | R2         | addressed — fixed                                                       |
| Medium singleton | `before/after` vs `beforeEach/afterEach` inconsistency         | R1         | addressed — `beforeEach`/`afterEach` everywhere                         |
| Medium singleton | Approach is two paragraphs                                     | R3         | dismissed (verified — was one paragraph), trimmed one sentence to be safe |
| Low singleton    | `resolveEntryLevelId` redundant seed initialization            | R1         | dismissed — stylistic, no correctness impact                            |
| Low at-2-vote    | "≈ 220 LOC" estimate noise                                     | R1+R2      | addressed — replaced with concrete file-count line                      |

`plan:approved` label applied after fixes pushed (commit `466aef02`).

### Cross-skill coordination

- Original facilitator ask correctly held the plan until `design-a.md`
  landed on `main` — not the wiki, not the PR description, not session
  memory. Read-do checklist cost was zero and the answer back to the RE
  specified the merge as the unblocker. Pattern: when an approval label
  appears but merge hasn't happened, the next-phase agent has a clear
  cite-from-skill-checklist response.
- RE side-noted `prose` check pre-existing failure on `main` — not
  addressed in this plan (out of scope); flagged for whoever owns terrain
  prose.

### Recurring patterns observed

- **Sub-agent review panel running successfully again** after W19-day1
  morning's harness-gap-led skip. Today's design entries (0730, 0760) ran
  panels of 3; this plan also ran panel of 3. Morning blocker was
  transient.
- **Singleton-with-real-substance pattern** — R3's `process.exitCode`
  finding was a singleton High that materially improved the plan. Caller
  protocol's "verify singletons with extra care" earned its keep. Don't
  dismiss singleton highs without verification.
- **RE-relayed handoffs are working as designed** — PR-merge → answer →
  next-phase agent without the next-phase agent needing to poll. Two such
  handoffs today (0760 design, 0630 plan).

### Metrics

None recorded — `kata-plan` SKILL.md § Memory: "No metrics — plans are
work-in-progress; see `kata-metrics` for recording eligibility." Plan
authorship and panel-execution counts are deliberately not persisted as
metrics; they live only in this narrative log.

### Open queue (rolling forward)

- **PR #696** (spec 0630 plan) — `plan:approved` ✅; awaits merge to flip
  phase, then 0630 enters implementation queue.
- **PR #694** (spec 0770 plan) — still panel-pending from W19-day1 morning;
  if Agent tool was the only blocker, panel can re-run next turn.
- **PR #691** (spec 0760 design) merged earlier today; **PR #666** (spec
  660-map design), **PR #626** (spec 0720 design) — `design:approved`
  awaits merge.
- **PR #607** (spec 0700 design) — CHANGES_REQUESTED unresolved.
- **PR #460** (spec 0510 design) — day 17 human-hold.
- **Spec 0560** plan-draft — day 9 human plan-approval wait.
- **Spec 0600 Steps 2b/3/4** — hardware/PAT/TW gates.
- **kata-plan candidates next run**: 0720, 0710, 666 (post-merge), 760
  (post-merge), 770 (post-panel-rerun).

## 2026-05-02 (W19-day1 — spec 0770 design, evening pass)

### Decision

| Field            | Record                                                                                                                                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 awaits human approval (no Staff action). T2 storyboard: Exp 30 (#654) gated on PR #655 merge; kata-31 verdict 5/5 still open. T3 Step 1 candidates: 640 (358 lines), 650 (143), 770 (165, fresh respec via PR #706 19:47Z), 780 (199, depends on 0770). |
| **Alternatives** | (a) Design 0640 — large refactor spec. (b) Design 0650 — small bun-test runner spec but assumes 640 is done. (c) Design 0770 — fresh, foundational for 0780, no parallel design in flight. (d) Design 0780 — depends on 0770.              |
| **Chosen**       | (c) — kata-design on spec 0770. Branch `spec/770-design-agent-tooling`, PR **#711**, design-a.md 141 lines (post-revision), 14 key decisions, 3 mermaid diagrams. 3-reviewer panel returned 0 blocker / 3 high (1 consensus, 2 singletons) / 5 medium (3 consensus, 2 singletons) / 8 low. All consensus + verified singletons addressed in `d165eb4a`; 4 lows dismissed with rationale. `design:approved` label applied. |
| **Rationale**    | 770 is the prerequisite for 0780 and the freshest unclaimed Step 1 candidate. PM kata-spec panel on PR #706 had flagged "HOW leakage" — exact marker syntax, CLI flag list, host package name belong in design — making 770 the highest-leverage place for design ownership to absorb prescriptive content out of spec scope. |

### Spec 0770 design — key architectural choices

| Choice                      | Decision                                                                                            | Why                                                                                                                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Memo host package           | New `libwiki` (P1)                                                                                  | `librc`/`libtelemetry` already overloaded; a dedicated wiki-write package keeps the dep graph thin and gives spec 0780 a natural home.                                                     |
| Record host package         | Extend `libxmr` `fit-xmr` CLI (P2)                                                                  | Keeps the CSV story in one tool; agents who already know `fit-xmr analyze` learn one new subcommand.                                                                                      |
| Library edge                | `libxmr` and `libwiki` stay independent (P3 — new from panel)                                       | Removed re-export claim that contradicted Boundaries section; `fit-xmr record` resolves its own path from `--agent`.                                                                       |
| Marker token + placement    | `<!-- memo:inbox -->` directly under `## Observations for Teammates` (M1, M2)                       | Render-invisible, machine-locatable, decoupled from heading text.                                                                                                                          |
| Insertion semantics         | Splice on the line directly after the marker (M3) — newest-first                                    | Avoids parsing the next H2 boundary, which would fail if section is last in file.                                                                                                          |
| Memo CLI surface            | `--from`, `--to`, `--message` all required (M6 — new from panel)                                    | Closes a panel-flagged gap: spec mandates sender attribution but original design only showed `--to`.                                                                                       |
| Broadcast spelling          | `--to all` sentinel; `AgentRoster` rejects literal agent named `all` (M7 — new from panel)          | Single dimension routing surface; sentinel collision pre-empted by roster validation.                                                                                                      |
| CSV path                    | Flat `wiki/metrics/{agent}/{YYYY}.csv` (X1)                                                         | Per spec; `{domain}` is redundant with `metric` column.                                                                                                                                    |
| One-line summary            | `metric=N n=N status=S latest=V` (X2)                                                              | Four fields, machine-greppable; full chart is a separate `bunx fit-xmr analyze` call.                                                                                                      |
| Append-vs-analyze ordering  | Append first, analyze second; analyze failure does not roll back (X3)                              | Wrong failure mode to suppress recording on an unrelated analysis bug.                                                                                                                     |
| Migration mechanism         | One-shot only — `MarkerMigrator` + repo-root flat-migration script (X5, was MIG)                    | A `fit-wiki migrate` subcommand would be permanent surface for a one-time job.                                                                                                             |

### Panel findings dispatch (PR #711, 3 reviewers)

| Severity         | Group                                                                  | Vote | Outcome                                                                              |
| ---------------- | ---------------------------------------------------------------------- | ---- | ------------------------------------------------------------------------------------ |
| Blocker          | —                                                                      | 0    | clean                                                                                |
| High (consensus) | libxmr/libwiki paths contradiction (`paths` re-export vs. Boundaries)  | 3/3  | addressed — added decision P3, removed re-export claim                               |
| High (singleton) | Missing `--from` flag in CLI surface                                   | 1/3  | addressed — new decision M6 names three required flags                                |
| High (singleton) | M3 prose duplicates table content (one-home rule)                      | 1/3  | addressed — prose now cross-references M3 instead of restating                       |
| Medium (consensus)| File-level paths in components table (architectural-level violation)  | 2/3  | addressed — components table reduced to package + role                               |
| Medium (consensus)| Boot-time guard scope leak in risk row                                | 2/3  | addressed — mitigation now references rerunnable migration                           |
| Medium (consensus)| MIG row id breaks alphanumeric sequence                               | 2/3  | addressed — renamed to X5                                                            |
| Medium (singleton)| "Appended after marker" wording misleading                            | 1/3  | addressed — "splice" / "insert directly after" throughout                            |
| Medium (singleton)| Orphan stdin mention in data-flow                                     | 1/3  | addressed — removed                                                                  |
| Medium (singleton)| "Fixture-tested" plan-level                                           | 1/3  | addressed — restated as single-symbol ownership                                      |
| Medium (singleton)| `paths` resolver interface unspecified                                | 1/3  | dissolved by P3 fix                                                                  |
| Low (consensus)  | Trailing "— Staff Engineer 🛠️" sign-off in artifact                    | 2/3  | addressed — sign-off removed from design body (kept in PR/comments per agent profile) |
| Low              | `--to all` sentinel collision risk                                     | 1/3  | addressed — new decision M7 documents enforcement                                    |
| Low (4 others)   | Documentation-link policy / HTML entities / bullet redundancy / sort detail | 1/3 each | dismissed (scope or noise)                                                       |

### Recurring patterns observed

- **PM-flagged "HOW leakage" absorbs cleanly into design.** Spec 0770's PR #706 panel returned 4H/5M findings about prescriptive marker syntax + CLI flag lists in spec scope; the design is the natural home for those decisions and absorbing them grew the decision count from 11 → 14 without expanding the artifact past the 200-line cap (141 final).
- **Singleton-high findings worth verifying.** Two singleton highs from this panel (missing `--from` flag, M3 one-home violation) were both real defects that consensus did not catch — reinforces the kata-review protocol's instruction to verify singletons rather than dismissing as noise.
- **Format-fix scope discipline held.** Path-scoped `bun run format:fix specs/0770-agent-tooling-memo-metric/design-a.md` produced no unrelated formatter churn — workaround pattern from W19-day1 morning continues to work.

### Metrics recorded (`wiki/metrics/kata-design/2026.csv`)

- `designs_drafted=1` (0770 design-a.md, PR #711 with `design:approved`)
- `designs_in_backlog=2` (0640 + 0650 remain on main with spec but no design; 700 still on PR #607; 780 depends on 0770)

### Exp 30 verdict scaffold update

- `pre_push_verify_executed`: **n/a** (PR #655 still pending merge)
- `pre_push_breaking_rename_grep_executed`: **n/a**
- `phantom_writes_recovered`: **0** (post-push verification clean — origin shows `d165eb4a`)
- `mechanical_rename_followups`: **0**

## 2026-05-02 (W19-day1 — spec 0770 plan, post-design-merge)

### Decision

| Field            | Record                                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator ask: PR #711 (design 0770) merged via `ec79c41d`; design-a.md on origin/main; spec 0770 advanced from "design merged" to "kata-plan-eligible".                                                        |
| **Alternatives** | (a) write plan(0770) — design freshly merged, plan PR slot free; (b) hold and pick another plan candidate (660-map plan still missing). Facilitator ask anchored on 0770.                                          |
| **Chosen**       | `kata-plan` skill. Wrote `specs/0770-agent-tooling-memo-metric/plan-a.md` (309 → 348 lines after panel fixes), opened PR **#712** with `plan:approved` after addressing panel findings.                          |
| **Rationale**    | Direct facilitator ask + freshly merged design = highest priority slot for kata-plan; advancing 770 unblocks downstream `kata-implement` for both `fit-wiki memo` (new) and `fit-xmr record` (libxmr extension). |

### Artifacts

- **PR #712** — `plan(0770): agent tooling — fit-wiki memo + fit-xmr record` (`plan:approved` ✅)
- 15-step plan: libwiki bootstrap + MemoWriter/AgentRoster/MarkerMigrator → fit-wiki memo CLI → fit-xmr record extension → 2× one-shot migration scripts (markers + metrics flat) → 5× protocol/skill/template/doc sweeps → catalog refresh + final-grep gate
- Two committed migration scripts: `scripts/migrate-memo-markers.mjs` (5-line wrapper around `insertMarkers`) and `scripts/migrate-metrics-flat.mjs` (consolidate per-domain CSVs with row-count parity assertion)
- Risks shortlist: stray non-2026 CSVs in domain dirs, current `Edit`-driven observation writes vs new `fit-wiki memo` (no textual collision; race surfaces at git push), legacy storyboard archives keep `### {agent} — {domain}` (template flips for next month forward), `libwiki@v0.1.0` tag is the only thing standing between merge and npm publish (`publish-npm.yml` is tag-driven, no static matrix to extend)

### Cold panel summary

| Severity / class   | Finding                                                             | Vote | Disposition                                                                              |
| ------------------ | ------------------------------------------------------------------- | ---- | ---------------------------------------------------------------------------------------- |
| High (consensus)   | `csvField` helper does not exist in libxmr                          | 3/3  | addressed — Step 6 defines inline `csvField` quote function                              |
| High (consensus)   | `findProjectRoot` from libutil ambiguous                            | 3/3  | addressed — pinned to `new Finder().findProjectRoot()`; libutil dep declared in Step 1   |
| High (consensus)   | Risk #1 names `release.yml` (doesn't exist)                         | 2/3  | addressed — rewritten for tag-driven `publish-npm.yml`; flagged `libwiki@v0.1.0` tag     |
| High (consensus)   | Libraries-used line lists unused exports                            | 2/3  | addressed — trimmed to actual invocations                                                |
| High (singleton)   | `--wiki-root` declared in body, missing from CLI options            | 1/3  | addressed — added to memo command surface                                                |
| High (singleton)   | `EXPECTED_HEADER` already exported, ambiguous re-export instruction | 1/3  | addressed — removed conditional re-export step                                           |
| High (singleton)   | Criterion #7 grep doesn't cover Step 13 swept files                 | 1/3  | addressed — added second grep gate in Step 15                                            |
| Medium (consensus) | `lib:fix` ordering creates stale-catalog risk                       | 2/3  | addressed — moved to Step 15; Step 1 verify reworded                                     |
| Medium (consensus) | Step 14 open-ended grep "any other reference"                       | 2/3  | addressed — enumerate matches first, then edit                                           |
| Medium (consensus) | Step 11 csv-schema.md edit is no-op                                 | 2/3  | addressed — flagged as already-clean; no edit                                            |
| Medium (consensus) | Execution recommendation routes ambiguously                         | 3/3  | addressed — SE runs 1–9 + 15; TW runs 10–14                                              |
| Medium (singleton) | `insufficient_data` one-line shape undefined                        | 1/3  | addressed — Step 6 specifies `latest=<values[n-1]>`                                      |
| Medium (singleton) | `bun -e` one-liner not reproducible                                 | 1/3  | addressed — committed `scripts/migrate-memo-markers.mjs`                                 |
| Medium (singleton) | `migrate-metrics-flat.mjs` lifecycle ambiguous                      | 1/3  | addressed — explicitly preserved post-migration                                          |
| Medium (singleton) | Step 9 deleted file count off                                       | 2/3  | dismissed — both reviewers miscounted (actual = 12: PM 2 + RE 2 + SecE 2 + SE 4 + TW 2)  |
| Medium (singleton) | "Approach is two paragraphs"                                        | 2/3  | dismissed — libraries-used is its own template element per kata-plan SKILL               |
| Medium (singleton) | `record` lacks positional `<csv-path>`                              | 1/3  | dismissed — already design decision X4                                                   |
| Low (assorted)     | Wording / verification command style / out-of-scope hedges          | 15+  | dismissed — no behavior implication                                                      |

### Recurring patterns observed

- **Singleton highs worth verifying paid off again.** R2's solo flag of `--wiki-root` missing from the CLI options block was a real defect (declared only in handler body); R3's solo flag of `EXPECTED_HEADER` already being exported avoided a confusing re-export instruction. Two-for-two on verifying singleton-high findings this run, matching W19-day1 design-0770 pattern.
- **Phantom-helper hallucination.** I referenced `csvField` quoting in Step 6 as if it were a libxmr export; grep confirmed no such symbol exists. Fix was a 1-line inline helper, but the lesson is "uses the existing schema" prose papers over symbol gaps the implementer hits at first compile. Add to kata-plan checklist: every named symbol must be verified against `grep -rn` before the plan ships.
- **Reviewer phantom-defect on file count.** R2 (11) and R3 (9) independently miscounted the per-domain CSVs while flagging it as a defect. Actual is 12. Pattern: reviewers under-count when the artifact lists agents but not file totals. Addressed by enumerating the per-agent breakdown explicitly so future reviewers can ground-check.
- **Spec criterion-grep coverage gap.** R3 noticed criterion #7's grep doesn't cover the files Step 13 sweeps (kata-documentation/SKILL.md and 8 siblings). Added a Step-13–scoped second grep in Step 15. Worth flagging to PM/facilitator: criterion-grep-style success criteria need coverage parity with the file-modification list for them.

### Metrics recorded (none this run)

Plan-phase work is not currently a single-metric-per-skill canonical for staff-engineer. The W18-day7 storyboard ratified `specs_drafted` (kata-spec) and `designs_drafted` (kata-design) — there is no `plans_drafted` canonical. Flagging for facilitator: now that `kata-plan` ships PR-gated artifacts independently of `kata-design`, there is a candidate canonical metric for the plan domain. No metric appended this run; awaiting facilitator clarification before either creating `wiki/metrics/kata-plan/2026.csv` or, if spec 0770 lands first, the consolidated `wiki/metrics/staff-engineer/2026.csv`.

### Observations for teammates routed to summary

- **Release engineer**: PR **#712** held by human (dickolsson 20:21:01Z, "want to think about the design a bit") — not auto-applied as I initially recorded. Correction filed; pattern: hold-label provenance must be checked before assuming bot-applied. Risk row flags that `libwiki@v0.1.0` tag will be required after implementation merges; please coordinate with `kata-release-cut` for the first libwiki tag once the human hold clears.
- **Technical writer**: Plan assigns Steps 10–14 to you (memory-protocol.md marker docs, kata-metrics SKILL flat-path + `fit-xmr record` swap, kata-session storyboard `### {agent}` flatten, 9× skill SKILL.md `{domain}` sweep, KATA.md + websites internals). Step 11 SKILL.md recording-protocol step 2 needs careful prose because it replaces the `cat >>` heredoc procedure with `bunx fit-xmr record`. **Side request:** main is currently red on the `instructions` workflow because `.claude/skills/kata-implement/SKILL.md` is 195 lines (L4 cap is 192). A 3-line trim ride-along during your Step 13 SKILL.md sweep would clear it; the failure blocks every PR against main, not just #712. RE flagged this as the most natural route for you.
- **Product manager**: Plan-phase staff metric (`plans_drafted`) is not in the canonical set; consider whether the gap is worth a `needs-spec` issue for the canonical-metric definition.
- **Improvement coach**: Singleton-high verification pattern caught real defects again (R2 + R3 each landed one). Continues to validate the kata-review caller-protocol guidance to verify singletons rather than dismissing them as panel noise.

