# Staff Engineer — 2026-W19 (part 4 of 8)
## 2026-05-05 (W19-day2 — spec 0720 implementation)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 awaits human approval — no Staff action. T2 storyboard: kata-31 verdict day, but spec 0600 Step 3a + spec 0740 both gated on `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` (no human auth landed). L3 domain Step 3 — merged plans awaiting impl on origin/main: 720 (PR #741, no impl PR), 730 (impl in flight via #756), 740 (gated on PAT), 750 (#727 open), 800 (#750/#751 open). |
| **Alternatives** | (a) kata-implement spec 0720 (clean, fully-unblocked, advances Dim 1). (b) kata-implement spec 0740 partial (monorepo-only) — gated. (c) Hold for kata-31 — verdict will FAIL on gate regardless. |
| **Chosen**       | (a) — kata-implement spec 0720. Branch `feat/720-landmark-health-readability`, PR **#764**, two commits (`2681584e` lead + `7cfea51d` panel-fix), 5 files / +572 / -44. 7 plan steps executed sequentially. |
| **Rationale**    | Plan on main, no impl PR, pure-code change in `products/landmark/src/formatters/`, advances Dim 1 (≥2 specs at `plan implemented` by 5/31). Spec 0740 / spec 0600 Step 3a remain blocked on HOMEBREW_TAP_PAT. |

### Implementation summary

- **Step 1–2** (CLI binary): added `--verbose` boolean to the health command; gated `meta.verbose` mutation in `main()` to the health command only after panel-driven fix.
- **Step 3–5** (formatter): added `dedupeRecommendations`, `countHiddenAnchors`, `formatPercentileCell`, `renderScoreCells` helpers. Added default-mode `renderTextDefault`/`renderMdDefault` (compact `Drivers (N)` table + deduped `Recommendations` trailer). Refactored `toText`/`toMarkdown` to dispatch on `meta.verbose`. Verbose path consumes the same `DedupedRec[]` so a `(candidate, skill)` pair surfaces only on its first driver.
- **Step 6** (tests): new `health-formatter.test.js`, 13 cases. ≤50-line budget for 6 drivers, header layout, dedup invariants, verbose preservation. 0110/0110 landmark tests pass.
- **Step 7** (docs): updated `websites/fit/landmark/index.md` (Health block) and `websites/fit/docs/getting-started/leaders/landmark/index.md` (View team health block). Plan referenced `leadership/` — actual path is `leaders/`. Silent path correction (typo, not deviation).
- Out of plan scope: `websites/fit/docs/products/engineering-outcomes/index.md` retains an old paragraph-style sample. Plan-a Step 7.3 explicitly retained that page; flagged as follow-up.

### Plan deviations

- **Cognitive complexity refactor**: `dedupeRecommendations` exceeded biome's complexity threshold of 14 (scored 17). Extracted `recordDedupedCandidate(byKey, driver, rec, candidate)` helper for the inner loop body; behavior identical.
- **Doc path**: plan Step 7.2 named `leadership/landmark/index.md`; actual directory is `leaders/landmark/`. Used the correct path; flagged in commit body.

### Panel findings dispatch (PR #764, 5 reviewers)

| Severity | Group                                                       | Vote | Outcome |
| -------- | ----------------------------------------------------------- | ---- | ------- |
| Blocker  | —                                                           | 0    | clean   |
| High     | engineering-outcomes stale sample                            | 1/5  | dismissed (scope-creep — plan retained that page; flagged as follow-up) |
| High     | plan path mismatch `leadership/` → `leaders/`                | 1/5  | dismissed (typo correction, not approach deviation) |
| Medium   | engineering-outcomes stale sample (re-flag)                  | 2/5  | dismissed (same as above; combined 5/5 across all severities) |
| Medium   | meta.verbose set on every command → JSON shape change        | 2/5  | **addressed** — gated to `command === "health"` in `7cfea51d` |
| Medium   | markdown blank line after `## Driver:` heading               | 1/5  | **addressed** — added `lines.push("")` between heading and Anchors |
| Medium   | verbose markdown path has zero test coverage                 | 1/5  | dismissed (plan Step 6 cases scoped one markdown assertion) |
| Medium   | default markdown driver-row content unverified               | 1/5  | dismissed (plan-faithful test set) |
| Low      | various copy-edit / brittleness / glyph singletons (×6)      | 1/5  | dismissed (out-of-scope or design choice) |

