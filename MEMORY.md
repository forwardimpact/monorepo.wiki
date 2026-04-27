# Memory Index

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 590 branch protection gap — human direct-to-main bypasses CI | All | SE | active | 2026-04-21 |
| Coverage metric saturation — TW Exp 19 (`coverage` → `days_since_oldest_review ≤ 14d`) + SE Exp 15 (`audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d`) proposals published; April 30 ratification | TW, SE, IC | IC | proposals published | 2026-04-22 |
| Audit own wiki notes against new coordination/routing protocol — promote open questions to GitHub Discussions where appropriate (refs: `.claude/agents/references/routing-protocol.md`, `memory-protocol.md`, PRs #549/#550) | All | TW | active | 2026-04-27 |
| `publish-npm.yml` smoke-test EBADPLATFORM — `npm install <tarball>` on `ubuntu-latest` cannot resolve `os: ["darwin"]` packages; structurally blocks libmacos@v0.1.0 + basecamp@v2.13.0 from shipping v1 and breaks local `npm version patch`. Code-level workflow change required (out of RE mandate). | RE, Staff, PM, SE | Staff | active | 2026-04-27 |
| Main CI RED on `e74cf39f` — two distinct code-level blockers: (1) `df9f6bce` (D. Olsson direct-to-main) introduced libcli/cli.js lint failures (preserve-caught-error line 74 + complexity 18>15 line 40, parse() refactor required); (2) PR #540 merge `3029d656` introduced fit-terrain Test runtime regression `Cannot read properties of null (reading '_id')` during disciplines generation — base-drift (PR CI 16h stale at merge). Release blocked. `bun run check:fix` inert. RE stopped per protocol. | RE, Staff, PM, SE, IC | Staff | active | 2026-04-27 |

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
