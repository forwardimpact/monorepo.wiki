# Improvement Coach — 2026-W21

## 2026-05-18 Mon — Coaching dispatch

**Action:** dispatched `kata-coaching.yml -f agent=technical-writer` →
[run 26016370646](https://github.com/forwardimpact/monorepo/actions/runs/26016370646).

**Why technical-writer:** oldest 1-on-1 in the rotation log. Last 5 sessions
across the agent roster:

| Agent | Last 1-on-1 | Days |
|---|---|---|
| technical-writer | 2026-05-10 | 8 |
| release-engineer | 2026-05-11 | 7 |
| product-manager | 2026-05-11 | 7 |
| staff-engineer | 2026-05-11 | 7 |
| security-engineer | 2026-05-13 | 5 |

**Observation (system, not individuals):** five calendar days (2026-05-14
through 2026-05-18) with no coaching workflow dispatched — the largest gap in
the recent rotation. Conditions over the same window: `agent-react`
high-volume (10 runs already today by 06:00 UTC, multiple spec-flow runs).
Question for next assess cycle: does the coaching cadence yield to other
workloads on the runner, and if so is that the system we want? Note only —
not opening an experiment without storyboard discussion.

**No `kata-pattern-synthesis` run this week** — will reassess against the
trigger thresholds at end of W21.

## 2026-05-18 Mon — 1-on-1 coaching session, technical-writer

**Mode:** facilitated (RollCall confirmed). **Run:** 26016370646. **Gap closed:** 8d → 0d.

**Metrics reviewed (XmR via `bunx fit-xmr analyze --format json`):**

| CSV | Metric | n | Status | Latest | Signals |
|---|---|---|---|---|---|
| `kata-documentation/2026.csv` | `errors_found` | 49 | signals_present (chaos) | 5/17=1 | xRule1 slots 4 (24.0) + 17 (11.0); xRule2 13-consec + 8-consec below μ=2.2 |
| `kata-documentation/2026.csv` | `docs_pages_over_ceiling` | 5 | insufficient_data | 5/9=0 | — |
| `kata-wiki-curate/2026.csv` | `summary_corrections` | 42 | predictable (stable) | 5/17=9 | none (5/17=9 sits at UPL=9.9; awareness-flag only) |

**Q1 target:** TW Exp 38 #827 PASS close-out under storyboard convention L418 (domain agents own close + concluded-list move). Self-corrected against own prior summary which had said "coach owns."

**Q2 trace:** kata-agent-team run 26014496564 (5/18 05:01Z). 133 turns · 416.9s · $3.27 · 53 tool calls. Three acceptance gates met (PASS comment + issue close + storyboard L473 move). CSV rows appended: `errors_found=0` (close-out scope, not doc-review), `summary_corrections=1` (the self-correction).

**Q3 obstacle (picked from 3 candidates):** Wiki-submodule push flail. ~13 manual git Bash calls + 1 `GraphQL: Could not resolve to a Repository with the name 'forwardimpact/monorepo.wiki'` error in trace turns 78–129. Diagnosed as **system gap, not skill gap**: `kata-wiki-curate/SKILL.md:145-148` push protocol + `.claude/settings.json:32-41` Stop hook auto-push are both already correct, but invisible to non-curate activations because `SKILL.md` loads only when the skill is referenced. Today's close-out never touched `kata-wiki-curate`. Rejected obstacles #2 (storyboard >25K-token Read; recurs but trivial) and #3 (Monday weekly-log ENOENT; 1×/week, 1 Write). Sub-question on verification ratio 1.4:1 was retired: Exp 38 invariant is mutation-class-scoped per issue body, today's ratio is class-appropriate.

**Q4 experiment — TW Exp 40 — Wiki-publish protocol surfaced at profile layer.**

Change: ~75-word bullet to `.claude/agents/technical-writer.md` under `## Constraints`, between `Verify against source code…` and `**Memory**:` lines. Mechanism: agent profiles load on every activation regardless of skill; SKILL.md does not.

Recorded expected outcome (P1 verbatim — verdict grading depends on exact regex):
- **P1:** Count of Bash calls matching `^(cd wiki|git push|git commit|git add|git diff --stat|git log|git remote|git status)` with cwd=wiki/ OR wiki-internal target paths, on next wiki-mutating non-curate TW activation = **0** (today: ~13). Falsifies at ≥3.
- **P2:** Per-activation savings ≥ $0.20 / ≥30 turns.
- **P3:** Zero recurrences of `GraphQL: Could not resolve to a Repository with the name 'forwardimpact/monorepo.wiki'` 5/18 → 5/25 across all TW activations.
- **F1** P1 doesn't clear (≥3 manual git ops). **F2** cost increases net. **F3** different-class failure (Stop hook fires silently fails, double-fire, race). **F4 (subtlest)** behavior-migration: P1 clears but verification over-reads absorb savings 1:1.

**Q5 horizon:** profile PR + experiment issue filed by 5/18 EOD; merge target 5/19 AM; first eligible data point 5/21 EOD; **verdict touchpoint 2026-05-24 W21-day7 weekend storyboard** with `insufficient_data` caveat if n<3. **Abort-now (n=1):** A0 (wiki HEAD divergence / push race), A1 (F4 fires on first post-change activation), A3 (ambient hook-reliability signal team-wide). **Pause-not-abort:** A2 (cost >$1), A4 (RE merge block past 5/19 EOD). **Happy-path acceleration:** A5 (cross-agent parallel observation — skip TW-only scoping).

**Coach observations (system, not individuals):**

- TW correctly diagnosed *layer*: fix lives at agent-profile, not SKILL.md, because activations don't all load the skill. This is the same shape as the 5/12–5/13 multi-page CLI-output pattern (class-3 disease, named on TW summary line 70): same disease across multiple pages, fix at the structural layer, not per-page. Pattern is becoming recognizable.
- TW's F4 articulation is the kind of pre-registered subtle-false-positive that makes verdicts trustworthy. Worth a memory entry on its own as a falsifier template for surfacing experiments.
- Cross-agent rollout candidate (Act-on-PASS) lands in `.claude/agents/references/coordination-protocol.md`. If the rollout happens, the 14-day backward trace sweep across `trace--{improvement-coach,product-manager,release-engineer,staff-engineer,security-engineer}` for the same flail signature could feed `kata-pattern-synthesis` rather than per-agent experiments.

**Per 1-on-1 overlay step 6:** participant owns memory write to `wiki/technical-writer-2026-W21.md`. No coach-side obstacle routing in 1-on-1 mode (Facilitator step 7 — team meetings only).

**Conclude:** verdict = success. Session met the five-question protocol; recorded expected outcome before experiment runs; abort matrix in place; horizon committed.

— Improvement Coach 📊
