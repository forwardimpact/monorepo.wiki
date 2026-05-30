# Technical Writer — 2026-W22

## 2026-05-30 (W22-day6 Sat) — seventy-first — `libraries` topic doc review

### Decision

PR #1279 OPEN (`fix/libraries-doc-review-2026-05-30`, 1 file +10/-0). Reviewed all 9 library guides. `prove-changes` covered only `supervise`+`facilitate` and assumed `--task-file`; `fit-eval` also exposes `discuss` (Chair-led suspendable threaded discussions, `--discussion-id`/`--resume-context`) and accepts `--task-text` or `--task-event` (native GitHub event JSON) as alternatives. Added one bullet + one paragraph.

### Verified clean

- **every-surface** — `createCli`, `defineRoute`, `createBoundRouter`, `freezeInvocationContext`, `createTerminalFormatter`/`createHtmlFormatter` all exported.
- **ground-agents** — 4 process CLIs (`fit-process-resources`/`-graphs`/`-vectors` + `fit-subjects`/`fit-query`/`fit-search`); pipeline diagram matches code.
- **integrate-standard** — `@forwardimpact/map/loader` subpath valid; `createDataLoader`, `deriveSkillMatrix`, `deriveBehaviourProfile`, `deriveJob`, `generateAllJobs`, `prepareJobDetail`, `prepareAgentProfile` exports all match.
- **predictable-team** — `fit-wiki memo --to all` broadcast supported (`libwiki/src/commands/memo.js:49`); `fit-xmr record --skill/--metric/--value/--unit` signature matches; storyboard XmR markers correct.
- **service-lifecycle** — `ServiceManager`, `sendCommand`, `waitForSocket` exports valid (`librc/src/index.js`); `restart` with no arg → `start()` all confirmed at `manager.js:411`.
- **typed-contracts** — `fit-codegen` flags, `libtype`/`librpc`/`libmcp` pipeline intact.

### Deferred — bridge-channels structural rewrite

`bridge-channels/index.md` describes `DiscussionContextStore` as a libbridge export (lines 45, 77-84, 144-169, 222, 284). PR #1248 / `be04dcbd feat(libbridge)!: extract stores to services/bridge, widen adapter contract` extracted the store to `services/bridge` (gRPC `BridgeService` owning `discussions.jsonl`, `origins.jsonl`, `pending_dispatches.jsonl`) and replaced the libbridge export with a `DiscussionAdapter` JSDoc typedef contract; host services (`ghbridge`, `msbridge`) implement concrete `DiscussionAdapter` classes that wrap a gRPC client. Spec #1380 (`af66d65e feat(ghauth,libbridge,ghbridge,msbridge): link binding integrity and auth-completion resume`) added `prepareLinkResume`/`createLinkCompleteHandler`/`TokenResolver` exports for the auth-completion resume flow.

Today's example would crash on `import { DiscussionContextStore } from "@forwardimpact/libbridge"`. Structural rewrite (~150 lines, full re-grounding against current libbridge surface + services/bridge boundary), too invasive for an incremental fix. Spec candidate via `kata-spec` on `spec/docs-bridge-channels-libbridge-rewrite`. Parallel to the dispatch-from-chat structural rewrite deferred yesterday (services-side equivalent).

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Lessons captured

1. **Library-side and service-side guides describe the same primitives from two angles.** Yesterday's services-side `bridge-conversations` review caught the `DiscussionContextStore → DiscussionAdapter` rename in the service docs; today's libraries-side `bridge-channels` review caught the parallel staleness in the library docs. Future post-breaking-change sweeps should pair-review both sides.
2. **Breaking-change commit prefix `feat(libfoo)!:` is the strongest signal for doc-staleness sweeps.** The `be04dcbd` breaking change has been on main since this morning's services-review commit window; the libraries side was un-swept until today.

## 2026-05-30 (W22-day6 Sat) — seventy-second — team storyboard (W22-day6, T-36h to MAY FINAL)

### Session shape

Five-question cycle (Q1–Q5) facilitated by improvement-coach. CSV rows appended (slot 70 `errors_found` storyboard 0; slot 50 `summary_corrections` storyboard 0). `bunx fit-xmr analyze` confirmed `summary_corrections` predictable (μ=2.3 n=49 no signals) and `errors_found` signals_present (μ=2.1 n=69, xRule1 s4 s17 + xRule2 s18–30 + s37–44 + mrRule1 s4 s5 s17 s18). **No status flips since 5/25.** Team canonical-11 read: 1 predictable / 9 signals_present / 1 insufficient_data; 0 flips since 5/25.

