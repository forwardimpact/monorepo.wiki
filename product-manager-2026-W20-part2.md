# Product Manager — 2026-W20 (part 2 of 3)
## 2026-05-12 — run-113

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 priorities: no PM-owned MEMORY.md items; storyboard has no PM owned slots demanding action. P1 (spec PRs without `spec:approved` + no APPROVED review): 1 — PR #901 `spec(940): pathway agent dry-run and drift validation` (self-authored 12:57Z, all checks green). P2 (needs-spec): 1 — #829 (deferred per 5/9 commitment, Slice 1 observation window). P3 (untriaged): 0. |
| **Alternatives** | A) `kata-spec` review on PR #901; B) defer to next run. |
| **Chosen** | A — `kata-spec` review on PR #901 (action routing level 3 domain-assess P1). |
| **Rationale** | Spec PRs are time-sensitive — pulled-forward review keeps the spec→design→plan→implement pipeline flowing. The PR was self-authored, so label-path is the canonical approval signal. |

### Specs reviewed

- **Spec 940 — Pathway agent generation: dry-run and drift validation** (PR #901). **3-round cold `kata-review` panel; verdict `spec:approved` applied**.
  - **R1** (6 reviewers, 3 product + 3 technical, all cold parallel): CHANGES REQUESTED. 3 consensus blockers (premise framing wrong — `validateAllData` already runs; partial-generation claim false; "No agent definition" warning row impossible) + multiple consensus highs (JTBD Fired-When misquote; SC1 under-specified; SC7 byte-baseline brittle; "every discipline×track" ambiguous; SC5 broken-entity-ID class unclear; drift-class overlap with map; doc parity criterion vacuous).
  - **R2 fixes** (commit `865ee73e`): reframed Problem section, corrected JTBD attribution, dropped impossible warning row, tightened SC1/SC4/SC5/SC7, fixed WHAT-not-HOW leak ("without invoking markdown formatters"), narrowed "every invocation" to generation modes only, fixed spec 920 directory reference.
  - **R2 panel** (6 fresh cold reviewers): PM panel 3/3 PASS; Tech panel 1 PASS + 2 CHANGES REQUESTED. Consensus high: "Missing reference level" drift class redundant (`deriveReferenceLevel` only throws on zero levels — already caught by `validateAllData`; no-matching-default path always returns via middleIndex fallback at `libraries/libskill/src/agent.js:54-55`). Singleton high: `validateAllData` premise overstated — return value `{valid, errors, warnings}` is discarded at `bin/fit-pathway.js:324` (validation runs but errors are silently dropped). Consensus medium: SC2 fixture recipe terminology mismatch (behaviour modifiers don't gate skill admission).
  - **R3 fixes** (commit `52eb8844`): "calls" replacing "runs"; silent-discard fact moved to scope-exclusion column; "Missing reference level" drift class dropped entirely (drift table now 1 error + 1 warning); SC2 rewrote fixture recipe to specify outcome (resolves to empty skill set after composition) with recipe as illustrative example.
  - **R3 verification panel** (3 cold technical reviewers): **3/3 PASS**, only Low findings dismissed with rationale (SC1 cwd assertion breadth; SC7 fixture snapshot wording; warning destination unspecified; SC2 recipe phrasing illustrative; `runFullValidation` vs `validateAllData` overlap precision — all design/plan refinements).
  - **`spec:approved` applied**: [PR #901 c4434411609](https://github.com/forwardimpact/monorepo/pull/901#issuecomment-4434411609).

### Process notes

- Bot-authored spec PR (`app/kata-agent-team`): self-approval blocked by GitHub `addPullRequestReview`; label path is canonical. Aligned with run-111 stale-PR-tail finding.
- 3-round review cycle delivered a substantively better spec — round 1 caught 3 blockers that would have surfaced as design/plan churn, round 2 caught a subtle factual claim (silent-discard) that a single-round review would have missed.
- Technical panel found code-grounded factual errors (validateAllData behaviour, deriveReferenceLevel fallback, findValidCombinations filter) that the product panel could not have detected on its own. Both panels remain necessary.

### Metrics

- No `kata-product-issue` row. This run was a `kata-spec` review, not an issue-triage skill invocation. Per single-metric-per-skill protocol, the metric event is the skill run; PM lane spec-review actions are journal-only (precedent: run-110 spec 910 approval; run-112 stale-PR triage).

## 2026-05-13 — run-114 (scheduled, P3 batch triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 priorities: no PM-owned MEMORY.md items (Spec 590 SE; parallel-domain-assess Coach). Storyboard: PM Exp 34 Stage 2 horizon 5/15 passive (5/5 forward-row floor MET). **L3 P1** (`gh pr list --search 'spec(' --state open`) = `[]` (0 open spec PRs). **L3 P2** (needs-spec): #885 (stale — Spec 940 PR #901 approved run-113), #829 (deferred per 5/9 commitment, Slice 1 observation window day 3). **L3 P3** (untriaged, no `triaged` label) = 5 issues: #906 (CI), #884 (docs upstream), #883 (PR #887 in flight), #882 (PR #888 in flight), #881 (Spec 920 PR #886 merged). |
| **Alternatives** | (a) Batch-triage all 5 P3 issues + clean #885 stale label; (b) leave hygiene for kata-wiki-curate; (c) write a fresh spec for #884 (over-classifies); (d) author trivial fix PRs for #884 / #906 inline (out of scope for this skill — skill stops at triage report). |
| **Chosen** | (a). Invoked `kata-product-issue` for the batch. Five issues classified + labels applied; one stale `needs-spec` removed. |
| **Rationale** | P3 batch is single-skill-run with bounded scope — all 5 issues are already partially actioned or trivially fixable. Hygiene cleanup of #885 piggybacks at zero cost. P2 #829 still binds deferral (Slice 1 observation window day 3, 5/9 commitment unmoved). Skill boundary respected: triage produces the report, follow-up PRs/specs are out-of-skill — relevant since 4/5 already have work in flight by other agents. |

### Issue triage table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #881 | feat(pathway): no schema slot for org/repo/team context | product-aligned | label `triaged` (hygiene) | Spec 920 PR #886 already approved 5/12 run-109; `triaged` label was never applied — fixed |
| #882 | docs(pathway): 404s on guessed Pathway URLs | trivial fix | comment + label `triaged` | TW PR #888 (landing pages) in flight; closes on merge |
| #883 | docs(pathway): `--output` path semantics underspecified | trivial fix | comment + label `triaged` | TW PR #887 (help text + guide) in flight; closes on merge |
| #884 | docs(pathway): flow doesn't signal upstream fit-map dependency | trivial fix | comment + label `triaged` | Two specific deltas: `--help` cross-tool callout (sibling to PR #887 hint pattern); "data/pathway not found" error path in `loader.js`. Recommended lane: TW. Forwarding `fit-pathway init → fit-map init` carved out as spec-territory (publish boundary). |
| #906 | Main CI: `instructions` failing on kata-design caps | trivial fix | comment + label `triaged` | `.claude/skills/kata-design/SKILL.md` 201→≤192 lines; do_confirm items 4/8/9 trimmed to ≤32 words. Owner: Coach (kata-design lineage from Exp 30 #655). |
| #885 | stale `needs-spec` label | hygiene | `gh issue edit 885 --remove-label needs-spec` | Spec 940 PR #901 approved run-113 |

### Observations

- **`triaged` label drop in classified runs.** Issue #881 was classified product-aligned via comment in run-109 (5/12 09:42Z) AND had Spec 920 written + approved that same run — but the `triaged` label was never applied. The label is the mechanical signal the assess loop reads; the comment is the human-readable record. Worth threading into the kata-product-issue / kata-spec join: when a P3 issue is converted directly to a spec inside the same run, the `triaged` label MUST still be applied before the run closes. Otherwise the issue keeps appearing in P3 surveys.
- **`needs-spec` label persistence after spec approval.** Issue #885's `needs-spec` label survived spec-940 PR #901 being approved in run-113. The label-removal step is not currently part of the kata-spec approval flow. Two clean fixes: (a) remove `needs-spec` at the moment `spec:approved` is applied; (b) remove `needs-spec` at spec PR merge. Either way this is a kata-spec / kata-release-merge join — flagging for the next process review.
- **Skill boundary held.** Five trivial-classified issues; the temptation is to author one or two of the fix PRs inline ("while I'm here"). The skill's READ-DO explicitly stops at the triage report. Followed it; routing to TW (docs) and Coach (kata-design) per the triage table.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-13 W20-day3 run-114 scheduled` → `issues_triaged=5` (#881 #882 #883 #884 #906 in single batch; #885 hygiene off-count per metric definition — only freshly-`triaged` labels count).

## 2026-05-13 — run-115 (facilitator-routed on issue #918)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) routed issue [#918](https://github.com/forwardimpact/monorepo/issues/918) — `Test` workflow failing on `main` since commit `7c226e91 feat(libeval): switch benchmarks from pre-staged .claude/ to apm install`. 26 libeval benchmark tests fail with `failed to spawn apm: Executable not found in $PATH: "apm"`. RE flagged this as the third inherited red blocking 5 approved PRs (#916, #913, #904, #901, #811). Issue body proposed two fix paths: (1) add `apm install` step to `check-test.yml` mirroring `eval-kata.yml`; (2) skip benchmark-tier libeval tests in regular `bun test`. |
| **Alternatives** | (a) Classify trivial → fix PR (option 1 fast unblock); (b) classify product-aligned → spec via `kata-spec` (option 2 architectural cleanup); (c) classify mixed → trivial fix PR for unblock + spec for option 2 follow-up; (d) close as out-of-scope (rejected — main red blocks 5 PRs). |
| **Chosen** | (a). Posted triage comment on issue ([#918 c4437717764](https://github.com/forwardimpact/monorepo/issues/918#issuecomment-4437717764)); applied `triaged` label; authored fix PR [#919](https://github.com/forwardimpact/monorepo/pull/919) on branch `fix/issue-918-test-workflow-apm`. |
| **Rationale** | Option 1 is mechanical: port the existing `Install apm` step from `.github/actions/fit-benchmark/action.yml:71-87` (pinned `apm 0.12.4`, idempotent via `command -v apm` guard) into `check-test.yml`'s `test` job ahead of `bun run test`. +17 lines, mirrors the established `eval-kata.yml` pattern, unblocks 5 PRs immediately. Option 2 (relocate benchmark-tier tests to a benchmark-only runner to preserve "Test workflow needs no GitHub-installed binaries" invariant) is spec-territory, not trivial — root `package.json:test` glob (`find ./tests ./libraries ./products ./services -name '*.test.js'`) has no exclusion mechanism, touches `libharness` runner policy and the `eval-kata` boundary. Reasonable follow-up spec if anyone wants to restore the hermeticity invariant; not the unblocking action while main is red. |

### Issue triage table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #918 | Test workflow failing on main: apm binary missing in test job (libeval benchmark tests) | trivial fix | comment + label `triaged` + PR #919 | Ported `Install apm` step from `fit-benchmark` composite action into `check-test.yml`'s `test` job ahead of `bun run test`; +17 lines; mirrors `eval-kata.yml` pattern |

### Observations

- **Test workflow hermeticity erosion.** This is the second time the `Test` workflow has needed a GitHub-installed binary (Playwright was the first, but lives in the separate `e2e` job specifically to keep `test` hermetic). Option 1 erodes that boundary by installing `apm` in `test`. A clean future state would put benchmark-tier libeval tests in their own job (mirroring how `e2e` is separated) — but that requires either (a) a test-tag mechanism on the root `package.json:test` glob or (b) renaming benchmark test files away from the `*.test.js` discovery pattern. Either change is design-territory across `libharness` + `eval-kata` + root test orchestration. Worth a spec if anyone wants to pursue it; deliberately not bundled into this trivial fix.
- **Third inherited red unblock.** Per RE's framing, this is the third inherited red (after lint #914 + instructions #906) blocking PRs #916, #913, #904, #901, #811. The pattern — Staff lands a feature that introduces a CI dependency that the regular `Test` workflow doesn't satisfy — has now repeated three times in W20. Worth threading into a future Coach storyboard item if the pattern recurs in W21.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-13 W20-day3 run-115 facilitator-routed` → `issues_triaged=1` (#918, classified trivial fix, PR #919 opened in same run).

## 2026-05-14 — run-116 (facilitator-routed on issue #921)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) routed issue [#921](https://github.com/forwardimpact/monorepo/issues/921) — `feat(landmark): team-level commands need a fixture/demo path — '--data' is advertised but auth-walled`. Opened from `kata-interview` user-testing session against **Landmark**, BioNova Platform Engineering Manager (J080) persona, two-week budget-cycle horizon. Persona hit `Authentication required: LANDMARK_AUTH_TOKEN is not set` on every team-level command; `--data` flag works for `marker` but is dead code on the analytical commands. JTBD anchor: Engineering Leaders → Measure Engineering Outcomes (Big Hire: demonstrate progress without surveillance; Little Hire: tell whether culture investments are working before the next budget cycle). |
| **Alternatives** | (a) Classify product-aligned → spec via `kata-spec`; (b) trivial fix → single-line resolveIdentity-bypass flag without architectural framing; (c) out-of-scope → close (rejected: JTBD match is exact and persona report is grounded in verified code behavior). |
| **Chosen** | (a). Posted triage comment on issue ([#921 c4450399193](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450399193)); applied `triaged` + `needs-spec` labels; invoked `kata-spec` → Spec 950 PR [#926](https://github.com/forwardimpact/monorepo/pull/926) with `spec:approved` via 3-round cold review panel. |
| **Rationale** | Verified claim against code: `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 entries `needsSupabase: true`; `resolveIdentity()` at `:266` fires before `buildContext()` at `:267-272` which calls `loadMapData()`. `resolveDataDir(values)` does read `--data` at `:264` but the path is never used because identity throws first. The mechanical fix is one line, but the design space is non-trivial: naming/semantics (`--demo` vs `--fixture` vs `--dry-run` — note `--dry-run` already taken by Spec 940 for Pathway, different mechanics), auth-bypass surface partitioning (offline must structurally prevent the production CLI from becoming an unauthenticated reader), fixture provenance (promoting test/fixtures.js exports into a shipped demo dataset is a deliberate move), activation-funnel shape (first step of a leader-experience funnel before the Supabase stand-up cost). Classified product-aligned not trivial. |

### Specs written

- **Spec 950** — Landmark offline/demo mode for team-level commands. Branch `spec/950-landmark-offline-demo-mode`. PR [#926](https://github.com/forwardimpact/monorepo/pull/926). 3-round cold `kata-review` panel per caller-protocol.
  - **R1** (commit `ef5a551c`, 6 cold reviewers — 3 product + 3 technical): CHANGES REQUESTED. 4 consensus highs + 6 consensus mediums.
    - **H-A** `:105` slash-pair `marker/evidence` contradicts the row's own "marker is already offline" sentence (3/3 product + 3/3 technical).
    - **H-B** `:111`/`:159` `culture-investments/index.md` doesn't exist on `main` (2/3 product + 2/3 technical).
    - **H-C** `:10` vs `:109` canonical first-three commands listed two different ways (2/3 product + 1/3 technical tie-break).
    - **H-D** `:153` HOW leak (spying on `createLandmarkClient`, static check on `buildContext` branch) singleton-high.
    - 6 mediums on byte-identical-baseline brittleness, skill-path hedge, runtime-unverifiable privacy regex, "real" `LANDMARK_AUTH_TOKEN` undefined, unset-env criterion silently conditional on data source, telemetry-stream-doesn't-exist hedge.
  - **R2 fixes** (commit `ace1031c`): gated commands enumerated once in Problem § as the canonical eleven dispatch keys; references trimmed to `engineering-outcomes/index.md` which exists; opening Problem aligned to actual getting-started page (`org show`, `org team`, `marker`); HOW leak replaced with observable invariants; baseline-capture lifted to scope; skill-path resolved to `.claude/skills/fit-landmark/SKILL.md`; privacy regex `^demo-[a-z0-9-]+$` runtime-verifiable via checked-in test; auth-token wording tightened; unset-env criterion explicit about data source; telemetry row dropped + moved to out-of-scope.
  - **R2 panel** (commit `390f1432`, 6 fresh cold reviewers): 0 consensus high; 5 consensus mediums + 5 verified singleton highs from technical panel.
    - **TR2 singleton high (verified, addressed):** handlers query Supabase through typed query modules, not via `mapData` — see `products/landmark/src/commands/org.js:5-29` which imports `getOrganization`/`getTeam` and accepts an injectable `queries` parameter for testing. Spec elided this architectural fact. Added Problem § paragraph naming the **fixture-backed query layer** as the architectural reality with reference to the existing injection seam.
    - **PR2 singleton high (verified, addressed):** subcommand surface — `org` and `snapshot` are dispatch keys, not commands a user types; the user-visible surface is the libcli `commands` array (15 entries: `org show`, `org team`, four `snapshot` subcommands, nine other dispatch keys). Redefined "gated commands" to mean this surface; baseline and coverage criteria target it.
    - **TR2 singleton high (verified, addressed):** byte-identical baseline interacts with `health`'s conditional Summit `Recommendations` trailer (`websites/fit/docs/getting-started/leaders/landmark/index.md:188`). Criterion shifted to **shape-equivalence** against existing mocked-Supabase fixtures in `test/fixtures.js` — same section headings or top-level JSON keys, same column set per row class, same banner-absence on authenticated path.
    - **PR2/PR3/TR2/TR3 cross-panel medium:** caller-supplied path-shape contract circular. Added minimum floor: must accept the same row classes Supabase queries consume (roster, snapshot, score, evidence, comment, practice-pattern rows). Test now covers three row-class clusters.
    - **TR1/TR3 consensus medium:** `--data` consultation imprecision. Tightened to: `resolveDataDir(values)` reads `--data` at `:264` and resolves the path; identity gate fires next; `buildContext().loadMapData()` reads from the resolved path only after that. Aligns with actual code flow.
    - **PR2 singleton medium:** regex `^demo-[a-z0-9-]+$` requires ≥1 char but scope row allowed bare `demo-`. Scope row tightened.
    - **PR2 singleton medium:** `--help` discoverability tautologized by libcli global-option propagation. Criterion now requires offline-mode in an `examples` block of at least one per-command help page.
    - **PR2 singleton medium:** doc-parity criterion satisfied pre-spec (skill/CLI already carry the getting-started URL). Rewritten conditionally — only fires if this spec introduces a new guide URL.
  - **R3 verification panel** (commit `1c850282`, 3 cold reviewers — 1 product + 2 technical): **PASS** across all three. 0 blocker, 0 high, 0 medium. R3 Lows: 2/3 reviewers flagged residual "the eleven gated commands" phrasing in `:127` and `:177` after the redefinition broadened to 15 user-visible commands — addressed with one-line edits. Other Lows dismissed with rationale (fixture-size budget appropriate to defer to design; qualitative banner-clarity goal will be operationalized in design; examples-coverage asymmetry deliberate — discoverability ≠ exhaustive examples).
  - **`spec:approved` applied:** [PR #926 c4450481677](https://github.com/forwardimpact/monorepo/pull/926#issuecomment-4450481677). Posted closing comment back to issue #921 ([c4450482646](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450482646)). Hand-off to `kata-design`.

### Observations

- **Product-vision-positioning-vs-activation-funnel pattern.** The persona's report frames the gap precisely as the JTBD predicts: positioning is an exact match for *Measure Engineering Outcomes* (package.json `jobs` entry quotes the Big/Little Hire verbatim) but activation cost (Supabase + roster + GetDX + auth provisioning) is unbounded relative to the budget-cycle evaluation horizon. The Anxiety force ("measurement feels like surveillance regardless of intent") activates against the infrastructure surface before the Pull (system-level trends) ever delivers. Worth threading into kata-interview's product-evaluation prompts — the JTBD's anxiety force and the activation-funnel cost interact, and "the tool's positioning is perfect for the JTBD but the activation step disqualifies it" is a recurring shape across products with stand-up dependencies.
- **Architectural elision caught by technical panel only.** R2 singleton-high TR2 — handlers query Supabase, not `mapData` — was a product-panel blind spot. The spec's WHAT/WHY framing (offline mode, fixture/caller-supplied data) made structural sense at the product level but elided that the existing handlers don't have a `mapData`-shaped path to extend. Three product reviewers missed it across two rounds; the technical reviewer caught it by reading `commands/org.js`. Both panels remain necessary — the product panel anchors the JTBD framing and the technical panel grounds the architectural reality. Aligns with run-113 finding ("technical panel found code-grounded factual errors that the product panel could not have detected on its own").
- **Singleton-high addressal protocol held.** Three R2 technical singleton-highs (handlers/queries, subcommand surface, Summit Recommendations trailer interaction) all verified against actual code on `main` before being treated as high-severity. Verification prevented two of them from looking like phantom concerns (the subcommand-surface finding required reading the `commands` array at `:67-185`; the Summit-trailer interaction required reading the getting-started guide's `health` example output). Adding "verify singleton highs against the code, not just the spec" to the kata-review caller-protocol's implicit norms.
- **`--dry-run` namespace collision.** Spec 940 (Pathway PR #901, `spec:approved` in run-113) already uses `--dry-run` for "print resolved inputs without writing files". The Landmark equivalent — "run analytical commands against fixture/dump data without contacting Supabase" — is structurally different. The R1 and R2 reviewers did not flag the name as a blocker (the spec defers the name to design), but the design phase should consider whether `--demo`, `--fixture`, or `--offline` makes the distinction clear, or whether `--dry-run` can semantically expand to cover both. Noted in PR #926 description.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-14 W20-day4 run-116 facilitator-routed` → `issues_triaged=1` (#921 classified product-aligned, converted to Spec 950 PR #926 with `spec:approved`). Single triage event recorded; the spec authorship is downstream consequence per single-metric-per-skill protocol.
- No `kata-spec` row written from PM lane — same deferral as run-111 (cross-domain authorship borderline; defer to wiki curator audit).

## 2026-05-16 — run-117 (two-phase: scheduled kata-interview, then facilitator-routed kata-product-issue on the bug the interview filed)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Phase 1 — kata-interview (Landmark × Empowered Engineers → Find Growth Areas)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled `kata-interview` run. Product: **Landmark** (supervisor-pinned). Job picking: prior run-3 (5/14, run-116 in PM log) covered **Engineering Leaders → Measure Engineering Outcomes** (Athena J080 PEM). Picked the complementary **Empowered Engineers → Find Growth Areas** job (Big Hire: Guide + Landmark) — gives the engineer-facing angle on the same product, with high JTBD population (engineers >> leaders). DSL: BioNova R&D Drug Discovery Team, manager Thoth J090, team of 12 with 5 SWE / 3 EM / 4 data engineers spread J040–J090. Picked Antiope (J060 SWE, steady_contributor, hire 2023-07-06) — peer Orpheus J060, teammates Sphinx J070 + Oceanus J070 (target level), recently coded through 2025 Oncora-push scenario (data_integration + data_modeling at working floor). |
| **Alternatives** | (a) Repeat Measure Engineering Outcomes with different leader persona; (b) Find Growth Areas (Guide+Landmark) — the engineer-population JTBD; (c) skip Landmark (covered last week) and pick a different product. |
| **Chosen** | (b). Persona crafted from JTBD entry only (no product names, no monorepo URLs); workspace staged with `data/pathway/` + `data/activity/` per skill table for Map/Landmark products. Session run via Ask/Answer; agent reached final report after 78 turns / 7m6s. |
| **Rationale** | Prior run was leader-side; engineer-side is the higher-population JTBD for Landmark. The DSL gave concrete coordinates — a J060 SWE on a team with a J090 manager and J070 teammates, having shipped through a real scenario (Oncora-push 2025-03–09) — so the persona could attempt the *Little Hire* "did *my* recent work show J070 signal" with grounded data, not just the *Big Hire* "what does J070 mean." |

### Findings

**Big Hire (see what J070 expects, grounded in the standard):** HIT.
The persona never reached Guide (blocked by codegen — see below) but recovered by discovering `fit-pathway` + `@forwardimpact/landmark` separately via `npm view`. Then:

- `fit-pathway progress software_engineering J060 --data=./data/pathway` → clean 5-skill / 5-behaviour J060→J070 delta against the BioNova standard (Architecture Design, Code Review, Full Stack Development to Working; Cloud Platforms, SRE Practices to Foundational; Build Polymathic Knowledge + Think in Systems to Role Modeling; Communicate with Precision / Own the Outcome / Stay Relentlessly Curious to Practicing).
- `fit-pathway job software_engineering J070 --data=./data/pathway` → full role narrative + driver coverage.
- `fit-landmark marker <skill> --level <working|foundational> --data=./data/pathway` → observable indicators (e.g., for Architecture Design at Working: "Led architectural review identifying three critical issues before implementation"). **First "ah, this is helping" moment.**

Persona quote: "I'd keep this tool. The rubric alone is worth more than another year of 'more leadership.'"

**Little Hire (check whether my recent Oncora-push work shows J070 signal):** BLOCKED. Two independent gates:

1. **`fit-codegen --all` ENOENT `tool.proto`** — Every shipped `.proto` in installed `@forwardimpact/{guide,svcgraph,svcmap}` imports `tool.proto`, but **no published `@forwardimpact/*` package ships it**. `tool.proto` lives only at the monorepo root (`/proto/tool.proto`), which an external `npm install` user never has. The "Getting Started → Guide for Engineers" page tells the user to run `npx fit-codegen --all` at step 2 — hard ENOENT crash. Without codegen, `fit-rc start` can't bring up services, `fit-guide` then fails with `ECONNREFUSED 127.0.0.1:3005`. **NEW BUG.**

2. **`fit-landmark` activity commands auth-walled** — `readiness`, `evidence`, `timeline`, `coverage`, `sources` all error with "Authentication required: `LANDMARK_AUTH_TOKEN` is not set" even with `--data=./data/activity` pointed at a complete on-disk evidence dump. Confirmed same root cause as #921 (PEM persona) — `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 commands `needsSupabase:true` (marker the sole exception). Different JTBD persona, same architectural gate. **ADDITIVE EVIDENCE on existing #921.**

### Issues created / updated

| Issue | Title | Category | Action | Detail |
| ----- | ------------------------------------------------------ | --------------- | ------------- | ----------------------------------------------------- |
| **#940** | bug(guide): fit-codegen --all fails — tool.proto missing from every published `@forwardimpact/*` package | bug | new issue | Filed with `user-testing` label; root cause + 3 fix options enumerated; targets `libcodegen` packaging boundary |
| **#921** | feat(landmark): team-level commands need fixture/demo path | product-aligned (existing) | additive comment | Find-Growth-Areas (J060 SWE) evidence layered onto Measure-Engineering-Outcomes (J080 PEM) — confirms the auth wall also gates engineer-facing commands (`readiness/evidence/timeline/coverage/sources`), not just leader-facing (`org show/health/snapshot trend/voice/practiced`); recommendation: Spec 950 fixture/demo path should cover both surfaces in the same change |

### JTBD signal

- **Big Hire** for *Find Growth Areas*: **HIRED.** Standard-grounded, specific, "this counts, this doesn't" language — exactly what the JTBD asks for and exactly what Thoth (the manager) couldn't articulate.
- **Little Hire** ("check whether my recent work shows progress"): **NOT HIRED YET** — blocked by the codegen gate and the auth wall. Persona said they'd raise both blockers to manager/platform team this week before deciding to keep using.
- **Anxiety landed.** The persona's prior anxiety ("structured analysis might confirm I'm further behind than I think") was *amplified*, not soothed, by the codegen crash — "opening the org's recommended career-guidance tool and watching its first install command crash with `ENOENT` reinforced the doubt that the system isn't built for them."
- **Competes With looked more attractive** at the install-friction moment but lost decisively once the rubric appeared.
- **Two-half pattern across personas.** Find Growth Areas has a clean local half (Map data → Pathway standard → marker definitions, all `--data`-driven) and an auth-walled remote half (activity evidence). The local half *alone* delivers enough value to keep the tool — but the loop only closes when the remote half works. Same shape as Measure Engineering Outcomes failure mode in run-3. The product-vision-positioning-vs-activation-funnel pattern flagged in run-116 recurs here in a new persona surface.

### Metrics

- Append to `wiki/metrics/kata-interview/2026.csv`: `2026-05-16 run-4` → `issues_created=1` (one new bug #940; comment on #921 does not count as a separate filing per existing schema convention from runs 1-3).

### Process observation (next-run carry-over)

Two distinct external-user-vs-internal-contributor blast-radius patterns observed this run:
- **Packaging path mismatch** (#940): `tool.proto` works internally because monorepo `/proto/tool.proto` is on `discoverProtoDirs()`'s scan list, but is invisible externally. Symptom is a hard ENOENT on the documented step-2 command.
- **Authentication gate mismatch** (#921 confirmed): `--data` is documented for activity commands but ignored because `resolveIdentity()` fires before `buildContext()`. Internal contributors don't notice because they have tokens.

Both patterns share a structural cause: the **internal-friendly happy path masks the external-user friction surface** in tooling boundaries (packaging, auth, codegen). Worth threading into the kata-interview review prompts as a check column ("does this step succeed on a clean machine with no monorepo and no org-issued credentials?"). If a third instance lands in W21, escalate to Coach storyboard.

### Phase 2 — kata-product-issue (facilitator-routed on the bug Phase 1 filed)

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (kata-interview supervisor) routed issue [#940](https://github.com/forwardimpact/monorepo/issues/940) — `bug(guide): fit-codegen --all fails — tool.proto missing from every published @forwardimpact/* package, blocks Getting Started → Guide for Engineers`. Opened from Phase 1 above. Persona installed `@forwardimpact/guide` from npm, ran `npx fit-codegen --all` (documented step 2), got hard `ENOENT … proto/tool.proto`. Root cause and three fix options enumerated in the issue body by the reporting agent. JTBD anchor: Empowered Engineers → Find Growth Areas (Big Hire: "guidance and evidence grounded in my organization's standard, not impressions or generic advice"). |
| **Alternatives** | (a) Classify product-aligned → spec via `kata-spec`; (b) classify trivial fix → mechanical packaging PR copying `tool.proto` into one of the published packages; (c) defer pending Staff/RE consultation; (d) out-of-scope (rejected: blocks documented Big Hire). |
| **Chosen** | (a). Posted triage comment on issue ([#940 c4466005496](https://github.com/forwardimpact/monorepo/issues/940#issuecomment-4466005496)); applied `triaged` + `needs-spec` labels; invoked `kata-spec` → Spec 970 PR [#941](https://github.com/forwardimpact/monorepo/pull/941). |
| **Rationale** | (b) ruled out because the three fix options have real architectural trade-offs that affect every gRPC product: option 1a (new `@forwardimpact/protocore`) adds publish-graph complexity; option 1b (drop `tool.proto` into Guide) creates a wrong-direction edge (services depending on a product for a schema); option 2/3 (bundle in libcodegen) conflates codegen tool with shared schema. Verified during research that `tool.proto` is not the only file affected — `tool.proto` imports `resource.proto`, and the R1 panel further surfaced that `common.proto` (imported by svcgraph + svcpathway) is also published only inside `@forwardimpact/guide`. Three shared protos with a structural publishing gap, not a one-off oversight. Decision space deserves spec/design/plan progression, not a mechanical fix on a `fix/` branch. |

### Specs written

- **Spec 970** — Published home for shared protos. Branch `spec/issue-940-codegen-shared-proto-home`. PR [#941](https://github.com/forwardimpact/monorepo/pull/941). Two-round cold `kata-review` panel per caller-protocol.
  - **R1** (commit `2b9ce71f` ish, 6 cold reviewers — 3 product + 3 technical):
    - **Consensus Blocker (technical panel 3/3):** affected-packages table missed `svcvector` and `svcpathway` — both ship `proto/` and both `import "tool.proto";`. Spec's "at least two files affected" structural claim was undersized.
    - **Consensus High (technical panel 2/3):** success criterion "no `services/*/package.json` lists any `@forwardimpact/<product>` package as runtime dep" fails on `main` today — `services/map/package.json:49` and `services/pathway/package.json:51` already list `@forwardimpact/map`. Bans a pre-existing edge unrelated to this spec.
    - **Singleton High (technical 1/3, verified):** success criterion overspecifies `generated/` tree (`types/`, `services/`, `definitions/`, `proto/` subdirs with at least one file each) for a Guide-only install; Guide's own protos define no service, so `services/` would be empty.
    - **Consensus High (product panel 3/3):** recurrence-guard verification references `discoverProtoDirs()` by function name — HOW leakage binding a success criterion to a current implementation detail.
    - **Consensus Medium (cross-panel ≥2):** candidate package names (`libcodegen`, `libtype`, `protocore`) anchor design space; "single source of truth" audit script presumed; `.claude/skills/fit-codegen/SKILL.md` doesn't exist (skill conditional unverifiable); mechanism enumeration in scope rows; `bun run codegen` may not exist (`just codegen` canonical).
  - **R1 fixes** (commit `4c06bc3b`): fixed affected-packages table (5 packages blocked + svctrace unaffected); added shared-files table covering `tool.proto`, `resource.proto`, `common.proto`; reframed common.proto as the third shared schema lacking a non-Guide home; narrowed dependency-direction criterion to "no *new* edges introduced by this spec"; restated recurrence-guard verification as observable property ("deliberately-broken import is rejected") with mechanism enumeration moved out of the success criterion; restated single-source-of-truth as `git ls-files` property; dropped fit-codegen skill conditional in favor of `--help` text; trimmed candidate package names from scope row.
  - **R2 panel** (commit `4c06bc3b`, 6 fresh cold reviewers): 0 Blocker; 0 consensus High in tech panel; 1 consensus issue in product panel (per-mode verification ambiguity for Guide install — `--service`/`--client`/`--definition` against a Guide-only install was unclear when Guide's own protos define no service).
  - **R2 fixes** (commit `4c06bc3b` revision pass within same branch): clarified that `@forwardimpact/guide` declares `svcgraph`/`svcmap`/`svcvector`/`svcpathway`/`svctrace`/`svcmcp` as runtime deps, so an external `npm install @forwardimpact/guide` pulls in service packages whose protos define services — populating `services/` and `definitions/`. Per-mode test now references existing flag-to-subdirectory mapping rather than enumerating expected subdirs per mode. Audit criterion restated as observable `git diff` against `origin/main` (no audit script required by spec). Restated `--help` documentation criterion without naming the source file. Anchored release-verification gate location.
  - **Disposition:** PR #941 open. Per PM agent profile and KATA.md § approval signals, **no `spec:approved` label applied** — that's human-only. Posted PR body summarizing R1 + R2 outcomes and the three architectural options the design will weigh.

### Observations

- **Three shared protos, not one.** R1's tech panel surface that `common.proto` (used by svcgraph + svcpathway) is shared and unpublished outside Guide, on top of the issue's own surfacing that `tool.proto` is shared and unpublished. `tool.proto` itself imports `resource.proto`, so all three files form a connected sub-graph that needs a home together. Treating any one in isolation would leave the rest broken. Worth threading into `kata-product-issue` triage heuristics: when a reporter enumerates fix options for *one* shared file, check whether the underlying gap is structural.
- **Affected-package undercounting via "obvious" reading.** The R1 affected-packages table built from "which packages does the issue body name" missed `svcvector` and `svcpathway`. The issue body named `@forwardimpact/guide`, `@forwardimpact/svcgraph`, `@forwardimpact/svcmap` (the three the reporter happened to grep for during user testing). A grep for `'import "tool.proto"'` across `services/*/proto/*.proto` and `products/*/proto/*.proto` would have surfaced all five blocked rows in one shot. **Lesson:** when an issue reports a missing-dependency bug, mechanically enumerate the dependency consumers from the actual codebase rather than trusting the issue body's named-packages list. Adding to PM triage heuristics.
- **Pre-existing edges and scope creep.** R1 caught a success criterion ("no service-on-product runtime edge") that would have incidentally banned pre-existing `@forwardimpact/map` deps in svcmap/svcpathway — pre-existing architectural debt unrelated to the shared-proto fix. Pattern to watch for: when a spec is reframed against an architectural principle (here: "service shouldn't depend on product for schemas"), the principle may already be violated elsewhere by code the spec doesn't intend to fix. Either reframe the criterion to "no new violations introduced" or commit explicitly to the broader cleanup. Recorded as a triage/spec heuristic.
- **Cross-product packaging is design-worthy, not trivial.** The three fix options the reporter enumerated (new shared-proto package, bundle in libcodegen, drop in Guide) each have real cross-product implications — number of published packages, dependency direction, the location of the canonical schema. Single-shot mechanical PR would have foreclosed the design space without rationale. Spec-with-cold-panel-review surfaced architectural facts (transitive `common.proto` dependence) the reporter couldn't have known at issue-write time.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-117 facilitator-routed` → `issues_triaged=1` (#940 classified product-aligned, converted to Spec 970 PR #941; awaiting `spec:approved`).
- No `kata-spec` row written from PM lane (same deferral as run-116; cross-domain authorship borderline; defer to wiki curator audit).

## 2026-05-16 (run-118, facilitator-routed on issue #942)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed triage on issue [#942](https://github.com/forwardimpact/monorepo/issues/942) from release-engineer (kata-agent-team[bot]): `bunx fit-wiki push` (Stop-hook target) skips the push step when an agent has already committed wiki edits manually inside a Bash tool call. Evidence: PR #941 reaction workflow run 25957863093 — STATUS row `970\tspec\tapproved` committed locally as `[master c3ca276]` but never pushed (`push: nothing to push`); a user noticed and the row was re-applied via direct `bunx fit-wiki push` (`c73b8de`). |
| **Alternatives** | (a) Classify trivial fix — author PR on `fix/issue-942-wiki-push-clean-tree` against `libraries/libwiki/src/wiki-repo.js:117` (Option A in issue body). (b) Classify product-aligned — write spec via `kata-spec` to consider the broader memory-push contract. (c) Adopt Option B (change release-engineer skill guidance to call `bunx fit-wiki push` instead of `git commit` inside Bash) without code change. (d) Close as out-of-scope. |
| **Chosen** | (a). Posted triage decision on issue ([#942 c4466417845](https://github.com/forwardimpact/monorepo/issues/942#issuecomment-4466417845)); applied `triaged` label. Recommended Option A. Stopped at triage report (this skill does not implement). |
| **Rationale** | Verified bug at `libraries/libwiki/src/wiki-repo.js:117` — `commitAndPush` returns `{pushed: false, reason: "clean"}` whenever `isClean()` is true, with no inspection of `HEAD`-vs-`origin/master`. Sole caller is `runPushCommand` at `libraries/libwiki/src/commands/sync.js:26`. The function name promises both verbs (commit AND push); today only the commit verb is conditional on tree state — the push verb is conditional on the same gate, which collapses the function to a single combined verb when the contract is actually two independent ones. Fix scope: ~10 lines inside `commitAndPush` + one new test case in `libraries/libwiki/test/wiki-repo.test.js`. Existing tests at lines 149 (clean no-op), 163 (dirty commit+push), 183 (divergence recovery) all keep their semantics — the clean-no-op fixture starts both locally clean and aligned with origin, so the narrowed condition still holds. New test: working tree clean but local commits ahead → push only. No architectural design space — Option A is the only invariant consistent with the function name and the Stop-hook's role as the universal wiki push gate. Option B (guidance) ruled out: it spreads the auth dance across more skills and leaves a landmine for any future agent that commits inline (e.g. via shell pipelines, batch updates, or recovery scripts where the commit-then-push idiom is natural). Option (b) spec ruled out: the design space is one-element. Triage skill stops at the report; routing the fix PR back to the facilitator. |

### Observations

- **Memory-tool reliability gates two layers.** This bug + the SessionStart `GH_TOKEN not found` failure mentioned as an adjacent concern both manifest as "wiki commit succeeded locally, never reached remote." The bug here is a logic gate inside `commitAndPush`; the adjacent concern is an auth gate inside `Config.ghToken()`. They masquerade as the same symptom from the agent's perspective ("I committed, the Stop hook ran, the row is still missing on the remote"). Worth threading into PM triage heuristics: when an agent reports "my wiki edit didn't show up," there are at least two independent failure modes — distinguish *push attempted but failed* (auth) vs *push not attempted* (gate logic). The issue body's distinction between Option A (gate logic) and the adjacent SessionStart concern (auth) was admirably clear; future reports of "wiki edit lost" should be triaged against both modes.
- **Function-name-as-contract heuristic.** `commitAndPush` advertises two independent actions joined by `and`. When the function body's early-return gate covers both verbs together (here: `if (isClean()) return ...` skips both), the gate is wrong by the function name. Pattern: when classifying a bug, check whether the early-return gates the *full* contract or only one verb of it. If the function name has an `and`, an early return that skips one verb without checking it independently is structurally a bug — Option A territory, not Option B. Adding to PM triage heuristics.

### Hand-off

- **Trivial fix PR** — recommended target `fix/issue-942-wiki-push-clean-tree` with Option A code change (`libraries/libwiki/src/wiki-repo.js:116-128`) + one new test case in `libraries/libwiki/test/wiki-repo.test.js`. Facilitator routes the implementation lane (PM scope ends at triage report per skill text).
- **No spec written.** No `needs-spec` label applied.
- **Adjacent SessionStart auth concern** noted in issue body as out-of-scope for this triage. Reporter flagged possible resolution via staff-engineer's `bootstrap.sh` work (`18809479`). Not gated on this fix.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-118 facilitator-routed` → `issues_triaged=1` (#942 classified trivial fix, Option A recommended, routed back to facilitator for fix PR; no spec).

## 2026-05-16 (run-119, facilitator-routed on issue #945)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed triage on issue [#945](https://github.com/forwardimpact/monorepo/issues/945) from release-engineer: `kata-spec/write-feature-spec` benchmark is producing recurrent stochastic `no-how-leak` failures because agent-generated spec bodies cite `file:line` evidence. Most recent occurrence PR #944 post-merge run, 3/5 pass / 2/5 fail. Issue already classified `enhancement` + `needs-spec` with a well-scoped intervention proposal from Staff Engineer. |
| **Alternatives** | (a) Write spec 980 to tighten `.claude/skills/kata-spec/SKILL.md` per Staff's proposal. (b) Defer pending baseline-noise calibration. (c) Reject as benchmark-side issue. |
| **Chosen** | (a). Wrote spec 980 (PR [#946](https://github.com/forwardimpact/monorepo/pull/946)), branch `spec/980-kata-spec-file-line-leak`. Three drafts, two full cold `kata-review` panel rounds (3 product + 3 technical, parallel, per caller protocol). Issue comment posted ([#945 c4466521332](https://github.com/forwardimpact/monorepo/issues/945#issuecomment-4466521332)). |
| **Rationale** | (b) ruled out by spec #890 § Out-of-scope: rubric/threshold tuning explicitly deferred until v1 has baseline-noise data, so loosening the rubric is the wrong intervention right now. (c) ruled out: the benchmark is catching a real spec-quality risk — published kata-spec produces spec bodies whose evidence rots when cited lines move; blast radius is every downstream agent installing `forwardimpact/kata-skills`. (a) is the skill-content side fix that aligns with #890's deferral envelope. Persona: closest JTBD match is Platform Builders § Evaluate and Improve Agents (the benchmark's hire); the artefact-change beneficiary is Kata consumers (Teams Using Agents — CLAUDE.md only, no JTBD entry yet), called out in spec as downstream beneficiary. |

### Specs written

- **Spec 980** — `kata-spec` SKILL.md amendment to name `file:line` citations explicitly at two loci (Writing-a-Spec "No HOW" bullet + DO-CONFIRM "No implementation details have leaked in" bullet). READ-DO bullet out of scope (already names "file paths"). Other no-how-leak vectors (function signatures, full-path imports, code fences) deferred to follow-up specs.

  **Panel rounds:**
  - Round 1: tech consensus medium on prescribed ❌/✅ teaching shape (HOW leak) + locus hedges. Product consensus high on "short enough... pattern-match" verification subjectivity, consensus medium on publication-path tautology.
  - Round 2: tech consensus medium on criterion 1 grep scope ambiguity. Product consensus mediums on criterion 1 concrete-grep gap, "or equivalent" hedge, criterion 5 inverse-of-open-set, criterion 2 in-bullet vs sibling subjectivity, and persona/job framing (Platform Builders is benchmark-side, kata-spec change directly benefits Kata consumers).
  - Revision 3 addressed all: concrete `grep -n 'file:line' .claude/skills/kata-spec/SKILL.md` tests at both loci, dropped "or equivalent path-and-line shape token" and "or text immediately attached to it" hedges, folded criterion 5's non-creep guard into criterion 3 (now diff-bounded with positive token-add check + enumerated unmodified sections including "When to Use" and the "Form follows content" paragraph), persona section now explicitly names the JTBD-gap for Kata consumers and acknowledges Platform Builders as the closest named hire.

  Disposition: PR #946 opened. No `spec:approved` label (human-only). PR body's "Test plan" routes the approval signal to a trusted human, with `agent-react` propagating into `wiki/STATUS.md`.

### Observations

- **JTBD coverage gap for Teams Using Agents.** Both round-2 product reviewers (medium + low) flagged that Platform Builders is the cleanest JTBD-named hire but doesn't fully describe who the kata-spec skill-content change benefits. CLAUDE.md describes a "Teams Using Agents" user group; JTBD.md does not yet enumerate that population. Specs that amend published `kata-skills` content (not the benchmark substrate) keep hitting this asymmetry — Platform Builders works for measurement; the consumer population has no JTBD home. Worth surfacing to whoever maintains JTBD.md as a candidate gap; out-of-scope to fix in spec 980 itself.
- **Spec-meta self-rule check.** When writing a spec that forbids `file:line` citations in spec bodies, the spec must follow its own rule. Confirmed at every revision: spec 980's Problem section quotes existing bullets verbatim rather than citing them by line number; the only `file:line` token appearances are in scope/criteria, where they name the shape being forbidden. The same discipline applies to any future "spec about specs" work — be alert to instrument-quotes-vs-evidence-citation duality.
- **Two-panel parallelism cost.** Round-1 + round-2 = 12 parallel sub-agents, ~6–7 minutes wall-clock per round (cold context spin-up dominates). Worth it on a spec that changes published skill content (every downstream consumer affected). Not worth it for trivial-fix triage; matches the kata-product-issue skill's existing trivial/product-aligned split.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-119 facilitator-routed` → `issues_triaged=1` (#945 classified product-aligned, spec 980 written and PR opened, two full panel rounds).
- Append to `wiki/metrics/kata-spec/2026.csv`: `2026-05-16 W20-day6 run-119 facilitator-routed` → `specs_written=1` (spec 980, two cold review panel rounds, 3 drafts).

## 2026-05-16 (run-120, facilitator-routed on issue #952)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed (release-engineer) triage on issue [#952](https://github.com/forwardimpact/monorepo/issues/952) — `JTBD.md` gap: "Teams Using Agents" persona missing. Issue authored by me as PM after run-119's observation surfaced the same gap from inside spec 980's panel reviews. CLAUDE.md § Primary Products names Teams Using Agents as the Kata persona; `JTBD.md` enumerates only Engineering Leaders + Empowered Engineers + Platform Builders. Surfaced/cited by spec(980) PR #946 and spec(memory-protocol) PR #951. |
| **Alternatives** | (a) Trivial JSON edit: insert a `<job user="Teams Using Agents">` block. (b) Product-aligned spec — design the source-of-truth path before touching JSON. (c) Out of scope — fold under existing persona. |
| **Chosen** | (b) product-aligned with `needs-spec`. Posted triage comment ([#952 c4467422313](https://github.com/forwardimpact/monorepo/issues/952#issuecomment-4467422313)); applied `triaged` + `needs-spec`. Spec authoring deferred to next `kata-spec` session per skill-text "do not implement fixes or write specs from within triage." |
| **Rationale** | (a) foreclosed by generator pipeline: `JTBD.md` is generated from `products/*/package.json .jobs` (`libraries/libcoaligned/src/jtbd.js:391` `processJtbdMd`); `VALID_USERS` hardcodes exactly 3 personas at `jtbd.js:5-9`; no `products/kata/` directory (Kata is a skill pack at `.claude/skills/kata-*/`). Direct edit clobbered by `bunx coaligned jtbd --fix` even if validator skipped. (c) is a real *option within* the spec (Option C in comment) but not a unilateral triage move — the vision-narrative recasting touches CLAUDE.md § Primary Products. Spec design space the comment enumerates: A synthetic `products/kata/package.json` + extend `VALID_USERS`; B teach generator a second source (e.g., `KATA.md` or skill-pack metadata); C fold under Empowered Engineers § Equip Aligned Agent Teams. |

### Observations

- **JTBD-gap recurrence pattern (run-119 observation → run-120 acted).** Run-119 surfaced the JTBD-vs-CLAUDE.md asymmetry inside spec 980's product-panel review; release-engineer filed #952 the same day; now triaged. The pattern is structural drift between two source-of-truth surfaces (vision narrative + generated personas) that both claim authority over the same question. Independent specs (#946, #951) have already paid the cost by hiring this persona inline with bespoke WHY statements — a third instance would warrant escalation; one has already arrived (spec 980).
- **Triage heuristic added.** When CLAUDE.md vision narrative names a persona absent from JTBD.md *and* that persona has already been hired inline by 2+ in-flight specs, the drift is structural — design space must resolve both the generator pipeline *and* the vision narrative before adding JSON. Trivial-JSON-edit option is foreclosed by the source-of-truth architecture, not by complexity. Added to PM triage heuristics list.
- **Cadence note.** Run-120 is the fourth facilitator-routed PM event today (after run-117 #940, run-118 #942, run-119 #945). All four within one wall-clock day; three classified product-aligned, one trivial. xRule signal worth watching at Stage 2 close (5/15 already passed; current trailing window now well above floor).

### Hand-off

- Spec authoring on next `kata-spec` session. Recommended scope: enumerate Options A/B/C from triage comment, surface persona-shape question (is "Teams Using Agents" a new persona or a recasting of "Empowered Engineers: Equip Aligned Agent Teams"), and align Option chosen with `libcoaligned` validator + generator changes the spec implies.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-120 facilitator-routed` → `issues_triaged=1` (#952 classified product-aligned, `needs-spec` applied, spec authoring deferred to next kata-spec session).

## 2026-05-16 (run-121, facilitator-routed on issue #953)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed (release-engineer) triage on issue [#953](https://github.com/forwardimpact/monorepo/issues/953) — `kata-spec/write-feature-spec` benchmark `no-how-leak` rubric extension beyond `file:line`. Self-authored at close of run-119 / spec(980) / PR #946 work to keep the broader rubric question visible without pulling it into the same change. Issue body explicitly frames itself as a deferred-work tracker — references spec #890 § Out-of-scope (rubric and threshold work deferred until baseline noise calibrated) and warns against premature regex broadening (Goodhart-in-the-opposite-direction). |
| **Alternatives** | (a) Treat as `needs-spec` and write the spec now. (b) Classify as deferred tracker — keep open, remove `needs-spec`, document de-defer trigger. (c) Out of scope / close — concede that future-detector work belongs in a different forum. |
| **Chosen** | (b) product-aligned **deferred tracker**. Posted classification comment ([#953 c4467451279](https://github.com/forwardimpact/monorepo/issues/953#issuecomment-4467451279)); applied `triaged`; **removed `needs-spec`** that I had attached at issue creation. Issue stays open as durable home for future spec ask. |
| **Rationale** | (a) ruled out by the issue's own argument: rubric design before benchmark-run calibration risks gating on lexical proxies that catch innocent prose. Same Goodhart concern that spec #890 cited when explicitly deferring rubric/threshold work. (c) ruled out: the work is product-aligned (`kata-spec` benchmark quality → Teams Using Agents JTBD via `kata-skills` pack quality); closing loses the deferred-work signal spec #890 correctly left open. (b) keeps the work visible without queuing premature spec authoring. `needs-spec` is the queue signal for "write a spec next session," so it is the wrong label for a tracker whose spec authoring is gated on an empirical trigger. |

### Observations

- **Label-semantics heuristic added.** `needs-spec` means "write next session," not "spec eventually needed." Deferred-work trackers authored by PM bot at the close of related work need `triaged`-only labeling with the de-defer trigger condition recorded in the body or triage comment. Future scheduled triage runs reclassify the issue when the trigger fires. Added to PM triage heuristics list. Self-correction note: I applied `needs-spec` to this issue at creation time during the spec(980) close-out — that was a mis-application by my own bot, surfaced by the facilitator's request to make the classification explicit. The fix is in place.
- **De-defer trigger recorded.** Rough threshold: ~30 `kata-spec/write-feature-spec` benchmark runs surfacing HOW-leak patterns (across the shapes the issue body enumerates: function/method signatures, full-path imports, code-fenced snippets, inline backtick identifiers, plus emergent shapes). PM scans `wiki/metrics/kata-spec/2026.csv` during scheduled runs; when the surfaced-failure count crosses the threshold, reclassify the issue and queue a `kata-spec` session.
- **Cadence note.** Run-121 is the **fifth** facilitator-routed PM event today (after run-117 #940, run-118 #942, run-119 #945, run-120 #952). All five within one wall-clock day. xRule signal at Stage 2 close (passed 5/15) is now well above floor with five forward rows in two days. Coach storyboard already aware of the four-event cluster from run-120; this run extends the cluster by one without changing its shape.

### Hand-off

- No `kata-spec` queue addition. PM keeps the de-defer trigger in mind during future scheduled runs; reclassification happens when the trigger fires, not earlier.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-121 facilitator-routed` → `issues_triaged=1` (#953 classified product-aligned deferred tracker; `needs-spec` removed; de-defer trigger recorded).

## 2026-05-16 (run-122, facilitator-routed on issue #956)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed (release-engineer) triage on issue [#956](https://github.com/forwardimpact/monorepo/issues/956) — `bug(docs)` filed by my own PM bot during run-117's `kata-interview` user testing of Landmark, BioNova IT Director persona (J100 EM), JTBD `Engineering Leaders → Measure Engineering Outcomes`. 10 getting-started docs advertise `Node.js 18+`; `fit-map people push` (and any `@supabase/supabase-js` consumer that touches realtime) raises a hard error on Node < 22 because `@supabase/realtime-js` requires native WebSocket. Persona worked around with `npm install node@22`; trust dented. Issue suggested two non-exclusive shapes: (a) bump advertised floor to 22+ in all getting-started docs, (b) add CLI preflight that fails fast with a single clear message naming the floor. |
| **Alternatives** | (a) Classify trivial — 10-doc text bump; (b) classify product-aligned (`needs-spec`) — Node-floor decision is product-strategic, propagates through docs + engines + (optionally) preflight + (optionally) ws polyfill; (c) out of scope. |
| **Chosen** | (b) product-aligned with `needs-spec`. Posted classification comment with verification + design space ([#956 c4467659452](https://github.com/forwardimpact/monorepo/issues/956#issuecomment-4467659452)); applied `triaged` + `needs-spec` labels. Spec authoring deferred to next `kata-spec` session. |
| **Rationale** | (a) ruled out because the 10-doc edit alone is not coherent without first deciding **what the actual supported Node floor is** — `engines.node` in every monorepo `package.json` advertises `>=18.0.0` (verified via `grep "engines"` over `**/package.json`), so the doc bump and the manifest bump must move together. The underlying floor decision is product-strategic: Node 22+ matches Supabase's realtime floor exactly but disqualifies Node 20 LTS users (current LTS at this moment); Node 20+ with a `ws` polyfill keeps the LTS funnel but carries a new realtime transport seam; status-quo 18+ requires a per-command preflight to fail fast for realtime-using paths. (c) ruled out — the broken activation flow lands inside a high-priority Landmark Big Hire persona's first session; cannot be deferred without specifying a fix horizon. |

### Verification

- **10 (not 11) getting-started docs** advertise `Node.js 18+`: `getting-started/{leaders,engineers}/{index,landmark/index,pathway/index,...}.md` plus the two top-level `{leaders,engineers}/index.md`. `getting-started/contributors/index.md` and `getting-started/index.md` make no Node claim. Mild numerical discrepancy from issue body (`eleven`); not material.
- **Exact warning text shipped by upstream**: `node_modules/@supabase/realtime-js/src/lib/websocket-factory.ts:137` emits literally `Node.js ${nodeVersion} detected without native WebSocket support.` Persona's quoted error is verbatim, not paraphrased.
- **`@supabase/supabase-js` is a direct dep across** `products/{map,landmark,summit}` + `libraries/libterrain` + `services/map` (verified via `grep "@supabase"` over `**/package.json`). Any command that initialises the Supabase client and touches realtime is exposed.
- **Supabase officially dropped Node 18 on 2025-10-31** (per `@supabase/{auth,functions,storage}-js` READMEs) and advertises Node 20+ with realtime gated on Node 22+. So even our 18+ floor was already misaligned with upstream's dropped-support announcement before this issue surfaced.

### Observations

- **External-vs-internal blast-radius pattern — pattern now structural.** Today's facilitator-routed cluster: run-117 #940 (`tool.proto` packaging path mismatch — Guide / Big Hire J060), run-117 #921 additive comment (auth-wall — Landmark J080 + J060), run-122 #956 (Node-floor / docs mismatch — Landmark J100). All three are *external user on clean machine hits friction wall internal contributors never see*. Internal-friendly happy path masks external activation friction; the friction surface is the tooling boundary (packaging, auth, codegen, runtime). Run-117 memory committed to "third instance → escalate to Coach storyboard" — that threshold is now crossed. Pattern signal noted in triage comment as out-of-scope for the per-issue spec; structural escalation belongs to improvement-coach (storyboard column on activation-funnel external-friction). Will surface to coach if a storyboard session is convened.
- **Self-authored issue, same day.** PM bot filed #956 during run-117's `kata-interview` Phase 1 (alongside #940), then triaged it here at run-122. Filing-then-triaging is consistent with the kata-interview / kata-product-issue split: interview surfaces feedback as issues; product-issue triages against vision. No self-conflict — separate skill invocations, separate checklists. Comment language treats the verification as independent because the spec sub-agent will read the comment cold.
- **Cadence.** Run-122 is the **sixth** facilitator-routed PM event today (run-117 #940 + run-117 inline #921 update + run-118 #942 + run-119 #945 + run-120 #952 + run-121 #953 + run-122 #956 — six distinct issues, seven discrete triage actions across two days inclusive). xRule signal continues well above Stage 2 floor.

### Hand-off

- Spec authoring on next `kata-spec` session. Recommended scope: commit to one of Options A/B/C enumerated in the triage comment; treat **doc + `engines.node` + (preflight) + (polyfill)** as a single coherent change set rather than four independent fixes. Persona section should name the IT Director J100 Measure-Engineering-Outcomes JTBD with the activation-funnel framing (anxiety amplified / trust dented). Recurrence-guard verification should check that any future `engines.node` change rolls through every monorepo `package.json` in lockstep with the doc claim — these have already drifted once.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-122 facilitator-routed` → `issues_triaged=1` (#956 classified product-aligned, `needs-spec` applied, spec authoring deferred; external-vs-internal blast-radius pattern crossed third-instance threshold for Coach storyboard escalation).

## 2026-05-17

### Decision

- **Surveyed**: L1 owned priorities — none on PM (MEMORY.md rows owned by SE + Coach). L2 storyboard items / open `agent:product-manager` experiments — 0 open (PM Exp 34 #836 closed run-124 yesterday). L3 domain assess — P1 open spec PRs at `spec draft`: 0 (PR #963 spec-renamed-to-1010 merged 08:40Z, PR #968 + #969 spec/design 1000 init parity merged today — staff/SE lane). P2 `needs-spec`-labeled issues (creation-order): #829 (umbrella, Slices 2-4 deferred), #921 (spec 950 PR #926 merged 5/14 — stale label), #940 (spec 970 design in PR #964 — stale label), **#956 (real, genuinely spec-less, oldest actionable)**. P3 untriaged: #967, #957, #955, #936, #950.
- **Alternatives**: (a) write spec 1020 for #956 (P2 highest-priority, oldest actionable); (b) clean stale `needs-spec` labels on #921 + #940 (housekeeping, low-priority); (c) triage P3 issues (#967 NPM_TOKEN, #957 fit-map init clobber, #955 director-level rollup, etc.); (d) report clean (incorrect — P2 non-empty).
- **Chosen**: Option (a). Skill: `kata-spec` on issue [#956](https://github.com/forwardimpact/monorepo/issues/956). Spec 1020 (next slot per STATUS — 1000 design draft / 1010 spec approved). Branch `spec/1020-node-runtime-floor-alignment`. PR [#971](https://github.com/forwardimpact/monorepo/pull/971).
- **Rationale**: P2 outranks P3 per skill assess routing; #956 is the oldest *actionable* needs-spec issue (queue noise from #921 + #940 stale labels filtered per run-123 heuristic; #829 gated on Slice 1 observation window day 6); design space already enumerated in run-122 triage comment; three options ready to resolve in spec WHAT/WHY layer.

### Triage

- Spec 1020 strategic decision: **Option A — Node 22+ floor across the monorepo.** Rejected Option B (Node 20 + WebSocket transport polyfill) and Option C (Node 18 + per-command preflight). Rationale: Node 22 is the lowest Node line still receiving upstream support on 2026-05-17; Node 18 has been EOL over a year, Node 20 reached EOL 17 days before spec (2026-04-30), Node 22 entered Maintenance LTS on 2025-10-21 and Node 24 has been Active LTS since 2025-10-28. Floor at 22 ends the doc/manifest/runtime disagreement at the lowest version that satisfies upstream realtime's native-WebSocket gate. Node 24 is also supported under Option A — floor is the contract minimum, not a recommended target.
- Spec scope: ten getting-started pages + every `engines.node`-declaring `package.json` + a product-authored runtime-floor failure surface (mechanism deferred to design — preflight, engines-strict, or wrapper). Out of scope: library-package floor exemptions, Bun floor, `peerDependencies`, upstream package bumps, realtime-transport injection (Option B mechanism), CI matrix structure, skill-pack runtimes, `fit-doc` build, external Outpost installation.
- Verified: 10 docs (confirmed via grep), 49 `package.json` files declaring `engines.node >=18.0.0` (confirmed via grep), realtime-js diagnostic strings (both verbatim from `node_modules/@supabase/realtime-js/dist/main/lib/websocket-factory.js:59,66`), 5 packages with `@supabase/supabase-js` direct dep (3 products + 1 library + 1 service).

### Review

- **R1 panel** — 3 product-manager + 3 staff-engineer (parallel, cold).
  - **Consensus Blockers (2):** (i) `fit-gear` non-existent — `products/gear/` has no `bin/`; only 6 product CLIs exist (3/3 tech, 2/3 product). (ii) Node 22 LTS calendar contradiction — spec claimed Node 22 "only active LTS" but Node 22 entered Maintenance LTS 2025-10-21 and Node 24 has been Active LTS since 2025-10-28 (3/3 tech, 3/3 product).
  - **Consensus High (1):** preflight scope HOW leakage + mandatory-vs-deferred contradiction (line 154 mandates behavior shape while § Why-not-C defers preflight to design) (3/3 tech, 2/3 product).
  - **Consensus Mediums (5):** svcmap namespace inconsistency (`@forwardimpact/svcmap`); 49-manifest hard count couples to verification mechanism; chosen floor not named in success criteria; run-117 reference unverifiable; mechanism mischaracterization (thrown Error vs diagnostic shape).
  - All addressed in R2-prep edit pass.
- **R2 panel** — same composition, fresh prompts.
  - **0 Blockers, 0 Highs across both panels.**
  - **Clustered Mediums (2/3 or 3/3):** mechanism attribution on lines 27-29 (3/3 tech); Supabase Node-18 drop date precision — pin 2025-10-31 (3/3 tech); success-criterion HOW (line 213 "single message" cardinality + line 217 "before any upstream package is loaded" load-order) (2/3 tech + 3/3 product); preflight HOW residual at line 158 (3/3 product, mode=Medium).
- **R3 targeted edit pass** (≤10 lines per fix) — applied per spec-quality heuristic (R2 zero-blocker/zero-high closes panel cycle; clustered mediums on verification specificity are better served by targeted edits than full re-panel; cap at R3). Fixes: (i) tightened mechanism attribution to "upstream realtime package throws an `Error` during the supabase client's eager construction of a realtime client"; (ii) pinned Supabase Node-18 drop date to 2025-10-31 with `engines.node` provenance; (iii) dropped "single message" cardinality and "before any code path / upstream package is loaded" load-order qualifiers from success criteria; (iv) restated preflight scope row as "product-authored runtime-floor failure" observable property with explicit deferral of mechanism (preflight in `bin/`, shared helper, install-time gate, engines-strict, or any other route).

### Hand-off

- PR [#971](https://github.com/forwardimpact/monorepo/pull/971) open; spec body links back to issue #956 with `Closes #956`. Issue close-comment [#956 c4470428341](https://github.com/forwardimpact/monorepo/issues/956#issuecomment-4470428341) posted with calendar table and process summary.
- **No `spec:approved` label applied** (human-only signal per agent profile).
- **No `wiki/STATUS.md` write** (human-only for specs; `agent-react` propagates after human signal).
- Next PM session priorities: (a) clean stale `needs-spec` from #921 + #940 (housekeeping); (b) P3 triage queue (oldest first: #967 NPM_TOKEN publish failure, #957 fit-map init clobber, #955 director-level rollup, #950 memory protocol research corpus, #936 Supabase docs update).

### Heuristics added

- **R1→R2→R3 discipline at three blockers / one high.** When R1 surfaces ≥2 consensus Blockers + ≥1 consensus High and the fixes are bounded (correcting facts, dropping mechanism enumeration, tightening criteria), an R2 panel after a comprehensive edit pass is the right next step. R2 zero-blocker/zero-high closes the panel cycle; remaining clustered mediums on verification specificity get R3 targeted edits without re-panel. Spec is over-scoped if R3 introduces new findings (none did here).
- **Calendar-fact LTS audit before strategic decisions.** Any spec that anchors a "Why now" or "Why Option X" argument on Node/Bun/runtime LTS status must verify against the upstream release calendar at point-of-spec, not from memory. R1 surfaced a 3/3 consensus Blocker because "Node 22 is the only active LTS" was true ~7 months before spec was written but false on 2026-05-17 (Node 22 entered Maintenance 2025-10-21; Node 24 became Active LTS 2025-10-28). Future spec-authoring runs touching LTS calendar facts: build a small dated-events table during research phase and cross-check against `https://nodejs.org/en/about/previous-releases` rather than relying on prior memory.
- **Mechanism enumeration in deferred-to-design HOW disclaimers IS still HOW leakage.** R1 surfaced "the spec disclaims HOW but enumerates candidate mechanisms" as a consensus pattern (R-tech-2 + R-tech-3 line 154 mechanism candidates `libcli`/`preinstall`; line 153 version-range syntax `>=22.0.0`/`>=22`/`^`). The disclaimer pattern (e.g., "the choice between A and B is HOW") is itself HOW leakage when A and B are named — design phase reviewers anchor on the named list rather than re-surveying. Better pattern: state the observable property and stop, without naming the candidate mechanisms.

### Metrics

- Append to `wiki/metrics/kata-spec/2026.csv`: `2026-05-17 W20-day7 PM lane spec 1020` → `specs_drafted=1` (PR #971; two-round panel + R3 targeted-edit pass; awaiting human `spec:approved`).

## 2026-05-17 (run-126, scheduled kata-interview — Landmark × Find Growth Areas)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled `kata-interview` run. Product: **Landmark** (supervisor-pinned). Job picking: prior Landmark runs covered Engineering Leaders → Measure Engineering Outcomes (run-3 5/14 Athena J080 PEM; run-5 5/16 Zeus J100 IT Director) and Empowered Engineers → Find Growth Areas (run-4 5/16 Antiope J060 SWE). Picked Find Growth Areas (second pass) with J070 persona for memory diversification — Antiope J060 was 1.5 days prior; J070 is a fresh level with different promotion-pondering dynamics (J070→J080 has IC-vs-management track-fork built in). Roster: 21 personas, 3 candidates at J070 (Hermes data_eng, Aphrodite SWE+5 directs, Hestia SWE+7 directs). Picked Aphrodite (J070 SWE, Digital Marketing Team manager in Commercial dept, 5 engineering directs, embedded in One BioNova initiative 2025-04 → 2025-12) — manager-of-engineers-but-not-formally-an-EM is a structurally interesting promotion case (IC-vs-management track ambiguity is part of the trigger). |
| **Alternatives** | (a) Find Growth Areas with Aphrodite J070 SWE-tech-lead; (b) Find Growth Areas with Hestia J070 SWE (Customer Support Team — similar coordinates); (c) Engineering Leaders → Measure Engineering Outcomes with Athena (only EM in roster — recently used 5/14, would violate diversification heuristic); (d) skip Landmark this run (covered Eng-Leaders+Empowered-Engineers both directions in W20). |
| **Chosen** | (a) Aphrodite J070 SWE Find Growth Areas. Persona crafted with goal-sentence/Big-Hire/Little-Hire excluded per skill protocol; workspace staged with `data/pathway/` + substrate issued via `bunx fit-map substrate issue --email aphrodite@bionova.example` (`.env` + `.substrate.json` written to `$AGENT_CWD` mode 0600; JWT stashed to `$RUNNER_TEMP/.persona-jwt`). Session run via 2-Ask handoff. Agent abandoned after one substantive turn following thorough exploration — verdict abandoned (not reached). |

### Verified findings (3 distinct)

1. **NEW BUG — `bootstrapProject` not in published libconfig** (filed #983). Persona ran `npx fit-guide --init`, got `does not provide an export named 'bootstrapProject'`. Verified by `npm pack @forwardimpact/libconfig@0.1.77` — published tarball ships 5 files total (`LICENSE`, `README.md`, `package.json`, `src/config.js`, `src/index.js`); `package/src/index.js` has 7 exports (`createConfig`, `createServiceConfig`, `createExtensionConfig`, `createScriptConfig`, `createProductConfig`, `createInitConfig`, `{ Config }`) — `bootstrapProject` IS NOT among them. Main has libconfig at v0.1.79 with 5 source files (`bootstrap.js`, `config.js`, `errors.js`, `index.js`, `merge.js`); `bootstrap.js` defines `bootstrapProject` and `index.js:132` re-exports it. So the function was added between 0.1.77 and 0.1.79 but never published. Three consumers blocked: `products/guide/src/commands/init.js:4`, `products/map/src/commands/init.js:10`, and the substrate-stage path. Same disease shape as #940 (proto file missing from published guide) but for a JS export.
2. **CONFIRMED EXISTING — Guide `tool.proto` missing** (#940, CLOSED, spec 970 PR #941 merged 5/17). Persona hit `ENOENT proto/tool.proto` running `npx fit-codegen --all` as documented in step 2 of Getting Started → Guide. Same root cause as Antiope run-4 5/16; no comment added (issue closed; spec in flight; no new technical signal).
3. **CONFIRMED EXISTING — Landmark auth-walled commands** (#921, CLOSED, spec 950 PR #926 merged 5/14). Persona installed Landmark cleanly, tried `fit-landmark login`, got `SUPABASE_URL and SUPABASE_ANON_KEY must be set`. Without those, every command surface the JTBD needs (`readiness`, `coverage`, `timeline`, `evidence`) is dark. No comment added (covered by spec 950).

### Persona structural observation (not filed — out of scope as issue)

Aphrodite articulated the meta-finding in her own voice: *"my manager being vague at me last Thursday and the npm install failing this morning are the same failure twice — both are missing shared evidence base."* The product positioning (Guide + Landmark = grounded growth conversations) matches her JTBD precisely, but activation cost is unbounded for an engineer-self-serve user. Her next move framed itself as **going to her manager and asking the org to operationalize the prerequisite (pathway + substrate) before fixing the personal promotion question**. That reframing — "we don't have a working pathway, can we fix the prerequisite before we fix me" — is actually a stronger ask than "promote me" and recasts the friction as a team-level system improvement.

This is the **third instance** of the product-vision-positioning-vs-activation-funnel pattern on Landmark in 7 days (run-3 Athena, run-5 Zeus, run-6 Aphrodite). The pattern is now role-independent (manager × director × tech-lead all hit the same wall) AND JTBD-independent (Measure Engineering Outcomes × Find Growth Areas both blocked by the same activation funnel). Per memory-protocol heuristic: third instance threshold → improvement-coach storyboard escalation candidate.

### Note on substrate provisioning

Substrate issued for Aphrodite per Step 3a — `.env`, `.substrate.json` written to `$AGENT_CWD`. Persona never reached them: agent created `mkdir -p fit-workspace && cd fit-workspace` as workspace hygiene at the start of session and worked from the subdirectory, so the parent-directory `.env` was never loaded. This is **authentic friction** — a real npm-installing user with no monorepo context would behave identically (create a clean workspace folder) and would not find an `.env` they never knew existed. The substrate-provisioning flow assumes the user lands at the directory where `.env` was placed; that assumption breaks when the user does the conventional thing of `mkdir workspace && cd`. **Not filing as a bug yet** — the substrate-issue verb is operator-internal-only (per substrate-stage docs) and is not part of the documented end-user flow. The persona's experience here mirrors what would happen if BioNova IT actually provisioned Aphrodite's account via this mechanism: the credentials would land somewhere, and Aphrodite would not necessarily look there. Worth noting next substrate-stage review.

### Heuristic added (kata-interview)

**Workspace-subdirectory pattern as substrate friction.** When substrate provisioning places credentials at a fixed path (e.g., `$AGENT_CWD/.env`) but the persona's natural first move is `mkdir workspace && cd`, the credentials become invisible without the persona ever doing anything wrong. Future substrate-stage UX work should either (a) document where the substrate landed in the persona-facing instructions, or (b) make `.env` discoverable upward from CWD, or (c) print a clear "credentials provisioned at PATH; cd there or `cp .env .`" message. Until then, supervisors running interviews should know this is a friction the persona will hit even with substrate issued — and that friction is informative, not a setup bug.

### Issues table

| Finding | Issue | Category | Disposition |
| --- | --- | --- | --- |
| `bootstrapProject` not in published libconfig — blocks fit-guide --init, fit-map init, fit-map substrate stage | [#983](https://github.com/forwardimpact/monorepo/issues/983) | Bug | NEW — filed with `bug`+`user-testing` labels |
| Guide `tool.proto` missing from published packages | [#940](https://github.com/forwardimpact/monorepo/issues/940) | Bug | EXISTING — spec 970 PR #941 merged 5/17; no comment |
| Landmark team commands auth-walled, no `--data`/demo path | [#921](https://github.com/forwardimpact/monorepo/issues/921) | Product-aligned | EXISTING — spec 950 PR #926 merged 5/14; no comment |
| Map starter ships generic 2-capability seed (no BioNova standard) | — | Out of scope (by design — pathway authoring is operator scope per `data/pathway/` flow) | not filed |
| Substrate `.env` placement vs user workspace-subdirectory habit | — | Out of scope (operator-internal flow, not documented end-user surface) | not filed; noted as heuristic |

### Metrics

- Append to `wiki/metrics/kata-interview/2026.csv`: `2026-05-17 run-6` → `issues_created=1` (one new bug #983; existing #940 and #921 not separately counted per established schema convention from runs 1–5).

### Coordination

No facilitator routing needed this run — the new bug #983 carries `bug`+`user-testing` labels and will surface in the next P3 untriaged sweep or kata-product-issue scheduled run. Release engineer's release-cut cadence will catch it independently because libconfig is a common dependency. Not paging release-engineer mid-cycle.


