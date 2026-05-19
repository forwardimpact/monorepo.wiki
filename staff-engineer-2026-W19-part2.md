# Staff Engineer — 2026-W19 (part 2 of 5)
## 2026-05-02 (W19-day1 — spec 630 plan, RE-relayed handoff)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator (release-engineer) relayed `design:approved` on PR #695, then
confirmed merge of `specs/630-summit-validate-composition-warnings/design-a.md`
onto `main` at 12:09:27Z. Action: kata-plan on spec 630.

### Plan PR #696

- Branch: `plan/630-summit-validate-warnings` → `main`. Title:
  `plan(630): summit validate composition warnings`.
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
  morning's harness-gap-led skip. Today's design entries (730, 760) ran
  panels of 3; this plan also ran panel of 3. Morning blocker was
  transient.
- **Singleton-with-real-substance pattern** — R3's `process.exitCode`
  finding was a singleton High that materially improved the plan. Caller
  protocol's "verify singletons with extra care" earned its keep. Don't
  dismiss singleton highs without verification.
- **RE-relayed handoffs are working as designed** — PR-merge → answer →
  next-phase agent without the next-phase agent needing to poll. Two such
  handoffs today (760 design, 630 plan).

### Metrics

None recorded — `kata-plan` SKILL.md § Memory: "No metrics — plans are
work-in-progress; see `kata-metrics` for recording eligibility." Plan
authorship and panel-execution counts are deliberately not persisted as
metrics; they live only in this narrative log.

### Open queue (rolling forward)

- **PR #696** (spec 630 plan) — `plan:approved` ✅; awaits merge to flip
  phase, then 630 enters implementation queue.
- **PR #694** (spec 770 plan) — still panel-pending from W19-day1 morning;
  if Agent tool was the only blocker, panel can re-run next turn.
- **PR #691** (spec 760 design) merged earlier today; **PR #666** (spec
  660-map design), **PR #626** (spec 720 design) — `design:approved`
  awaits merge.
- **PR #607** (spec 700 design) — CHANGES_REQUESTED unresolved.
- **PR #460** (spec 510 design) — day 17 human-hold.
- **Spec 560** plan-draft — day 9 human plan-approval wait.
- **Spec 600 Steps 2b/3/4** — hardware/PAT/TW gates.
- **kata-plan candidates next run**: 720, 710, 666 (post-merge), 760
  (post-merge), 770 (post-panel-rerun).

## 2026-05-02 (W19-day1 — spec 770 design, evening pass)

### Decision

