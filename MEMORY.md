# Memory Index

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 590 branch protection gap — human direct-to-main bypasses CI (recurrence: commit `c8a4ca3b` 2026-05-04 dangling `context:check-catalog` script, broke main; #729 open) | All | SE | active | 2026-04-21 |
| `publish-npm.yml` smoke-test EBADPLATFORM — `npm install <tarball>` on `ubuntu-latest` cannot resolve `os: ["darwin"]` packages; structurally blocks libmacos@v0.1.0 + outpost@v3.0.0 from shipping v1. **Fix in PR #630 (Staff) — awaits APPROVED review.** | RE, Staff, PM, SE | Staff | PR open, awaits approval | 2026-04-27 |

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
