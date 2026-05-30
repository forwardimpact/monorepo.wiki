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