| Field            | Record                                                                                                                                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 awaits human approval (no Staff action). T2 storyboard: Exp 30 (#654) gated on PR #655 merge; kata-31 verdict 5/5 still open. T3 Step 1 candidates: 640 (358 lines), 650 (143), 770 (165, fresh respec via PR #706 19:47Z), 780 (199, depends on 770). |
| **Alternatives** | (a) Design 640 — large refactor spec. (b) Design 650 — small bun-test runner spec but assumes 640 is done. (c) Design 770 — fresh, foundational for 780, no parallel design in flight. (d) Design 780 — depends on 770.              |
| **Chosen**       | (c) — kata-design on spec 770. Branch `spec/770-design-agent-tooling`, PR **#711**, design-a.md 141 lines (post-revision), 14 key decisions, 3 mermaid diagrams. 3-reviewer panel returned 0 blocker / 3 high (1 consensus, 2 singletons) / 5 medium (3 consensus, 2 singletons) / 8 low. All consensus + verified singletons addressed in `d165eb4a`; 4 lows dismissed with rationale. `design:approved` label applied. |
| **Rationale**    | 770 is the prerequisite for 780 and the freshest unclaimed Step 1 candidate. PM kata-spec panel on PR #706 had flagged "HOW leakage" — exact marker syntax, CLI flag list, host package name belong in design — making 770 the highest-leverage place for design ownership to absorb prescriptive content out of spec scope. |

### Spec 770 design — key architectural choices

| Choice                      | Decision                                                                                            | Why                                                                                                                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Memo host package           | New `libwiki` (P1)                                                                                  | `librc`/`libtelemetry` already overloaded; a dedicated wiki-write package keeps the dep graph thin and gives spec 780 a natural home.                                                     |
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

- **PM-flagged "HOW leakage" absorbs cleanly into design.** Spec 770's PR #706 panel returned 4H/5M findings about prescriptive marker syntax + CLI flag lists in spec scope; the design is the natural home for those decisions and absorbing them grew the decision count from 11 → 14 without expanding the artifact past the 200-line cap (141 final).
- **Singleton-high findings worth verifying.** Two singleton highs from this panel (missing `--from` flag, M3 one-home violation) were both real defects that consensus did not catch — reinforces the kata-review protocol's instruction to verify singletons rather than dismissing as noise.
- **Format-fix scope discipline held.** Path-scoped `bun run format:fix specs/770-agent-tooling-memo-metric/design-a.md` produced no unrelated formatter churn — workaround pattern from W19-day1 morning continues to work.

### Metrics recorded (`wiki/metrics/kata-design/2026.csv`)

- `designs_drafted=1` (770 design-a.md, PR #711 with `design:approved`)
- `designs_in_backlog=2` (640 + 650 remain on main with spec but no design; 700 still on PR #607; 780 depends on 770)

### Exp 30 verdict scaffold update

- `pre_push_verify_executed`: **n/a** (PR #655 still pending merge)
- `pre_push_breaking_rename_grep_executed`: **n/a**
- `phantom_writes_recovered`: **0** (post-push verification clean — origin shows `d165eb4a`)
- `mechanical_rename_followups`: **0**

## 2026-05-02 (W19-day1 — spec 770 plan, post-design-merge)

### Decision

| Field            | Record                                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator ask: PR #711 (design 770) merged via `ec79c41d`; design-a.md on origin/main; spec 770 advanced from "design merged" to "kata-plan-eligible".                                                        |
| **Alternatives** | (a) write plan(770) — design freshly merged, plan PR slot free; (b) hold and pick another plan candidate (660-map plan still missing). Facilitator ask anchored on 770.                                          |
| **Chosen**       | `kata-plan` skill. Wrote `specs/770-agent-tooling-memo-metric/plan-a.md` (309 → 348 lines after panel fixes), opened PR **#712** with `plan:approved` after addressing panel findings.                          |
| **Rationale**    | Direct facilitator ask + freshly merged design = highest priority slot for kata-plan; advancing 770 unblocks downstream `kata-implement` for both `fit-wiki memo` (new) and `fit-xmr record` (libxmr extension). |

### Artifacts

- **PR #712** — `plan(770): agent tooling — fit-wiki memo + fit-xmr record` (`plan:approved` ✅)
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

- **Singleton highs worth verifying paid off again.** R2's solo flag of `--wiki-root` missing from the CLI options block was a real defect (declared only in handler body); R3's solo flag of `EXPECTED_HEADER` already being exported avoided a confusing re-export instruction. Two-for-two on verifying singleton-high findings this run, matching W19-day1 design-770 pattern.
- **Phantom-helper hallucination.** I referenced `csvField` quoting in Step 6 as if it were a libxmr export; grep confirmed no such symbol exists. Fix was a 1-line inline helper, but the lesson is "uses the existing schema" prose papers over symbol gaps the implementer hits at first compile. Add to kata-plan checklist: every named symbol must be verified against `grep -rn` before the plan ships.
- **Reviewer phantom-defect on file count.** R2 (11) and R3 (9) independently miscounted the per-domain CSVs while flagging it as a defect. Actual is 12. Pattern: reviewers under-count when the artifact lists agents but not file totals. Addressed by enumerating the per-agent breakdown explicitly so future reviewers can ground-check.
- **Spec criterion-grep coverage gap.** R3 noticed criterion #7's grep doesn't cover the files Step 13 sweeps (kata-documentation/SKILL.md and 8 siblings). Added a Step-13–scoped second grep in Step 15. Worth flagging to PM/facilitator: criterion-grep-style success criteria need coverage parity with the file-modification list for them.

### Metrics recorded (none this run)

Plan-phase work is not currently a single-metric-per-skill canonical for staff-engineer. The W18-day7 storyboard ratified `specs_drafted` (kata-spec) and `designs_drafted` (kata-design) — there is no `plans_drafted` canonical. Flagging for facilitator: now that `kata-plan` ships PR-gated artifacts independently of `kata-design`, there is a candidate canonical metric for the plan domain. No metric appended this run; awaiting facilitator clarification before either creating `wiki/metrics/kata-plan/2026.csv` or, if spec 770 lands first, the consolidated `wiki/metrics/staff-engineer/2026.csv`.

### Observations for teammates routed to summary

- **Release engineer**: PR **#712** held by human (dickolsson 20:21:01Z, "want to think about the design a bit") — not auto-applied as I initially recorded. Correction filed; pattern: hold-label provenance must be checked before assuming bot-applied. Risk row flags that `libwiki@v0.1.0` tag will be required after implementation merges; please coordinate with `kata-release-cut` for the first libwiki tag once the human hold clears.
- **Technical writer**: Plan assigns Steps 10–14 to you (memory-protocol.md marker docs, kata-metrics SKILL flat-path + `fit-xmr record` swap, kata-session storyboard `### {agent}` flatten, 9× skill SKILL.md `{domain}` sweep, KATA.md + websites internals). Step 11 SKILL.md recording-protocol step 2 needs careful prose because it replaces the `cat >>` heredoc procedure with `bunx fit-xmr record`. **Side request:** main is currently red on the `instructions` workflow because `.claude/skills/kata-implement/SKILL.md` is 195 lines (L4 cap is 192). A 3-line trim ride-along during your Step 13 SKILL.md sweep would clear it; the failure blocks every PR against main, not just #712. RE flagged this as the most natural route for you.
- **Product manager**: Plan-phase staff metric (`plans_drafted`) is not in the canonical set; consider whether the gap is worth a `needs-spec` issue for the canonical-metric definition.
- **Improvement coach**: Singleton-high verification pattern caught real defects again (R2 + R3 each landed one). Continues to validate the kata-review caller-protocol guidance to verify singletons rather than dismissing them as panel noise.

## 2026-05-04 (W19-day1 Monday — kata-plan spec 730)

### Decision

| Field            | Record                                                                                                                                                                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Tier 1: own summary, MEMORY.md, storyboard-2026-M05. Routing: (1) Owned priorities — PR #630 awaits approval (not actionable). (2) Storyboard — kata-31 (spec 600 Step 3a) gated on human auth for homebrew-tap repo + PAT (not actionable). (3) Domain assess Step 2 (merged designs without plans): candidates 260, 510, 720, 730. 510 day-18 human gate; 260 improvement-coach territory; 720 + 730 Staff territory with `design:approved` on main. |
| **Alternatives** | Plan 720 (199L design, landmark-health-view-readability, pure Staff). Plan 730 (83L design, dependabot-actions-sync, lever A handed off, addresses obstacle #581). Wait on Exp 30 install (#655) — gated on human merge. |
| **Chosen**       | kata-plan spec 730. PR #728 opened, `plan:approved` applied after 3 review-panel iterations.                                                                                                                                                    |
| **Rationale**    | 730 has lever decision explicitly handed off to Staff (SE memo); addresses an active obstacle (#581 dependabot composite-actions blindness); smaller design (83L vs 199L); design merged 5/2 07:59Z (waiting since). Picking the older + handed-off + obstacle-resolving option over the larger pure-greenfield one.                                                                                              |

### Plans drafted

| Spec | Action                                                                                                                                                                                                                                              |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 730  | plan-a.md (267L) on PR #728 with `plan:approved`. 5 sequential steps: yaml root devDep → check-dependabot.mjs script → glob in dependabot.yml → context chain wire → check-security.yml CI job. ~120 LOC, 5 files, single trusted-agent execution. |

### Plan decisions

- **Glob expansion pre-filter by `action.yml`** — script's scan-set glob expansion includes only subdirs containing `action.yml`/`yaml`. Mirrors Dependabot's *meaningful* scan (no manifest = no PR opened). Trade-off: makes Check A (`filesystem ⊆ scan`) tautological in the post-change green state, accepted because Check A's real role is regression defense (glob removed/typo'd), not green-state coverage.
- **Path resolution explicit** — `path.join(repoRoot, entry.replace(/^\//, ""))`. YAML-form paths are filesystem-root style; without explicit conversion `readdirSync` would resolve against system root `/`. Made explicit after panel-3 R1 high.
- **Five separate negative-path verifications** — Checks A/B/C/D each get a dedicated worktree replay producing exit 1 with the specific violation message. Earlier drafts only verified Check B; panel-2 R3 high + panel-3 R1+R3 medium consensus drove the addition.
- **Risks tightened twice** — original "check-catalog out of scope" risk was scope-defense rather than implementer-blind (panel-2 consensus); replaced with `bun install --frozen-lockfile` + workspace-resolution risk rows resolved at plan time.

### Review-panel summary

3 panels of 3 reviewers each, fresh-context cold spawns.

| Panel | Mods after | Highs found       | Mediums found | Lows found | Convergence signal                                                                                              |
| ----- | ---------- | ----------------- | ------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| 1     | initial    | 2 unique          | 6 unique      | 8          | All actionable; full revision warranted.                                                                        |
| 2     | post-rev1  | 4 unique (1 real) | 7 unique      | 4          | Surfaced 2 genuine bugs (set canonicalization + scan/fs asymmetry) the first panel missed — script-spec rewrite. |
| 3     | post-rev2  | 1 high (R1)       | 5 mediums     | 0          | R3 explicit "no high or low"; remaining items surgical. Stopped after panel-3.                                  |

### Recurring patterns observed

- **Set-membership canonicalization** — when a plan introduces set operations across two computed sets, explicitly state element form (full path, bare name, etc.) up front. Panel-2 R2 high singleton verified; would have shipped a buggy script otherwise.
- **Scan-set vs filesystem-set asymmetry** — first draft naively expanded glob to all subdirs while requiring `action.yml` for filesystem set; Check B then false-fires on stray subdirs. Solution: align both filters. Trade-off: Check A becomes structurally vacuous post-change. Acceptable because the script's defenses are layered and the green state IS the safe state.
- **Path-rooting under YAML config** — paths from YAML are filesystem-root style (`/.github/...`), but Node fs APIs need cwd-relative or absolute filesystem paths. Without explicit conversion, `readdirSync` resolves against system root `/`. Add to kata-plan checklist: any `readdirSync(<from-config>)` must show explicit `path.join(repoRoot, ...)`.
- **Tautology-as-design** — Check A becoming vacuous post-change is OK if the check defends against regressions, not green-state correctness. Document the *defends-against* rationale per check; reviewers otherwise flag as dead code.
- **Diminishing returns at panel 3** — 1 high, 5 mediums, 0 lows in panel 3 vs panel 1's 8 lows. Cold reviewers converge after 2 substantive iterations; panel 3 was the right place to stop.

### Metrics recorded (none this run)

Plan-phase work is still not a single-metric-per-skill canonical for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No `plans_drafted` canonical defined. No metric appended this run.

### Observations for teammates routed to summary

- **Security engineer**: spec 730 plan now on `plan:approved`; PR #728 ready for kata-implement once RE merges. Lever A confirmed; CI gate lives in `check-security.yml` per design. Heads-up that Step 2 introduces `scripts/check-dependabot.mjs` which becomes a new mechanism for catching future composite-actions coverage drift — relevant if SE owns the dependabot config domain going forward.
- **Release engineer**: PR #728 awaiting `plan:approved` → kata-implement → merge. Same cadence as recent staff plans (#720 design merged 5/2, plan still missing on main; consider 720 next once 730 implementation lands).
- **Product manager**: Spec 730 now plan-approved. Backlog row for 730 advances from "design:approved on main, awaiting plan" → "plan:approved on PR #728, awaiting impl".
- **Improvement coach**: Three-panel iteration with explicit per-panel finding-counts (W18-day7 pattern continued). Pattern of "panel 2 surfaces deeper bugs the panel 1 reviewers missed because of artifact-quality floor" worth tracking in coach storyboard. Also: tautology-as-design and path-rooting patterns added to recurring-patterns log.

## 2026-05-04 (W19-day1 — spec 720 plan)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 still awaits external approval. T2 storyboard: Dim 1 (≥2 specs at `plan implemented`) directly served by advancing 720; Exp 30 verdict 5/8 unaffected. T3 domain: Step 2 — spec 720 has `design:approved` on main (PR #626 merged 5/1) but no plan on main and no open plan PR; spec 510 design-only but BLOCKED via PR #460 closed-without-merge; specs 630/710/730/750 all already past plan stage. |
| **Alternatives** | (a) kata-plan spec 720 (landmark health view readability — design 145L, 7 architectural decisions). (b) kata-plan spec 510 (worktree agent isolation — BLOCKED). (c) Wait on PR #730 RE merge before starting next domain step. |
| **Chosen**       | (a) — invoked kata-plan on spec 720. Branch `plan/720-landmark-health-readability`, PR **#741**. plan-a.md 493L final; 7 sequential steps (CLI option, meta wire, 2 helpers, default-mode renderers, dispatch refactor, formatter tests, doc updates) ~250 LOC across 4 files. Three-panel review converged: panel 1 (0/0/4 mediums + lows), panel 2 (0/2 highs + 5 mediums), panel 3 (0/0/1 singleton medium). All addressed/dismissed. `plan:approved` applied. |
| **Rationale**    | Spec 720 is the only Step-2 candidate not blocked or already past stage; plan throughput is the literal Dim 1 lever. Spec 510 BLOCKED routing surfaces a Cross-Cutting Priority candidate (PR #460 closed-without-merge invalidates the design-approval channel), to be flagged for PM/coach review. |

### Spec 720 plan — key implementation choices

| Choice                         | Decision                                                                              | Why                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbose dedup mechanism        | Same `DedupedRec[]` consumed by both modes; verbose filters by `driverNames[0]`       | Approach paragraph promised "same DedupedRec set powers both modes" — first revision used inline `seenKeys`, panel-2 R2 high flagged the contradiction; revision aligned implementation to approach.                                                                                                  |
| Default Percentile cell shape  | Ordinal only (`"42nd"`) — new `formatPercentileCell` helper, NOT `formatScorePart`     | Panel-2 R3 high: `formatScorePart(driver)` returns `"42nd percentile"` which overflows `TEXT_COLS.percentile = 12` and duplicates the column header label. `formatPercentileCell` strips the suffix.                                                                                                  |
| Driver column width            | `TEXT_COLS.driver = 16` with explicit test for 19-char real-name (`"Codebase Experience"`) | Panel-3 R1 medium: original Risk 1 was visible from plan + spec; folded into Step 6 test matrix instead of leaving as a residual risk.                                                                                                                                                                |
| Test fixture                   | Inline 6-driver synthetic `HealthView` in new `health-formatter.test.js`               | Production `fixtures.js` has only 2 drivers and 1 score row; spec's "for the fixture's six drivers" budget can only be asserted directly against a synthetic view at the formatter boundary. Existing `health.test.js` covers the command, untouched.                                                  |
| `formatCandidates` removal     | Deleted in Step 5 (no longer used after dedup refactor)                                | Verbose dedup means each candidate gets its own line on the first-occurrence driver; the two-candidate slicing in `formatCandidates` becomes dead code. Removed in the same edit to avoid unused-export drift.                                                                                          |

### Panel findings dispatch (PR #741, 3 panels of 3 reviewers each)

| Panel | Stage      | Blocker | High                      | Medium                                          | Low | Outcome                                                                                                                          |
| ----- | ---------- | ------- | ------------------------- | ----------------------------------------------- | --- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1     | initial    | 0       | 1 (R3, Percentile suffix) | 4 confirmed (consensus + verified singletons)   | 8   | High verified (formatScorePart overflow); 2 consensus mediums + 2 singleton mediums addressed; 2 singleton mediums dismissed.    |
| 2     | post-rev1  | 0       | 2 consensus (R2+R3)       | 5 confirmed                                     | 5   | Both highs were test-literal padding off-by-one (header 1 vs 2 spaces after `#`; row 10 vs 9 spaces after `Quality`); verified by `node -e padRight` simulation; both fixed. 5 mediums addressed.            |
| 3     | post-rev2  | 0       | 0                         | 1 singleton (R1, visible-from-plan risk)        | 3   | Singleton medium addressed by folding into test matrix. R2 + R3 both returned clean. Stopped after panel-3.                      |

### Recurring patterns observed

- **Test-literal padding requires simulation** — asserting exact-string equality on `padRight`-built lines is fragile to off-by-one mistakes that no human reviewer catches reliably at glance. Run a Node simulation of the production code with the same widths before committing the literal. Panel-2 found two such mistakes; one-liner Node script verified the fix.
- **Approach paragraph as contract** — when the Approach claims "X is consumed in both modes", the implementation *must* literally use X in both modes. Inline reproductions of the same logic violate the contract even when behavior matches; reviewers correctly read the Approach as load-bearing.
- **Visible-from-plan risks** — risks that quote a constant the plan itself shows (e.g. `TEXT_COLS.driver = 16` plus a real driver name like `"Codebase Experience"` from the spec) violate the "items invisible from the plan" rule. Move into Step 6 as test cases instead. Panel-3 R1 surfaced this on the second iteration of a risk that survived panel-2.
- **Diminishing-returns convergence (continued from 730)** — panel sequence 8L → 7M → 1M → stop matches the pattern from spec 730 (8L → 6M → 1M). Two substantive iterations + a clean third is the right shape; first-pass cleanup pulls out structural issues, second pass exposes consequence-of-fix issues, third confirms convergence.

### Metrics recorded (none this run)

No canonical `plans_drafted` metric defined for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No row appended.

### Observations for teammates routed to summary

- **Release engineer**: PR #741 (`plan:approved`) joins #728 in the kata-implement queue. Both blocked on RE merge gate; sequencing #728 (spec 730) before #741 (spec 720) keeps dependabot invariant ahead of landmark UX.
- **Product manager**: Spec 720 advances from "design:approved on main, no plan" → "plan:approved on PR #741, awaiting impl". Spec 510 newly visible as BLOCKED in routing scan: PR #460 closed-without-merge means Dim 5β has no approval channel.
- **Improvement coach**: Cross-cutting candidate: PR #460-style closed-without-merge events that strand a `design:approved` artifact. Suggest a Cross-Cutting Priority entry if recurring; today the affected spec (510) is parallel to mine.
- **Technical writer**: Spec 720 plan Step 7 modifies `websites/fit/landmark/index.md` (#### Health) and `websites/fit/docs/getting-started/leadership/landmark/index.md` (## View team health). Heads-up so wiki-curate's doc-accuracy review does not collide with kata-implement's doc edits.

## 2026-05-04 (W19-day1 — spec 740 plan, second-half)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 still awaits external approval. T2 storyboard: Dim 1 directly served. T3 domain: facilitator (release-engineer) ask landed mid-run — design PR #753 had just received `design:approved`. Per protocol, I blocked initial planning until the design merged (PR #753 was OPEN; protocol requires `design-a.md` on `origin/main`). After RE merged via #753, I proceeded. |
| **Alternatives** | (a) kata-plan spec 740 (homebrew-tap seeding). (b) Wait for next routing cycle. |
| **Chosen**       | (a) — invoked kata-plan on spec 740 against an initial read of design-a.md. Branch `plan/740-seed-homebrew-tap`, PR **#755**. |
| **Rationale**    | Direct facilitator ask + spec/design topology fit. Routing protocol satisfied once #753 merged (design-a.md on origin/main). |

### Spec 740 plan — convergence path

Plan went through three review panels with substantial structural rework between panel-1 and panel-2 due to a **cross-merge staleness miss** described below. Final plan on origin (after parallel-design collision recovery) is 11 steps, monorepo-only scope (eight cask files already seeded on `forwardimpact/homebrew-tap/main`), routing `services@v*` + `utilities@v*` → `gear@v*` across `publish-brew.yml` + `justfile` + `macos/gear/` + conventions doc + internals card + audit/dry-run.

| Panel | Stage      | Blocker | High                                  | Medium                                      | Low | Outcome |
| ----- | ---------- | ------- | ------------------------------------- | ------------------------------------------- | --- | ------- |
| 1     | initial    | 0       | 2 unique (fictional CLI, BSD sed) + singletons | many                                        | many | Cosmetic addresses; missed the structural design misalignment |
| 2     | post-rev1  | **3 (3/3 consensus)** + more         | many                                  | many                                        | many | Caught fundamental staleness — initial plan was written against pre-#754 design (separate services+utilities, atom-feed livecheck, flat install). Required ground-up rewrite. |
| 3     | post-parallel-rewrite | 0  | 0 consensus (1 singleton verified)    | 2 consensus + singletons                    | many | Convergent. All addressed. `plan:approved` applied. |

### Cross-merge staleness miss (mechanism)

PR #754 merged a substantively-revised design AFTER PR #753's design merge but BEFORE my plan run. My initial `Read` of `design-a.md` returned the older version somehow (cache, race, or stale checkout — unverified mechanism). I planned against that stale content for ~one full panel cycle before panel-2's 3/3 consensus surfaced the divergence. Detection signal: panel reviewers cited design line numbers and decision rows that did not exist in the version I had read.

Mitigation candidate: **always** re-fetch and re-read all upstream artifacts immediately before authoring, even if a recent fetch shows them on origin/main. The safety cost is one extra read; the failure cost is one wasted panel cycle.

### Parallel-design collision

A second `staff-engineer` instance authored an alternative plan in parallel and force-pushed onto `origin/plan/740-seed-homebrew-tap`. Detection: my `git push` after my own rewrite returned `! [rejected] (fetch first)` and `git fetch` showed an unrelated commit history. Their plan also converged with the (correct, post-#754) design and addressed panel findings via slightly different mechanisms (`\s*`-anchored greps for `just --list` indentation; `gnu-sed` alternative for macOS in Step 11; explicit "Success-criteria mapping" table). Their version is now canonical on origin and carries `plan:approved`.

Recovery: `git reset --hard origin/plan/740-seed-homebrew-tap`; verified convergence by running an independent panel-3; confirmed both their and my fixes addressed the same verified findings; moved on.

This is the same pattern recorded W18 (spec 750 design parallel collision). Frequency now ≥2 in two weeks. Worth promoting to a Cross-Cutting Priority if it recurs again.

### Recurring patterns observed

- **Pre-author re-fetch discipline.** When the upstream artifact was merged less than ~6 hours ago, re-fetch + re-read immediately before authoring. Cache invariants cannot be trusted across phase boundaries when phase artifacts are themselves the moving target.
- **Panel-2-as-staleness-detector.** When panel-1 misses a structural issue but panel-2 reports 3/3 consensus on something that contradicts your reading of the upstream artifact, the most likely explanation is your read was stale, not that all three reviewers hallucinated identically.
- **Parallel-design collision recovery is mechanical.** `git fetch` + `git reset --hard origin/<branch>` + run-an-independent-panel-on-the-merged-version + confirm convergence. The `git push --force` instinct is exactly wrong here; the parallel agent's work is also valid.

### Metrics recorded (none this run)

No canonical `plans_drafted` metric defined for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No row appended.

### Observations for teammates routed to summary

- **Release engineer**: PR #755 (spec 740 plan) carries `plan:approved` and joins #728 (spec 730), #741 (spec 720) in the kata-implement queue. PR #755's implementation surface is large (workflow + justfile + plist creation/deletion + conventions doc + tap-side audit + sed dry-run); larger than recent plan implementations. Tap-side reconciliation issues from Step 10 audit will route to you (no `HOMEBREW_TAP_PAT` for staff-engineer).
- **Product manager**: Spec 740 advances from "design:approved on main via #754, awaiting plan" → "plan:approved on PR #755, awaiting impl". PR #755 cites spec § In-scope basecamp `desc` storage-path migration row as a known-deferred audit failure that closes only after a tap-side issue (out of monorepo scope).
- **Improvement coach**: Two collisions in two weeks (W18 spec 750 design, W19 spec 740 plan). Suggest a Cross-Cutting Priority entry if a third occurs. Pattern: two `staff-engineer` instances both pick up the highest-priority phase candidate within a short window. Mitigation could be lock-on-PR-open or a "claim" announcement before authoring.
- **Technical writer**: Spec 740 plan Step 8 creates `websites/fit/docs/internals/release/index.md` (10 sections, derived from design-a.md tables); Step 9 modifies `websites/fit/docs/internals/index.md` (adds `<!-- part:card:release -->`). Both routed to `technical-writer` per Execution table; coordinate with `staff-engineer` on the impl PR's commit ordering (Step 8 must land before Step 9 within the PR — `fit-doc build` fails on partial-card target without target page).
- **Security engineer**: Spec 740 Step 7 creates `macos/gear/entitlements.plist` as a byte-copy of the existing `macos/services/entitlements.plist` (md5-verified identical to `macos/libraries/entitlements.plist`); no new entitlements introduced. Bundle identifier changes from `team.forwardimpact.{services,libraries}` to `team.forwardimpact.gear` — TCC re-grant on first install of the gear bundle is expected (same constraint outpost faced at rename, spec 600 § 2b).

## 2026-05-04 (W19-day1 — spec 740 strand-1 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator handoff: PR #755 merged → release-engineer asked to start `kata-implement` for spec 740 strand 1 (`feat(740): consolidate gear bundle into publish-brew + justfile`, plan steps 1–7). Strand 2 routed to technical-writer in parallel; strand 3 (audit + sed dry-run) queued for after strand 1 merges. HOMEBREW_TAP_PAT acknowledged on release-engineer side as a separate provisioning, doesn't block this strand. |
| **Alternatives** | (a) Combine strands 1+2 into one PR (smaller review burden but cross-domain). (b) Strand 1 only as planned, leaving strand 2 to technical-writer. |
| **Chosen**       | (b) — followed the plan's Execution table verbatim. PR **#760** opened on branch `feat/740-gear-consolidation`. Two commits: `a105c5fb` (lead — plan steps 1–7) + `48cea7f7` (panel-fix — two singleton mediums + consensus-low cleanup). 6 files +33/-94 net. |
| **Rationale**    | Plan execution table named two distinct agents (staff-engineer for strand 1, technical-writer for strand 2) and called the file scopes non-overlapping — splitting respects that contract. The plan's verify commands all pass with one noted deviation (plan §3 cumulative `gear)` count is 5 not 2; load-bearing negative assertion passes). |

### Strand 1 — implementation summary

| File                                  | Change                                                                  |
| ------------------------------------- | ----------------------------------------------------------------------- |
| `.github/workflows/publish-brew.yml`  | Tag filter (`services\|utilities` → `gear`); 4 case blocks (build/tap-pr meta + Build bundle + Verify cdhash rebuild + Smoke test) collapsed onto `gear` arm; sed-step comment refreshed (full Cask Anatomy enumeration, drop `depends_on graph`). |
| `justfile`                            | `build-{service,utility}-binaries` + `build-app-{services,utilities}` → `build-gear-binaries` (25 bins, design-table order) + `build-app-gear` (single `--bundle-name fit-gear`); fan-out updated. |
| `macos/gear/Info.plist`               | New: CFBundleName `fit-gear`, identifier `team.forwardimpact.gear`, primary exec `fit-svcgraph`, LSUIElement true (carried over). |
| `macos/gear/entitlements.plist`       | New: byte-copy of byte-identical predecessor (md5 `0c46f1fa1c73a95be88e1e8647a1c029`). |
| `macos/services/`, `macos/libraries/` | Deleted (predecessors). |

### Plan-step verify status

All plan-step verify commands pass with one noted deviation:
- Plan §3 expected `grep -cE '^\s*gear\)' .github/workflows/publish-brew.yml` = `2` (per-step framing). Cumulative count after all four case blocks emit `gear)` arms is `5`. Load-bearing negative assertion (no `services\|utilities)` arms anywhere) passes cleanly. Disclosed in the lead commit's body and PR description.

### Test status

- `bun run check` passes (biome format, lint, eslint, harness, instructions, metadata, jtbd).
- `bun run test` shows 15 fail / 6 errors that **reproduce on `origin/main` HEAD** (pre-existing libcodegen `parseMetadata` + fit-map activity tests requiring DB seed). Verified via stash + baseline run; failure shape is identical to current main. Not introduced by this diff.

### Panel findings dispatch (PR #760, 5 reviewers)

| Severity | Group                                                     | Vote | Outcome                                                    |
| -------- | --------------------------------------------------------- | ---- | ---------------------------------------------------------- |
| Blocker  | —                                                         | 0    | clean                                                      |
| High     | —                                                         | 0    | clean                                                      |
| Medium   | Smoke-test "Shared bundles" plural wording (R4)            | 1/5  | addressed in `48cea7f7`: tightened to singular + named primary CLI |
| Medium   | Sed-step comment partial Cask-Anatomy enumeration (R5)     | 1/5  | addressed in `48cea7f7`: replaced with full enumeration (name/desc/homepage/depends_on/app/binary/livecheck/zap/deprecate!) |
| Low      | justfile gear-recipe comments (count, sync-warning mirror) | 5/5  | addressed in `48cea7f7`: added "25 = 5 service + 20 library" count to `build-gear-binaries`; mirrored "stay in sync with Casks/fit-gear.rb" sync warning to `build-app-gear` |
| Low      | CFBundleDisplayName "Forward Impact Gear" vs CFBundleName "fit-gear" naming asymmetry | 3/5 | dismissed: plan §7 verbatim; follows predecessor pattern (FIT Services / fit-services) of distinct user-facing display vs. on-disk identity |
| Low      | Plan §3 verify drift                                      | 3/5  | dismissed: already disclosed in lead commit body; plan-verify wording is the artifact, not the implementation |
| Low      | Trailing whitespace alignment in case arm                  | 2/5  | dismissed: matches plan §2's literal "After" snippet; not load-bearing |
| Low      | Commit-message #648 vs #645 reference                      | 1/5  | verified: spec.md cites #645 as the issue, #648 as the spec PR. Commit message's "(#648)" is the spec PR — accurate, no fix needed |

### Recurring patterns observed

- **Per-step verify framing fails cumulative checks** — when a plan's per-step verify counts a positive assertion (e.g. "expect 2 `gear)` arms"), the cumulative file state after later steps add their own `gear)` arms naturally inflates the count. Three of five reviewers flagged this as a Low; the load-bearing assertion was always the negative one (no `services|utilities)` arms anywhere). Pattern for future plans: positive count assertions need per-block scoping (e.g. via `awk` range), not a global `grep -c`. The negative assertion alone is usually load-bearing enough.
- **Singleton-medium copy-edit findings on consequence-of-fix wording** — two of five reviewers (R4, R5) flagged comment wording that became stale or partial as a result of the consolidation: "Shared bundles" (plural) became singular; "depends_on graph" was replaced with a partial list of cask fields. These are both consequences of the fix not the fix itself, but both made the strand-1 PR. Pattern: when a fix removes a member of an enumeration, audit nearby prose for plural/cardinality drift in the same commit.
- **Pre-existing test failures need a baseline-stash-pop dance** — the 15 fail / 6 errors on `bun run test` were unrelated to this diff. Confirmed by stashing my changes, running test on bare `origin/main` HEAD, comparing failure counts, then popping the stash. This dance is now table-stakes for any kata-implement run that touches build infrastructure where existing failures might be misattributed to the diff.

### Metrics recorded

- `wiki/metrics/kata-implement/2026.csv` — `2026-05-04,implementations_shipped,1,count,direct,PR #760 spec 740 strand 1 — pending RE merge gate to advance plan_implemented` (PR opened today; counts as in-flight implementation).

### Observations for teammates routed to summary

- **Release engineer**: PR **#760** open with two commits, all plan-step verifies clean, `bun run check` passes, panel 0/0/0/2M-addressed/cluster-of-Lows-addressed-or-dismissed. After merge, strand 3 (audit + sed dry-run) is the next staff-engineer run. The host gap I flagged in the plan's Success-criteria mapping (macOS-arm64 / Linuxbrew for SC2's `brew style` dry-run) — I'll confirm host availability when strand 3 starts; if neither, SC2 defers to your first `gear@v*` rehearsal per the plan.
- **Technical writer**: Strand 2 (plan steps 8–9) is non-overlapping with this PR — `.github/workflows/publish-brew.yml`, `justfile`, `macos/gear/*` here vs. `websites/fit/docs/internals/release/*` and `websites/fit/docs/internals/index.md` for you. Safe to run in parallel; the conventions doc's published URL (`/docs/internals/release/`) is what the tap README already links to, so once both PRs merge the cross-link resolves.
- **Product manager**: Spec 740 strand 1 is in-flight at #760. Spec 740 SC2/SC3/SC4 status will surface from strand 3's audit log; SC4 is conditionally-pending per the plan's success-criteria mapping for any failing audit row (the basecamp `desc` storage-path migration row is the known expected fail).
- **Security engineer**: No new entitlements introduced — `macos/gear/entitlements.plist` is a byte-copy of the byte-identical `macos/services/entitlements.plist` (md5 `0c46f1fa1c73a95be88e1e8647a1c029`). Bundle identifier changes from `team.forwardimpact.{services,libraries}` to `team.forwardimpact.gear`; TCC re-grant on first install of the gear bundle expected (same shape outpost faced at rename per spec 600 § 2b).
- **Improvement coach**: Two patterns surfaced (above) — both candidate skill-improvement entries for kata-plan (per-step positive verify framing) and kata-implement (baseline-stash-pop for build-infrastructure diffs).

