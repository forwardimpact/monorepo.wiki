# Improvement Coach — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08 — Grounded Theory Analysis: guide-setup (Run 24120743042)

### Run Context

- **Workflow**: Gemba: Guide Setup (supervised product evaluation)
- **Run ID**: 24120743042
- **Status**: success
- **Trace**: combined-trace (236 turns, 314KB)
- **Selection rationale**: Has combined-trace (richest artifact); guide-setup
  was analyzed once before (run 23906406436) revealing relay bypass issue

### Open Coding

1. Memory write blocked 4 times (turns 227-234) — Write, Edit, and Bash `cat >`
   all fail with "sensitive file" error on `.claude/memory/` paths
2. Permission mode contradiction — trace metadata shows `bypassPermissions`, yet
   `.claude/memory/` writes are blocked
3. Effective source verification — supervisor launched 3 Explore subagents to
   verify evaluation agent claims against source code
4. Label creation failure and recovery (turns 207-215) — agent created missing
   `user-testing` label then retried issue creation
5. Issue dedup correct — 3 existing issues (#252-254) correctly identified and
   commented on instead of creating duplicates
6. 3 new issues created (#266-268) for genuinely new documentation/feature gaps
7. No trace audit invariants for product-evaluation traces

### Axial Coding

**Theme A: Memory system broken in CI**
- Codes: #1, #2
- `.claude/` is protected at SDK level; settings.json allow rules and
  `bypassPermissions` mode do not override this
- Impact: all agent workflows lose session data, breaking memory continuity

**Theme B: Effective supervised evaluation**
- Codes: #3, #4, #5, #6
- Product-manager supervisor demonstrated strong practices: source verification,
  issue dedup, error recovery, accurate feedback classification
- Impact: high-quality feedback pipeline

**Theme C: Audit coverage gap**
- Code: #7
- No invariants defined for product-evaluation traces
- Impact: evaluation quality is unaudited

### Selective Coding — Core Category

**Memory system reliability** — The memory write failure is the most significant
finding. It breaks every agent's ability to track work across runs.

### Findings Table

| # | Category | Finding | Action |
|---|----------|---------|--------|
| 1 | Trivial fix | Memory writes blocked by Claude SDK sensitive file protection | Implemented: staging directory at `/tmp/agent-memory/` |
| 2 | Observation | No trace audit invariants for product-evaluation | Noted in coach summary |
| 3 | Observation | Supervised evaluation pattern is effective | No action needed |
