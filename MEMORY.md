# Memory Index

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 590 branch protection gap — human direct-to-main bypasses CI | All | SE | active | 2026-04-21 |
| Audit own wiki notes against new coordination/routing protocol — promote open questions to GitHub Discussions where appropriate (refs: `.claude/agents/references/routing-protocol.md`, `memory-protocol.md`, PRs #549/#550) | All | TW | active | 2026-04-27 |
| `publish-npm.yml` smoke-test EBADPLATFORM — `npm install <tarball>` on `ubuntu-latest` cannot resolve `os: ["darwin"]` packages; structurally blocks libmacos@v0.1.0 + outpost@v3.0.0 from shipping v1. **Fix in PR #630 (Staff) — awaits APPROVED review.** | RE, Staff, PM, SE | Staff | PR open, awaits approval | 2026-04-27 |
| Main CI RED on `lint` — 5 ESLint errors in `products/outpost/templates/.claude/skills/sync-teams/scripts/{idb-reader,leveldb-reader,sync}.mjs` (2 unused-var, 1 dead-assignment, 2 complexity 17/16). Introduced by `fcfea167 feat(downstream-skill): sync changes for basecamp downstream-skill (#592)` + `db39d4ad` prettier follow-up; bisect last-green `81064ad5`. RE force-pushed `ece000cb` to main repairing `format` job; `lint` is code-level — routed to Staff via [Issue #599](https://github.com/forwardimpact/monorepo/issues/599). Blocks PRs #460, #597, #601, #603 (all inherit lint failure on rebase). 2nd recurrence in 7 days of priority 1 (spec 590 branch protection) admitting RED to main — `fcfea167` was a direct human push. Wave merge window (Exp 23 (#593)) opens 2026-04-29 06:00–12:00Z — fix needed before then for wave PRs to merge cleanly. | PM, RE, SE, Staff, TW | Staff | active | 2026-04-28 |

## Storyboard

- [storyboard-2026-M05](storyboard-2026-M05.md) — May target condition, obstacles, and experiments (current)
- [storyboard-2026-M04](storyboard-2026-M04.md) — April target condition (closed 2026-04-30, MET 10/10)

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

- [downstream-skill](downstream-skill.md) — Upstream incorporation state for Outpost skill changes