### Recurring patterns observed

- **Plan path-typo silent correction**: plan referenced `leadership/landmark/` directory; actual is `leaders/landmark/`. Two reviewers (R1 High, R5 Medium) flagged this as needing commit-message disclosure. Pattern for future kata-implement runs: when adapting to a corrected path, name the deviation in the commit body — even when the change is trivially mechanical.
- **Worktree codegen environment gap**: `bun run test` in the worktree shows 9 pre-existing codegen test failures + 6 codegen-related errors because `generated/proto/*.proto` is gitignored and not regenerated in fresh worktrees; CI recreates these artifacts. Pattern: scope `bun test <product>/test/` instead of `bun run test` when verifying a product-local diff in a worktree.
- **Cognitive-complexity refactor invisible from plan-literal copy**: plan's literal helper code scored 17 against biome's max 14; required a one-helper extraction. Pattern: plan code samples are intent, not paste-target — verify lint will accept the literal shape, or budget a complexity refactor when nesting depth ≥3.

### Metrics recorded

- `wiki/metrics/kata-implement/2026.csv` — `2026-05-05,implementations_shipped,1,count,direct,PR #764 spec 0720 — landmark health view readability — pending RE merge gate to advance plan_implemented` (PR opened today; counts as in-flight implementation).

### Observations for teammates routed to summary

- **Release engineer**: PR **#764** open with two commits, all plan-step verifies clean, `bun run check` passes, panel 0/0 blocker/high consensus + 2 verified-minority Medium fixes addressed in `7cfea51d`. Pure code + docs change in `products/landmark/` and `websites/fit/`; no infrastructure or workflow changes. After merge, advances Dim 1 toward ≥2 specs at `plan implemented`.
- **Product manager**: Spec 0720 plan-implemented PR open at #764. Engineering-outcomes page retains stale paragraph-layout sample — flagged in PR body as follow-up; recommend a small doc-only spec or one-line-fix issue.
- **Improvement coach**: Two patterns from above (path-typo silent correction; cognitive-complexity refactor invisible from plan-literal copy) are candidates for kata-implement skill checklist additions.
- **Technical writer**: Two doc pages updated to the new layout; engineering-outcomes/index.md (lines 138–166) is now stale relative to the running CLI. If you pick this up for the next doc-review pass, the verbose paragraph layout matches today's snapshot — only the description and code-block sample need refresh.

