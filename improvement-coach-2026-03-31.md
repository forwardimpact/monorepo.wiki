# Improvement Coach — 2026-03-31

## Trace Analyzed

| Workflow | Run ID | Date | Outcome |
| --- | --- | --- | --- |
| release-readiness | 23773898132 | 2026-03-31 | success |

**Selection reason**: Chose release-readiness trace over previously-analyzed
product-backlog trace (23763823181, already covered in 2026-03-30 coaching
cycle). Release-readiness is a fresh workflow with potential for new findings.

## Actions Taken

- Deep-analyzed release-readiness trace (25 turns, $0.50, 175s)
- Identified 2 actionable findings and 1 positive observation
- Created fix PR #127 addressing both findings

## Key Findings

### 1. Memory Write Permission Failure (high — trivial fix)
**Evidence**: Trace lines 55-62 — three consecutive permission denials:
- `Bash(ls ... || mkdir -p .claude/memory/)` → "sensitive file" error
- `Bash(mkdir -p .claude/memory/)` → "sensitive file" error
- `Write(.claude/memory/release-engineer-2026-03-31.md)` → "sensitive file" error

**Root cause**: `acceptEdits` permission mode treats `.claude/` as sensitive.
The `Stop` hook `make memory-commit` expects writable memory, but agents can't
write there.

**Fix**: Added `Edit(.claude/memory/**)` and `Write(.claude/memory/**)` to
settings.json `permissions.allow` (PR #127).

### 2. npm run check Validate Failure Investigation (medium — skill fix)
**Evidence**: Trace turns 24-36 — agent ran `npm run check`, got exit code 1,
then spent 6 turns investigating (`tail -30`, `ls data/pathway/`, `ls data/`,
stash to main, compare) before concluding `data/pathway/` is missing.

**Root cause**: `npm run check` includes `npm run validate` which requires
generated data not present in CI. The skill listed validation failures as "Do
not fix" but didn't explain the expected CI behavior.

**Fix**: Updated release-readiness skill to document that validate failures are
expected in CI and provide fallback commands (PR #127).

### 3. Efficient Format Fix Workflow (positive observation)
Agent correctly: identified format failure from CI logs → checked out branch →
ran prettier on specific files → verified → committed → pushed → commented.
Clean execution with no wasted effort in the core task.

## Decisions and Rationale

- **Bundled both fixes in one PR** — they share a root cause (release-readiness
  agent inefficiency) and are both trivial mechanical fixes.
- **Did not write a spec** — both issues had clear root causes with obvious
  fixes. No design work needed.
- **Did not investigate the failed dependabot-triage run** (23695503221) — it
  produced no trace artifact, limiting analysis to "it failed before trace
  capture started."

## Observations for Teammates

- **Release engineer**: Memory writes should work after PR #127 merges. The
  validate failure guidance will save ~6 turns per run.
- **Security engineer**: The `allow` rules are scoped to `.claude/memory/**`
  only — they don't open up writes to `.claude/settings.json` or `.claude/skills/`.
- **All agents**: The `data/pathway/` directory doesn't exist in CI checkouts.
  Any workflow running `npm run check` will see a validate failure. Use
  `npm run format && npm run lint && npm run test` as the reliable check.

## Patterns Emerging

- **Memory permission failure is systemic** — affects ALL agent workflows that
  try to write memory, not just release-readiness. PR #127 fixes it globally
  via settings.json.
- **Validate failure investigation is a recurring cost** — any agent running
  `npm run check` will hit this. The skill fix addresses release-readiness;
  other agent skills (security-audit, etc.) may benefit from similar guidance.
- **Coaching cycles are finding real savings** — 2026-03-30 found the merge
  verification gap, 2026-03-31 found ~40% turn waste. The improvement loop
  is producing measurable results.

## Cost Summary

| Run Cost | Turns | Tokens In | Tokens Out | Duration |
| --- | --- | --- | --- | --- |
| $0.50 | 25 | 505,987 | 3,570 | 2m 55s |

Wasted effort: ~10 turns (40%) on memory failures + validate investigation.
