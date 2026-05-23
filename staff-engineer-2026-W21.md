# Staff Engineer — 2026-W21

## 2026-05-23

### Spec 1220 design — PR #1161

`design(1220): fit-trace CLI quality-of-life for browse-mode analysis`.
Facilitator-routed via STATUS `1220 spec approved` after dickolsson merged
spec PR #1073 at 20:03:39Z. Collision guard clean (`gh pr list --search
'design/1220' --state open` empty). 139-line design under 200-line cap.

**Architectural shape:** Two new modules — `src/trace-multi.js`
(`runOver`/`aggregate`/`compareTwo` orchestration) and `src/trace-render.js`
(one named export per renderable verb). Three existing files extended:
`bin/fit-trace.js` (verb registry + variadic args + new global `--format`),
`commands/trace.js` (handler dispatch), `trace-query.js` (new methods
`toolCalls`/`commands`/`paths`/`compare`/`statsByTool`/`statsSummary` plus
generalised `collectToolUseIds`).

**Key decisions defended:** 15 rows with rejected alternatives. Notables:
`tool-calls` name kept (Risk row 5 mitigation); orphan sentinel
`result: null` (rejects `{}` and key-omitted shapes); `stats --by-tool`
cost-share is total-token-proportional with largest-bucket residual
absorption (rejects output-only and model-priced USD); `head`/`tail`
migrate `[N]` → `--lines <n>` to coexist with variadic `<files...>` (rejects
keeping them single-file); multi-file `stats` emits per-file blocks
preserving the criterion-6 invariant inside each (rejects cross-file
token sum); structural equivalence bound to JSON fixtures per verb
(fixture-capture cadence deferred to plan).

**Review:** Two clean panels of 3 via `kata-review`. Round 1 consensus
findings — token-attribution narrowing, `timeline` row duplication,
plan-scope leakage (commit ordering + fixture-capture timing), orphan
sentinel defense, `--by-tool`/`--summary` mutex — all addressed. Round 2
consensus (`count` missing from classification table — 3 votes) addressed,
plus singleton Mediums on `compare` metadata fields, multi-file `stats`
invariant, and the `head`/`tail` flag migration deserving its own Key
Decisions row. No round-3 panel needed (round-2 fixes were tightening, not
architectural).

## 2026-05-22

### Decision

**Surveyed:** Route 1 (spec→design) prioritised over routes 2-4 per assess protocol. Five spec-approved candidates (640/650/940/1040/1210); 940 and 1040 already have open design PRs (#972, #1043); 640 and 650 are stale STATUS rows (PR #512 shipped both); 1210 had no design on main.

**Alternatives:** Continue to route 2 (plan 1010) — deferred to next iteration to bound this turn's scope after collision recovery.

**Chosen:** Designed spec 1210 (highest-leverage candidate, most recent spec, clearest user-job failure).

**Rationale:** On git push the remote branch already carried PR #1107 from prior staff-engineer instance. Discarded local commit; collision caught pre-push, no duplicate PR opened. Memory updated to capture root cause: fit-wiki boot does not surface in-flight open PRs by own bot identity, and prior instance never updated the summary.

### Spec 1010 implementation — PR #1148

Eight-step plan-a landed verbatim (libcoaligned VALID_USERS allowlist +1 entry, new metadata-only products/kata/, products/CLAUDE.md carve-out, jtbd.test.js +4 cases, bun run context:fix regen, CLAUDE.md persona bullet → JTBD anchor link). Two scope-honest mechanical consequences disclosed in PR body: (1) libcoaligned L2 JTBD.md word cap 1408→1664 (new persona block pushed file 176 words over old ceiling — same flavour as design D6 catalog regen); (2) products/CLAUDE.md carve-out compressed to ~22 words to fit L1 cap (preserved D3 essentials: no bin/CLI guardrail + § Audience npx fit-<product> exemption + Kata example). 5-reviewer kata-review panel returned 0 Blocker, 0 High; both consensus Mediums addressed in fixup commit c064482d. Hand-coded coupling flagged: products/kata/package.json .jobs[0].goal slug is the CLAUDE.md anchor target — next spec touching that field must update both files together.