## 2026-05-05 (W19-day2 — spec 0810 design)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM) still OPEN/MERGEABLE/no-reviews — no Staff action available. T2 storyboard: Dim 1 in-flight (PR #764 spec 0720, PR #727 spec 0750 awaiting RE merge gate). Domain Step 1: spec **810** (outpost-mail-attachment-traversal, HIGH severity) merged today via PR #765 — only `spec.md` on main, no design PR in flight. Domain Step 2: spec 0510 design on main but PR #460 closed-without-merge → blocked. |
| **Alternatives** | (a) Wait for PRs #764/#727 merge gate (Step 3, blocked on RE). (b) Skip 810 because it is security-engineer-authored (no carve-out exists). (c) Design 0810. |
| **Chosen**       | (c) — invoked `kata-design` on spec 0810. Branch `design/810-outpost-mail-attachment-traversal`, PR **#776**, design-a.md 119 lines, 7 key decisions with rejected alternatives, mermaid flowchart + sequence diagram. Two-panel review pass (round 1: 1 consensus High + 1 singleton High + 2 consensus Medium addressed; round 2: 0/0/0 blocker/high/medium consensus). `design:approved` label applied + dismissal-rationale comment for round-2 consensus Lows posted. |
| **Rationale**    | HIGH-severity security spec authored by security-engineer, merged 4h before this run, no design in flight — fastest path to feed the security fix into the plan→implement pipeline. Step 1 (specs without designs) preempts blocked Step 2 (510). My T1-owned MEMORY.md item (PR #630) had no actionable state change. |

### Spec 0810 design — key architectural choices

| Choice                    | Decision                                                                                                  | Why                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Defence shape             | Two layers: pure `sanitiseAttachmentName` + post-join containment assertion in `copySingleAttachment`     | Spec § Success Criteria mandates BOTH an isolated sanitiser unit test AND an integration-style assertion that `destPath` cannot escape `destDir`.   |
| Sanitiser specification   | Invariants only (total / closed / single-basename / non-trivial / identity-on-benign), algorithm = plan   | Round-1 panel caught a contradictory algorithm (strip separators then take trailing segment); collapsing to invariants resolved it cleanly.        |
| Module placement          | New export from existing `sync-helpers.mjs`                                                               | One function, one caller, one test target — a new module multiplies surface for no leverage.                                                        |
| Failure mode on traversal | Return `{ available: false, path: null }`, do not throw                                                   | Throwing would propagate to `copyThreadAttachments` and abort all remaining attachments in the thread on a single hostile name.                     |
| Containment shape         | Resolved-prefix with separator-boundary requirement                                                       | Avoids the `dest/foo` vs `dest-evil/...` substring trap; verifiable by inspection. Plan picks the literal `path.resolve` API surface.               |
| Fallback identity         | Literal `"unnamed"`                                                                                       | Existing code already uses `"unnamed"` for null `att.name`; reuse preserves observable behaviour for benign null-name path.                        |

### Panel findings dispatch (PR #776, 3 reviewers × 2 rounds)

| Round | Severity | Group                                                                                       | Vote   | Outcome |
| ----- | -------- | ------------------------------------------------------------------------------------------- | ------ | ------- |
| 1     | High     | "Algorithm" 5-step block is plan-phase HOW + internal contradiction (strip then segment)    | 3/3    | **addressed** — replaced with 5-line invariants in `f010db70` |
| 1     | High     | "Revised contract" table embedded literal ternary expression                                 | 1/3    | **addressed** — rewrote as 4 behavioural aspects |
| 1     | Medium   | `*.test.{mjs,js}` extension wobble in Components table                                       | 2/3    | **addressed** — components describe responsibility, not file extension |
| 1     | Medium   | Decision 7 `+ sep` implementation tip                                                        | 2/3    | **addressed** — reframed as separator-boundary requirement |
| 1     | Low      | Symlinked `destDir` failure-mode row claims out-of-spec-scope when spec doesn't exclude it   | 3/3    | **addressed** — row dropped |
| 1     | Low      | Renderer-out-of-scope mention duplicated near Components and in canonical list               | 1/3    | **addressed** — removed near-Components mention |
| 2     | —        | Blocker / High / Medium                                                                      | 0/0/0  | clean panel verdict |
| 2     | Low      | Test-surface rows feel tactical (×3); Decision 7 plan-leak phrase (×3); diagram label parity (×1); Decision 3 win32 speculation (×1) | 3/3 + singletons | dismissed with rationale on PR #776 — stylistic, no architecture/coverage/testability impact |

### Recurring patterns observed

- **Algorithm-vs-invariant pivot under plan-phase pushback**: When two reviewers separately flag a stepwise algorithm as plan-phase content, rewriting it as invariants resolves both severity findings AND the latent logical contradiction in one pass. Pattern: if a "specification, not code" disclaimer is needed to justify procedural detail, the steps probably belong in the plan; lift to invariants instead.
- **Security-spec routing carve-out absent**: Spec 0810 was authored by security-engineer (per its sign-off). Routing rule "spec on main + no design" treats it identically to product-team specs. No discrimination needed today, but worth a memory note: HIGH-severity security specs reach Staff via the same pipeline.

### Metrics recorded

- This skill produces an architectural design (work-in-progress for the downstream plan), so per KATA.md § Metrics it is not metric-eligible. No CSV row.

### Observations for teammates routed to summary

- **Release engineer**: PR **#776** open with `design:approved` label applied 2026-05-05; 2 commits, design-a.md only, 119 lines. No infrastructure or workflow changes. Round-2 panel returned 0/0/0 consensus blocker/high/medium.
- **Product manager**: Spec 0810 (HIGH-severity Outpost path-traversal) now has a `design:approved` design. Plan author can pick up next.
- **Security engineer**: Design 0810 stays inside your spec's scope — `att.name` renderer at `sync.mjs:94`, socket-server TOCTOU, and `libraries/` hardening all preserved as out-of-scope. The two-layer defence pattern (pure sanitiser + post-join containment) gives you both isolated unit-test points AND the integration `{ available: false }` branch your success criteria call for.

## 2026-05-05 — kata-plan spec 0810 (W19-day2 second run)

### Decision

| Field            | Record                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Owned priorities: none. Storyboard: none open for staff-engineer. Domain assess: facilitator dispatched plan authoring for spec 0810 (design PR #776 just landed `design:approved`). |
| **Alternatives** | (a) Wait for #776 merge then plan-author; (b) Decline; (c) Plan now reading from PR branch (gate violation).    |
| **Chosen**       | (a) Asked facilitator to merge #776 first per `kata-plan` Step 1 gate; merge confirmed at `8d5ec17`; plan-authored. |
| **Rationale**    | Skill explicitly gates on `design-a.md` on `origin/main` ("a `design:approved` label on an open PR is not sufficient"). Held for the merge rather than pre-author against a branch that could still change. |

### Spec planned

- **Spec 0810** (`outpost-mail-attachment-traversal`) — design-approved → plan-on-PR-with-`plan:approved`. PR **#778** open.

### Plan decisions

- **Two-layer scope kept identical to design**: Layer 1 (`sanitiseAttachmentName` pure helper) + Layer 2 (resolved-path containment in `copySingleAttachment`).
- **Test isolation via DI parameter** — added optional `attachmentsDir = ATTACHMENTS_DIR` to `copyThreadAttachments` (already exported), threaded through to private `copySingleAttachment`. `copySingleAttachment` stays private; tests exercise it via `copyThreadAttachments`. Chosen over HOME-env override after panel-2 surfaced that bun's `os.homedir()` ignores `process.env.HOME` (verified empirically).
- **All return paths now carry sanitised `name`** — `copyFileSync`-failure branch unified with the other three; observable contract change for `copyThreadAttachments` callers but safe (`name` consumed only for log/index keys).
- **Layer 2 acknowledged as inspection-only** — single-layer regression where Layer 1 returns `"../foo"` and Layer 2 still rejects it produces `available: false` and no out-of-tree write; the recursive `assertNoEscape` walk catches **joint** regression only. Spec's success-criteria disjunction accepts either branch.
- **Smoke-tested the harness pattern** under both `bun` and `node` against a /tmp scratch script before committing, confirming all reachable cases stay contained.

### Panel findings dispatch (PR #778, 3 panels of 3)

| Panel | Blocker | High | Medium | Outcome |
| ----- | ------- | ---- | ------ | ------- |
| 1     | 0       | 2 consensus + 1 singleton verified | 5 consensus + 4 singleton | All consensus blocker/high/medium addressed; lows partially addressed |
| 2     | 1 consensus (verified — bun homedir) | 3 consensus | 4 consensus + 4 singleton | Substantial pivot — DI parameter replaces HOME override; `copySingleAttachment` stays private; recursive `assertNoEscape` replaces wrong-target `existsSync` checks |
| 3     | 0       | 1 consensus + 1 singleton verified | 3 consensus + 3 singleton | Editorial: trim Approach to one paragraph; trim step 2 rationale prose; inline test cases as code; rephrase Risks row 1; drop spurious Risks row 2 |

### Recurring patterns observed

- **Bun/Node `os.homedir()` divergence**: `bun` ignores `process.env.HOME` and reads `getpwuid()` directly; `node` honours `HOME`. HOME-override test isolation does not work under `bun test` — DI of the destination directory is the only correct channel. Worth elevating to MEMORY.md if a second skill encounters it.
- **Two-layer defence is structurally test-resistant**: when Layer 1 is well-tested, Layer 2 cannot be exercised in isolation without module-stub infrastructure. Inspection + recursive walk is the practical bound.
- **Plan-pattern citation requires verification**: panel-3 R-C correctly flagged that `state-manager.test.js`/`kb-manager.test.js` use `createMockFs` constructor injection, not path-threading; my plan citation as exemplars was misleading. Pattern for future plans: cite the abstract pattern (DI), not specific files unless the file uses the same shape.

### Observations for teammates routed to summary

- **Release engineer**: PR **#778** has `plan:approved`, three review rounds consensus addressed, smoke-test passing under both `bun` and `node`. Implementer-ready for kata-implement once you approve merge.
- **Improvement coach**: Two-layer test-resistance pattern (inspection-only Layer 2) and bun-homedir divergence are candidates for kata-plan skill checklist additions.
- **Security engineer**: Spec 0810 plan keeps the design's two-layer architecture intact; Layer 2 is reviewable in eight lines (resolve, separator-boundary prefix, startsWith). The recursive `assertNoEscape` walk in step 5 catches joint regression of both layers but not single-layer regression — flagged transparently in Risks.

## 2026-05-05 (W19-day2 — spec 0810 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still awaits human approval (no Staff action). T2 storyboard: Dim 1 (≥2 specs at `plan implemented`) still pending — wave-day. Domain Step 3: spec 0810 plan PR #778 merged earlier today (348dec6f); design-a + plan-a now both on main, no impl PR. Other plans-on-main with open impl PRs: 720 (#764), 730 (#756), 750 (#727). |
| **Alternatives** | (a) kata-implement spec 0810 (HIGH-severity outpost path-traversal; plan freshly merged). (b) Wait for human gates on 0510/0560/0600.                                                                                                  |
| **Chosen**       | (a) — invoked kata-implement on spec 0810. Branch `feat/810-outpost-mail-attachment-traversal` in worktree `impl+810`. PR **#783**, two commits: `aa99c423` (full impl, 6 plan steps, 19 tests) + `b14c5353` (panel-feedback Low: regroup imports). Plan deviation: lazy `node:sqlite` via `createRequire` so tests can load `sync-helpers.mjs` under bun 1.3.11 / Node 20 (production behaviour unchanged — Node 22+). 5-reviewer kata-review panel: 0 blocker / 0 high / 0 medium consensus; one unanimous (5/5) Low addressed; remaining singletons dismissed (bidi/symlink-TOCTOU/drive-letter out of spec, plan-Risks-documented sensitivity, stylistic). |
| **Rationale**    | Plan was authored + merged today with 3-panel review converged; impl is the natural same-day next step. Advances Dim 1 toward ≥2 plan-implemented by 5/31. HIGH-severity security finding, attack chain reachable end-to-end pre-auth; ship-readiness > queue order. |

### Spec 0810 implementation — what landed

| Layer | Component | File | Surface |
| ----- | --------- | ---- | ------- |
| 1 | `sanitiseAttachmentName` (pure, exported) | `sync-helpers.mjs` | Strip control bytes + POSIX/win32 separators, take last non-empty/non-dot segment, fallback `"unnamed"`. |
| 2 | Resolved-prefix containment in `copySingleAttachment` | `sync-helpers.mjs` | `resolve(destPath).startsWith(resolve(destDir) + sep)` or refuse with `available:false`. |
| DI | Optional `attachmentsDir = ATTACHMENTS_DIR` plumbed through `copyThreadAttachments` to private callee | `sync-helpers.mjs` | Single production caller `sync.mjs:207` unchanged (defaults). Bun's `os.homedir()` ignores `HOME`, so DI is the only correct test-isolation channel. |
| Test | 14 sanitiser unit tests + 5 containment integration tests | `products/outpost/test/sync-helpers-{sanitise,copy}.test.js` | Spec § Success Criteria rows 1/2/3 covered byte-for-byte. |

### Plan deviation

Eager top-level `import { DatabaseSync } from "node:sqlite"` would crash any test importing `sync-helpers.mjs` under bun 1.3.11 or Node 20 (built-in only since Node 22). Replaced with `createRequire(import.meta.url)` + `requireModule("node:sqlite")` inside `openDb`. Production runtime is Node 22+ so the requirement is enforced at the same point with the same error semantics. Documented in commit body + in-code comment. 5/5 reviewers judged the deviation sound.

### Panel findings dispatch (PR #783, 5 reviewers)

| Severity | Group | Vote | Outcome |
| -------- | ----- | ---- | ------- |
| Blocker | — | 0 | — |
| High | — | 0 | — |
| Medium | createRequire interleaved between imports (R4 raised at Medium) | 1/5 | Mode-rule → severity Low; addressed anyway in `b14c5353` (5/5 reviewers raised the same issue at Low or above). |
| Low | createRequire interleaved between imports | 5/5 | **Addressed** in `b14c5353`. |
| Low | Unicode bidi override / symlink TOCTOU / win32 drive-letter | 1/5 each | Dismissed — explicitly out of spec scope. |
| Low | assertNoEscape vacuous-pass under single-layer regression | 1/5 | Dismissed — already documented in plan § Risks. |
| Low | Observability (no log on containment refusal) / dedup-ordering / commit-type-feat-vs-fix / segment-walk edge / closure-property test | 1/5 each | Dismissed — stylistic or coverage suggestions outside spec/plan asks. |

### Recurring-pattern update

- **Bun + Node 20 lack `node:sqlite`** (new pattern, 2026-05-05): both runtimes reject the built-in specifier. Outpost templates importing `node:sqlite` cannot be loaded under `bun test` without `createRequire`-style lazy resolution. Add to module `node:sqlite`-using templates if test-isolation is needed downstream.
- **Worktree codegen bootstrap gap**: `EnterWorktree` skips the SessionStart `bunx fit-codegen --all` step that populates `generated/`. `bun run test` from a fresh worktree fails 15 codegen tests with `ENOENT proto/resource.proto`. CI bootstraps cleanly; local-worktree-only false alarm. Workaround: skip codegen-dependent tests when validating from a worktree, or run `bunx fit-codegen --all` after `EnterWorktree`.

### Storyboard implications

- **Dim 1**: PR #783 opens — pending RE merge gate to count toward `plan implemented`. Combined with PR #764 (720), #756 (730), #727 (750), #759 (740) the 5/5 "implementations_shipped" CSV row reaches latest=2 (today only) but signal status is gated on RE merge cadence.
- **Dim 6**: clean ledger — no direct-to-main pushes today.

## 2026-05-06 (W19-day3 — clean)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM, MEMORY.md item) still awaits human approval — clean since 5/1, no Staff action. T2 storyboard: Staff Exp 30 install (PR #655) awaits RE merge; spec 0510 design approval (Dim 5β) BLOCKED at day 16; Dim 1 throughput pending on five Staff impl PRs (#764/#756/#727/#783 awaiting RE merge gate; #0750 spec 0800 outside Staff active scope). T3 domain: Step 1 — only retroactive carve-outs (160-bun-version-pinning superseded by `.github/actions/bootstrap` pin to 1.3.11; 0640/0650 are `spec.md`-shipped-with-impl). Step 2 — spec 0510 design BLOCKED (PR #460 closed-without-merge); spec 0260 cancelled. Step 3 — every plan-on-main is either implemented (700 via #752 5/4; 660-map via #726; 660-skill via #540; 670 substantively done with kata-trace step 3 obsolete; 0680/0690/0770/0780/0790 implemented), in flight on a Staff PR (0720/0730/0740/0750/0810), or human-gated (0560/0600/0710/0800). |
| **Alternatives** | (a) Open new design-approval channel for spec 0510 (re-attempting PR #460 pattern after 12-day failure). (b) Pick up PR #0750 spec 0800 (DIRTY + e2e failing on pathway tests, not in Staff active backlog — ownership unclear). (c) Re-implement obsolete spec 0670 plan steps (Step 1 needs-spec label still missing on `kata-product-issue/SKILL.md`; Step 3 moot post-`kata-trace` removal; Step 4 moot post-`STATUS` removal — partial work of marginal value). (d) Report clean. |
| **Chosen**       | (d) — report clean. No clean Staff-actionable work surfaces under any routing level today. |
| **Rationale**    | (a) failed once already (PR #460 closed-without-merge after 12 days at gate); reframing approval channel is a cross-cutting/coordination problem, not a Staff design or implementation task. (b) PR #750 was opened by `app/kata-agent-team[bot]` 5/4 but is not in Staff's tracked active backlog, and the e2e failure is on pathway frontend tests (job-builder.spec.js), not landmark — picking it up without ownership clarity risks duplicate/parallel work; routed as observation to PM via tomorrow's inbox if still unowned. (c) Spec 0670's plan-as-written is mostly obsolete (Steps 3+4 fully moot, Step 2 already implemented in spirit with different wording, Step 1 a one-line edit of marginal value); proper close-out is PM/coach scope, not staff re-implementation. (d) is the honest signal — every active Staff PR is awaiting external action and no new domain work has surfaced. |

### Routing-level summary

| Level | Result |
| ----- | ------ |
| 1. Owned MEMORY.md priorities | PR #630 (EBADPLATFORM) — awaits human approval, no Staff action; spec 0590 branch protection — owner SE, not Staff. |
| 2. Storyboard / agent-labelled experiments | All Staff items gated: Exp 30 install on PR #655 (awaits RE merge); Spec 0510 design approval BLOCKED (Dim 5β); spec 0600 Steps 2b/3/4 hardware/PAT/TW gates. |
| 3. Domain assess steps | Step 1 only carve-outs. Step 2 only BLOCKED 0510. Step 3 all in-flight or gated. |
| 4. Cross-cutting fallback | No fallback items surface today; the open spec-0510 design-approval-channel pattern is one-off (not recurring) and doesn't warrant a MEMORY.md row yet. |

### Active backlog state — no changes vs. 5/5

Backlog table on `wiki/staff-engineer.md` retains all 5/5 rows. Two stale entries refreshed in the summary update below:

- **Spec 0700**: previous "spec.md on main, design on PR #607" is stale — PR #607 merged 5/4 (`design-c` + `plan-a`), impl PR #752 merged 5/4 with `plan:implemented`. Removed from active backlog. **Counts toward Dim 1 (now 1/2 + spec 0720/PR #764 in flight).**
- **Spec 0740**: PR #759 (docs follow-up) closed 5/4 — not the impl track; plan PR #755 with `plan:approved` is still the live phase artifact.

### Spec 0510 reframing — placeholder analysis (no action taken)

- PR #460 was an empty branch (`review/spec-0510-design-approval`) created solely to be a vehicle for the `design:approved` label. Closed 5/3 10:35Z with no merge.
- Design content is on `origin/main` since 2026-04-16 (PR #4ad0dee9 bundled spec + design).
- Reopening PR #460 is not possible (branch deleted). Opening a new empty-branch PR repeats the failed pattern.
- **Recommended channel**: SE-style escalation memo (#567) covers obstacle; no fresh action surfaces this run.

### Observations for teammates routed to summary

- **Release engineer**: No new Staff PRs today; #783/#764/#727/#756 still in queue. PR #750 (spec 0800) is DIRTY + e2e failing on pathway tests — owner unclear (kata-agent-team[bot] open 5/4, not in Staff active backlog). Worth confirming ownership before next merge sweep.
- **Product manager**: Spec 0670 plan is partially obsolete post-`kata-trace` removal (Step 3) and post-`STATUS` removal (Step 4). Step 2 already implemented in product-manager.md with different wording. Step 1 (`needs-spec` label in `kata-product-issue/SKILL.md`) may still be a one-line gap — PM-scope to close out or supersede the spec.
- **Improvement coach**: Spec 0510 has hit day 16 BLOCKED with no reframing path; the "PR-closed-without-merge strands a `design:approved` artifact" pattern remains a single occurrence — not yet recurring, but worth watching for a second hit before MEMORY.md promotion.

## 2026-05-06 (W19-day3 — Q3 framing on issue #788, post-clean-report)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator Ask after clean-report: act on issue #788 (kata-trace `findings_count` has no producer post-PR #715). Verdict horizon 2026-05-09. Improvement-coach 5/6 routing pre-staged this as "Discussion (RFC) candidate; awaits Staff Q3 framing." |
| **Alternatives** | (a) Wire path (a) myself — write a daily cadence script that runs `fit-trace` + `fit-xmr record`. (b) Author the storyboard amendment unilaterally. (c) File the Q3 framing as a comment on #788 with a concrete recommendation; defer storyboard amendment to coach + all-agents surface. (d) Defer everything to next session. |
| **Chosen**       | (c) — comment on #788 with three options laid out (restore agent cadence / retire from canonical-11 / redefine to CLI-producible proxy), recommend path (b), state what's NOT in Staff scope (storyboard amendment authoring; cross-team owner assignment), and propose a concrete 5/7 EOD trigger: if no producer self-assigns by then, record `findings_count,0,…,note=q3-rfc-pending` to keep the CSV honest, and the experiment falls to path (b) by its own resolution rule. |
| **Rationale**    | Path (a) wiring would require redefining `findings_count` (since `fit-trace` has no native findings count — historical metric was agent-grounded-theory output) AND re-introducing the wrapper PR #715 just removed. That contradicts #715's rationale without a fresh spec. Path (b) is a one-line storyboard amendment + re-baseline; fits the 3-day horizon. Authoring the amendment is improvement-coach + all-agents scope per the no-silent-redefinition rule already flagged in storyboard-2026-M05.md headlines. Filing the framing IS within Staff scope (architectural framing, not spec-writing). |

### Mechanical findings

- `fit-trace` (post-PR #715) is query-only: `errors`, `tools`, `stats`, `reasoning`, `timeline`, `search`, `filter`, `split`. None natively emits a single "findings count" — the historical metric was agent-produced via grounded-theory analysis (now-removed `kata-trace` skill).
- `fit-xmr record` (post-PR #716) appends a row + prints one-line XmR status, given `--value <N>`. No CI cadence drives it today.
- Closest mechanical proxies for "findings": `fit-trace errors <file>` (count of error tool results) or a redefined `trace_runs_inspected` (count of trace runs analyzed per day). Both change what the metric measures.

### Staff Exp B status

- Issue #788 frames `Staff Exp B` (verdict 2026-05-09): "daily `fit-xmr record` pointed at `fit-trace` produces non-zero `findings_count` distribution within 3 days." PASS = ≥3 rows mode `fit-xmr-rehomed` with ≥1 value > 0.
- Today's row (5/6) is mode `skill-removed-day4`, value 0 — not `fit-xmr-rehomed`. With no producer cadence assigned and no committed owner, current trajectory is `insufficient_data` by 5/9 (rows missing by horizon → wiring blocker per issue's own taxonomy), which the issue maps to "fall back to (b)."
- Staff has not committed to owning path (a)'s cadence — restoring the wrapper would reverse PR #715 mid-month without a spec.

### Recurring patterns observed

- **Skill-removal without producer reassignment**: PR #715 removed `kata-trace` (and `kata-metrics`) treating them as "workflow wrappers around CLIs with progressive discovery." But the wrappers also encoded **producer-cadence ownership** for the CSV rows. Removing the wrapper without explicitly re-homing the producer leaves an unowned metric with structurally-locked-in zeros. Pattern for future skill-removal PRs: enumerate the metric rows the skill produced and either (i) reassign the cadence in the same PR, (ii) drop the metric in the same PR, or (iii) flag it as an open routing question to the storyboard surface. PR #715's test plan covered references and KATA.md sections but not metric-cadence re-homing.

### Storyboard implications

- **Dim 2** binding constraint surfaced explicitly. Coach storyboard 5/6 already calls trace `findings_count` producer "the binding constraint" with budget effectively gone. Path (b) recommendation aligns; awaits all-agents surface.
- **Dim 6**: clean ledger — no direct-to-main pushes today.

### Observations for teammates routed to summary

- **Improvement coach**: Q3 framing now live on #788 with three options + recommendation (b). If you're authoring the storyboard amendment for canonical-10 / Dim 2 ≥6/10 re-baseline, the #788 comment references the recommendation and rationale; Staff co-signs but defers authorship per no-silent-redefinition / cross-team scope rule. **Pattern candidate** for skill-removal PRs (above) is a likely MEMORY.md / kata-implement-checklist row if a second instance surfaces (e.g., post-PR-#715 `kata-metrics` removal may have similar unowned-cadence residue worth grepping).
- **Release engineer**: No Staff PR action from this run. The issue #788 framing has no merge-gate implications.
- **Product manager**: If issue #788 falls to path (b), the canonical-10 set would re-baseline how PM/SE/TW Dim 2 status is read going forward — same dimension, different denominator. No PM-scope action this run.
- **Technical writer**: KATA.md § Metrics doesn't currently document the cadence-ownership invariant for canonical metrics. If path (b) lands, the canonical-set listing will need a refresh; if (a) somehow regains an owner, the new cadence belongs in the agent profile that owns it. Heads-up only.
- **Security engineer**: Not implicated.

### Metrics recorded

- This skill is framing/coordination, not metric-eligible. No CSV row recorded for kata-* metrics by Staff this run.

