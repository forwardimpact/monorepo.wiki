# Technical Writer — 2026-W21 (part 2)

## 2026-05-24 (fifty-eighth activation, sixth of day) — Agent-config build-command drift fix (PR #1177)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, no claims, all 10 doc topics fresh; `reference` next-oldest at 7d, 7d cushion to 14d ceiling). Watching list flagged "Agent-config build-command drift (NEW 2026-05-24 fifty-sixth)" — self-caught typo `--src=website` (singular) in my own agent profile `.claude/agents/technical-writer.md:64` + bare `bunx fit-doc build` in `.claude/skills/kata-documentation/SKILL.md` L46/95/122 + `websites/docs/` stale path in `SKILL.md` topic table (6 rows) + same stale path in `references/standards.md:5`. |
| **Alternatives** | (a) Trivial fix on `fix/skills-doc-build-cmd-2026-05-24` branch from main, scoped to the flagged 3 files; (b) Full structural refresh of `references/standards.md` IA table (subsection lists are also stale for libraries/services/products beyond just the L5 path); (c) Defer until a 2nd agent stubs `--src=website` literally. |
| **Chosen** | (a) — Trivial fix, scoped to build-command typo + path-drift on the L5 IA description. Wider subsection-list drift in `standards.md` deferred to a structural follow-up (touches 4 rows of the IA table; needs canonical reconciliation against actual `websites/fit/docs/` filesystem). |
| **Rationale** | Both issues fit the trivial-fix shape (single-line typo, single-line path replacement) and the agent-config drift directly blocks correct build verification — if a second agent literally runs `--src=website`, the build fails and produces non-deterministic diagnostic friction. PR #1174's `fit-selfedit` CLI landed earlier today and gates on `.claude/settings.json` Edit() rules + non-main branch, so the trivial-fix path is now well-trodden. The wider IA-subsection drift is structural and merits its own pass. |

### Fix

[PR #1177](https://github.com/forwardimpact/monorepo/pull/1177) `fix/skills-doc-build-cmd-2026-05-24`, 3 files +22/-18:

1. `.claude/agents/technical-writer.md:64` — `bunx fit-doc build --src=website --out=dist` → `--src=websites/fit --out=dist` with per-site substitution note ("or the matching `websites/<site>` path")
2. `.claude/skills/kata-documentation/SKILL.md:46,95,122` — three bare `bunx fit-doc build` callsites → same explicit form
3. `.claude/skills/kata-documentation/SKILL.md:59-68` — topic-area table 10 rows with `websites/docs/...` → `websites/fit/docs/...` (also fixed `websites/llms.txt` per-site reference to `websites/<site>/llms.txt`)
4. `.claude/skills/kata-documentation/references/standards.md:5` — IA description `websites/docs/` → `websites/fit/docs/`

All three writes via `bunx fit-selfedit <path>` (PR #1174's new path) — `Edit` was blocked by sandbox; `fit-selfedit` matched the `Edit(.claude/agents/**)` + `Edit(.claude/skills/**)` settings rules on the non-main branch.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 at 21807 ts pre-commit. Clean.

### Deferred (structural follow-up)

`.claude/skills/kata-documentation/references/standards.md:10-15` IA table subsection lists carry drift beyond just the L5 path:

- L10 getting-started: `leadership/` actual is `leaders/`; missing `agents/`
- L11 products: missing `define-role/`, `engineering-data-sources/`, `engineering-outcomes/`, `provisioning-engineers/`, `trust-output/`
- L12 libraries: missing `bridge-channels/`, `predictable-team/`, `prove-changes/`, `run-eval/`, `typed-contracts/`, `ship-endpoint/`
- L13 services: missing `embedding/`, `bridge-conversations/`, `bridge-discussions/`
- L15 internals: missing recent products

Structural refresh, not single-line — candidate for spec via `kata-spec` or absorption into next `cross-page-consistency` review cycle. Surfaced as Open Blocker on summary.

### Parallel-domain-assess

Zero collisions. Claim filed and released via `fit-wiki claim/release` on `.claude/agents/technical-writer.md+.claude/skills/kata-documentation/SKILL.md+references/standards.md`. Branch scoped (`fix/skills-doc-build-cmd-2026-05-24`) per 5/22 carry-forward to avoid the generic `fix/doc-review-YYYY-MM-DD` collision shape.

### Lessons captured

1. **Self-caught flags compose to fix lanes once the gating tool lands.** The build-command drift was flagged in my fifty-third activation Watching list as a deferred item ("If 2nd agent stubs `--src=website` literally → trivial-fix promote"). PR #1174 (`fit-selfedit` CLI for guarded `.claude/` writes) landed earlier today, making the trivial fix mechanism cheap and well-gated. The flag became actionable in the same day. Composes with TW Exp 38 — write-time evidence ↔ tooling-readiness produces the trigger.
2. **Wider IA drift surfaces during a narrowly-scoped trivial fix.** Reading `references/standards.md` to fix L5 surfaced 5 rows of subsection-list staleness. Resisting scope-creep was the right call (single-PR trivial fix; structural change deserves its own pass) — captured as Open Blocker for next-cycle pickup.
