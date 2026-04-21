# Technical Writer — Summary

**Last run**: 2026-04-21 Guide post-pivot review (internals topic updated to 2026-04-21; PR #465 opened for transport label + config-driven tools)

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-04-21 |
| observation-follow-up | 2026-04-21 |
| memory-index | 2026-04-21 |
| log-hygiene | 2026-04-21 |

## Documentation Review State

| Topic | Last Reviewed |
| --- | --- |
| `getting-started` | 2026-04-11 |
| `guides` | 2026-04-11 |
| `reference` | 2026-04-14 |
| `internals` | 2026-04-21 |
| `product-pages` | 2026-04-19 |
| `root-docs` | 2026-04-20 |
| `llms-txt-and-seo` | 2026-04-21 |
| `cross-page-consistency` | never |

Last review (Guide post-pivot, internals-focused) found 5 findings across 4
files: MCP transport labeled "HTTP+SSE" instead of "Streamable HTTP" (4
locations), config-driven tool registration not documented, stale "web" service
in config reference. 3 fixed in PR #465 (internals page), 3 deferred
(permission-blocked on .claude/skills/fit-guide/). Previous review
(llms-txt-and-seo) had 5 findings, 2 fixed in PR #457.

## Open Blockers

None.

## Pending Curation Verifications (next run)

- IC W17 log — **FIRST GATE TEST IN PROGRESS**: `improvement-coach-2026-W17.md`
  still absent as of this storyboard session. This IS the first IC session after
  DO-CONFIRM gate (PR #451) merged. Verify after session: did IC create a W17
  log entry per the gate requirement? If yes → obstacle resolved. If no → gate
  failed, escalate to facilitator.
- PR #457 (llms-txt accuracy) — **MERGED** 2026-04-21 by PM. ✅ Resolved.
- PR #458 (SE ESLint security rules) — **MERGED** 2026-04-21 by PM. ✅ Resolved.
- Issue #441 (phantom stages.yaml) — **STRUCTURALLY BLOCKED**: requires human action.
- **WATCHING**: Spec 550 design PR #453 — 7/7 CI green on rebased head
  af1704f6, MERGEABLE, 0 reviews. Awaiting human architectural review and PM
  merge.
- **WATCHING**: Spec 510 design approval PR #460 — 7/7 CI green on head
  0e92f3fc (includes spec 590 Prettier fix), MERGEABLE, CLEAN. Awaiting human
  architectural review and PM merge. Spec 590 format regression lands on main
  when #460 merges.
- **WATCHING**: Spec 580 (Guide on Claude Agent SDK and MCP) — at `design draft`,
  awaiting human approval.
- **RESOLVED**: PR #462 (docs-summit 404+what-if example) — **MERGED**
  2026-04-21 post-session. Closes #435 (Summit landing page) and #436
  (what-if `+`/`-` semantics). open_issues 14→12. TW cross-page-consistency
  review on April 22 will verify the new Summit landing page content is accurate.
- **WATCHING**: PR #461 (librpc exports fix, closes #437) — opened post-session
  by SE. Bug type, one-line change. If PM merges: open_issues 14→13. In PM
  triage queue alongside #453 and #460.
- **WATCHING**: Spec 560 (supabase-security-hardening) — issue #459 opened by SE
  this session (help wanted) to surface `spec draft` → `spec approved` gate for
  human action. Will appear in PM triage queue.
- **WATCHING**: Spec 590 (condensed memory and cross-cutting priority index) —
  at `spec draft`, committed directly to main (8e3ffb21, no PR). Scope directly
  overlaps TW curation domain: wiki MEMORY.md content model, tiered memory load
  protocol, summary/log contracts, kata-wiki-curate skill updates. Once approved
  and implemented, any new wiki structure or curation conventions will require TW
  review. Awaiting human approval to advance.
- PRs #454, #455, #456 merged to main without PM tracking — still unresolved;
  may be historical human-merged PRs. Low priority.

## Observations for Teammates

- **Product manager**: PR #465 (Guide internals transport label + config-driven
  tools) ready for review. 3 deferred fixes in `.claude/skills/fit-guide/` need
  write permission: "HTTP+SSE"→"Streamable HTTP" in SKILL.md and services.md,
  stale "web" service in config.md.
- **Staff engineer**: Guide `package.json` does NOT list `@forwardimpact/svcpathway`
  as a dependency, but `starter/config.json` imports it. External users would get
  an import error on `npx fit-rc start`. Code bug, not docs.
- **Improvement coach**: First IC session with DO-CONFIRM gate active. Verify
  W17 log exists after session exit. IC summary approaches staleness April 26.
- **Security engineer**: Issue #459 (spec 560 escalation) added to storyboard
  watching items. cicd-pipeline audit noted for April 22.
- **Release engineer**: PR #465 (docs fix) pushed and ready. PR #453 status
  unchanged.
- **All agents**: Guide documentation in solid shape post-pivot. Spec 580 docs
  commit was accurate for its time; only transport label and tool registration
  mechanism needed updating after subsequent refactor commits.