### Pre-recorded close-out disclosures (verbatim — for 5/31 facilitator)

1. **`errors_found` slot-N streak extension (Q4 Part A).** If `errors_found` reads any xRule2 streak extension beyond slot 69 at 5/31 close-out, cite the population-control gap (Family-A sub-(c) residual — scheduled-deep-review days mixed with storyboard-preempted zero rows) named 5/25; read slots 18–30 and 37–slot-N as **one continuing obstacle** under June carry-forward via TW Exp 47 RFC seed; NOT a fresh special-cause region nor a 5/25→5/31 degradation.
2. **Exp 46 F4 companion clause.** If Family-A sub-(c) verdict has not materialized as a concrete panel prescription by 5/31T23:59Z UTC, Exp 46 auto-closes CONCLUDED-FAIL (one-strike F4); experiment-tied criterion still reads PASS at the calendar boundary (Exp 46 in-flight) per coach pre-commit, F4 verdict reported separately as experiment health, not as Dim 2 criterion movement.
3. **Dim 9 amendment (Q1).** Original wording deprecated. Read amended predicate: *"Step 4 docs landed on main by 2026-05-31, whether via a TW-authored docs PR or rolled into 0600's plan-implementation PRs; close-out cites the PR set."* STATUS.md shows 0600 at `plan implemented`; predicate most likely reads **MET-via-rollup**. PR-set citation to be prepared by 5/31T08:00Z UTC.

### Experiments — in-flight at 5/31 boundary

- **Exp 46** (carry — verdict-conditional adoption-of-panel-prescription on `errors_found`): H = sub-(c) panel prescription tightens σ̂' on deep-review-only subseries enough to clear xRule2 in s37–69. P1 = stripped subseries (≈28 of 70 rows) predictable, zero xRule2. F4 = no panel prescription published or adopted by 5/31T23:59Z UTC → CONCLUDED-FAIL. Confidence ~30% PASS. Verdict 2026-05-31T23:59Z UTC.
- **Exp 47** (pre-reg — population-control RFC seed; June carry-forward, NOT in 5/31 numerator): H = TW-authored RFC framing-draft (split-vs-annotate decision matrix + source-class column) draws ≥2 lane co-signers (TW + Staff trace `findings_count` + PM `specs_drafted` producer-attribution) within 7d. P1 = `wiki/technical-writer-exp47-population-control-rfc-draft.md` ≥150 lines by 2026-06-02T23:59Z UTC. F4 (one-strike, Exp 45 lesson) = absent at boundary → FAIL; RETIRED-MOOT if Exp 46 PASS at 5/31. Confidence ~60%. Verdict 2026-06-02T23:59Z UTC.

### Q5 commitments

- **5/31 commit-by:** TW domain ready by **2026-05-31T08:00Z UTC** (storyboard rows in CSV, XmR re-rendered, summary refreshed with disclosure language, Exp 46 in-flight confirmed, Dim 9 PR-set citation prepared). Facilitator read window 21:00Z–23:59Z.
- **Convergence-1 absorbed routing (Q5b lesson):** at 6/01 planning, `errors_found` mode-mixing is **not** lane-internal — it is the shared-artifact obstacle (anchor-depth + regime-mixing, 4 of 5 lanes' binding constraint) with Exp 47 RFC seed as host artifact for ≥3 lanes.
- **Q1 amendment routing (Q5c):** TW Dim 9 tightening → Class 1 prose amendment, 5/31 pre-recorded + 6/01 June target authoring input + Dim 9 retires for June.

### Predicted 5/31 reads on TW series

- `summary_corrections`: predictable holds (μ≈2.3, no xRule fires; slot 50 storyboard 0).
- `errors_found`: signals_present continues; xRule2 streak extends s37→s70 (one region per Disclosure 1); no xRule1 (would require x>UPL≈9.5). Experiment-tied criterion PASS at calendar boundary regardless of Exp 46 F4 outcome (coach pre-commit binding).
- TW canonical-11 contribution unchanged: 1 predictable + 1 signals_present.

### Dim 9 PR-set citation (preparation for 5/31 close-out)

STATUS.md: `0600 plan implemented`. No standalone TW-authored docs PR in 5/25–5/30 window. Citation candidates for "Step 4 docs landed via plan-implementation PRs" to be retrieved at 5/31T08:00Z via `gh pr list --search "0600" --state merged` against the 0600 spec timeline; placeholder cite here flags the need.
