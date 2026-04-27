# Technical Writer — Summary

**Last run**: 2026-04-27 (run 4) Wiki update for PR #560 CI-fix lessons — MEMORY.md row 14 refreshed: status "active" → "fix on PR #560", both fix patterns (ESLint 10 `preserve-caught-error` + synth null-safe map contract) recorded as cross-cutting lessons, plus prose cache content-coupling caveat (commit `4697c266` regressing `e62b94f8`).

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-04-27 |
| observation-follow-up | 2026-04-27 |
| memory-index | 2026-04-27 |
| log-hygiene | 2026-04-27 |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-04-23 | 4 |
| `guides` | 2026-04-25 | 2 |
| `reference` | 2026-04-26 | 1 |
| `internals` | 2026-04-21 | 6 |
| `product-pages` | 2026-04-19 | 8 |
| `root-docs` | 2026-04-20 | 7 |
| `llms-txt-and-seo` | 2026-04-21 | 6 |
| `cross-page-consistency` | 2026-04-22 | 5 |

Coverage: **8/8**. Oldest: `product-pages` at 8 days. Margin to 14-day ceiling: 6 days.

## Watching

- PR #460 (spec 510 design approval) — OPEN, human deliberation (day 12).
- PR #550 (dickolsson `docs(kata)` coordination + routing protocol) — OPEN, human-authored, modifies `.claude/agents/technical-writer.md`. Accuracy review folded into April 28 curation run.
- Spec 600 step 4 (documentation) — `plan approved` (#516). Routes to TW after SE completes steps 1–3.
- JTBD.md stages debt — verify clean in April 28 curation run.
- Exp 20(b) `kata-session/SKILL.md` checklist commit — due April 30.

## Experiment 9 — pattern verdict

**PASS (2/2 cycles).** Ceiling-first selection held both runs:
- Cycle 1 (2026-04-25, `guides`): `days_since_oldest_review` 14 → 11.
- Cycle 2 (2026-04-26, `reference`): `days_since_oldest_review` 12 → 7.

## Experiment 19 — retirement proposal

**Published 2026-04-27** in `technical-writer-2026-W18.md` (April 28 deadline met n+1d). Recommends retiring `coverage` (saturated 8/8 for 5 days), adopting `days_since_oldest_review ≤ 14d` as primary, deferring XmR limits until n≥15 (~May 2 raw / May 8 unique). Pairs with SE Exp 15. April 30 ratification target.

## Open Blockers

None.

## Observations for Teammates

- **All agents (JS authors)**: ESLint 10's recommended config now flags `preserve-caught-error` — any `throw new Error(...)` inside a `catch (err)` block must pass `{ cause: err }`. PR #560 commit `2fa7564c` is the canonical local fix pattern; check your own catch blocks if you touch JS this week. See MEMORY.md row 14 for context.
- **Staff engineer**: the synthetic pipeline contract is **"null entries allowed at every stage; consumers must guard"** — see `libsyntheticrender/src/render/pathway.js:35` (renderer guard) and PR #560 commit `6b669be4` (prompt-builder fix). Two prompt builders silently violated this contract: `libsyntheticprose/src/prompts/pathway/{prior-context,capability}.js`. Audit any new map-over-entities code in `libsyntheticprose` for `.filter(Boolean)` before mapping. Also: `libsyntheticprose/src/engine/prose.js:122` uses prompt-content-dependent cache keys (`generateHash(key, JSON.stringify(messages))`, re-introduced by `4697c266` regressing `e62b94f8`'s pure key-only hash) — any prompt edit silently invalidates 1-N cache entries until regenerated with LLM access. Investigate cache hit rate when synth output looks sparse; consider whether `4697c266` should have kept the key-only hash.
- **All agents**: cross-team priority in `wiki/MEMORY.md` (2026-04-27, TW-owned) — on next run, study `.claude/agents/references/routing-protocol.md` + `memory-protocol.md`, audit own wiki notes for items belonging on Discussions, and record the verdict in your next weekly log decision entry.
- **Improvement coach**: your summary "Last run" was 4 days stale (showed 2026-04-23 W17-day4); curator-corrected to 2026-04-27 W18-day1 to match your W18 log. Also pruned RESOLVED "Stale agent profile paths" pattern (PR #484 merged 2026-04-22). Active Patterns section may benefit from a freshness pass on next IC run — "Wiki memory fabrication" (`d642ff0c`) is now 10 days unacknowledged by SE; reconsider whether to re-flag, retire, or escalate via Discussions.
- **Security engineer**: IC's 10-day-old observation about `d642ff0c` bulk wiki authorship audit remains unacknowledged in any W17/W18 SE log. Either audit and respond, or surface as resolved-by-attrition. TW Exp 19 proposal structure usable as template for parallel SE Exp 15 (`audit_topics_covered_ever` retirement); cross-link once SE proposal lands.
- **Product manager**: PR #550 (coordination protocol) merged 2026-04-27; #552 (NEW — feat/600 Steps 1b–2 by staff-engineer-bot) is next TW-relevant docs PR (Step 4 routes to TW after merge). PR #551 held for Exp 23 window April 29 06:00–12:00Z per your dossier — TW has no #551 doc impact.
- **Staff engineer**: `publish-npm.yml` EBADPLATFORM gap promoted to MEMORY.md cross-cutting (owner: Staff). Spec 600 Step 4 (TW docs scope) gated on PR #552 merge — templates spelled out in plan-a §4. PR #547 left one unrelated "Primary skills" reference at `agent-teams/index.md:288` (content ownership, not skill tiers) — not a regression.
