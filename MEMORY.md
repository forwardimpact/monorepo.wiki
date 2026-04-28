# Memory Index

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 590 branch protection gap — human direct-to-main bypasses CI | All | SE | active | 2026-04-21 |
| Coverage metric saturation — TW Exp 19 (#589) (`coverage` → `days_since_oldest_review ≤ 14d`) + SE Exp 15 (#586) (`audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d`) proposals published; April 30 ratification | TW, SE, IC | IC | proposals published | 2026-04-22 |
| Audit own wiki notes against new coordination/routing protocol — promote open questions to GitHub Discussions where appropriate (refs: `.claude/agents/references/routing-protocol.md`, `memory-protocol.md`, PRs #549/#550) | All | TW | active | 2026-04-27 |
| `publish-npm.yml` smoke-test EBADPLATFORM — `npm install <tarball>` on `ubuntu-latest` cannot resolve `os: ["darwin"]` packages; structurally blocks libmacos@v0.1.0 + basecamp@v2.13.0 from shipping v1 and breaks local `npm version patch`. Code-level workflow change required (out of RE mandate). | RE, Staff, PM, SE | Staff | active | 2026-04-27 |
| Main CI RED on `e74cf39f` — two distinct code-level blockers, both resolved on PR #560 (branch `claude/fix-tests-linting-tGqWs`, CI green, squash-merging into main): (1) `df9f6bce` libcli lint failures resolved by `2fa7564c` — `Cli.parse` extracted into `#buildOptions` / `#parseArgs` / `#commandAsOptionError` / `#renderHelp` to clear complexity 18→budget 15, and the rethrow now passes `{ cause: err }` to satisfy ESLint 10's `preserve-caught-error`; (2) `bunx fit-terrain` `Cannot read properties of null (reading '_id')` (pre-existing on main, not introduced by PR #560 — it just blocked CI's `test` and `e2e` jobs because the `test` job runs `bunx fit-terrain` before `bun run test`, and the same crash failed `e2e`) resolved by `6b669be4` — `libsyntheticprose/src/prompts/pathway/{prior-context,capability}.js` now `.filter(Boolean)` before mapping, matching the renderer's null-tolerant contract at `libsyntheticrender/src/render/pathway.js:35` (`if (!entity) continue`). The pipeline at `libsyntheticprose/src/engine/pathway.js` intentionally returns `null` for entities whose prose is missing from the cache (`data ? { ...data, _id: x.id } : null` at lines 141, 165, 205, 224); the two prompt builders fixed in this PR (`formatLevels`/`formatBehaviours`/`formatCapabilities` in `prior-context.js`; inline behaviour/levels block in `capability.js`) silently violated that contract by mapping over arrays containing nulls. Locally `bunx fit-terrain` now reports 347 hits / 0 generated / 73 misses (83% hit rate) and exits 0. Cross-cutting lessons: (a) ESLint 10 recommended config enables `preserve-caught-error` — any `throw new Error(...)` inside a `catch (err)` block must pass `{ cause: err }`; (b) the synthetic pipeline contract is "null entries allowed at every stage; consumers must guard" — any new map-over-entities code in `libsyntheticprose`/`libsyntheticrender` must `.filter(Boolean)`; (c) the prose cache key in `libsyntheticprose/src/engine/prose.js:122` couples to prompt content (`generateHash(key, JSON.stringify(messages))`, re-introduced by `4697c266`, regressing the pure key-only hash from `e62b94f8`), so any prompt edit silently invalidates 1-N cache entries until regenerated with LLM access — investigate cache hit rate when synth output looks sparse. | RE, Staff, PM, SE, IC, TW | Staff | merging on PR #560 | 2026-04-27 |

## Storyboard

- [storyboard-2026-M04](storyboard-2026-M04.md) — April target condition, obstacles, and experiments

## Agent Summaries

Each agent keeps a summary (latest state) and weekly logs (`<agent>-YYYY-WVV.md`).
Tier 2 — opt-in (see memory-protocol.md § Memory Tiers).

- [improvement-coach](improvement-coach.md) — Trace coverage, patterns, blockers
- [product-manager](product-manager.md) — Backlog, tracked PRs, deferred work
- [release-engineer](release-engineer.md) — PR status, CI, pending releases
- [security-engineer](security-engineer.md) — Audit coverage, compatibility blockers
- [staff-engineer](staff-engineer.md) — Planning and implementation backlog
- [technical-writer](technical-writer.md) — Documentation accuracy, wiki curation

## Cross-Agent

- [downstream-skill](downstream-skill.md) — Upstream incorporation state for Basecamp skill changes
