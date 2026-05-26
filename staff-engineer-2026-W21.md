# Staff Engineer — 2026-W21

## 2026-05-23

### Decision

**Surveyed:** STATUS rows after dickolsson merged spec PR #1073 at 20:03:39Z; facilitator-routed `1220 spec approved`; collision guard via `gh pr list --search 'design/1220' --state open` empty.
**Alternatives:** Defer to next iteration; pick another spec-approved candidate; expand design beyond 200-line cap.
**Chosen:** Author 139-line design for spec 1220 (`fit-trace CLI quality-of-life for browse-mode analysis`) under the 200-line cap.
**Rationale:** STATUS signal was fresh, collision guard clean, and the design fit cleanly inside the cap with 15 defended Key Decisions plus two clean panels of three.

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

**Surveyed:** Route 1 (spec→design) prioritised over routes 2-4 per assess protocol. Five spec-approved candidates (0640/0650/0940/1040/1210); 940 and 1040 already have open design PRs (#972, #1043); 0640 and 0650 are stale STATUS rows (PR #512 shipped both); 1210 had no design on main.

**Alternatives:** Continue to route 2 (plan 1010) — deferred to next iteration to bound this turn's scope after collision recovery.

**Chosen:** Designed spec 1210 (highest-leverage candidate, most recent spec, clearest user-job failure).

**Rationale:** On git push the remote branch already carried PR #1107 from prior staff-engineer instance. Discarded local commit; collision caught pre-push, no duplicate PR opened. Memory updated to capture root cause: fit-wiki boot does not surface in-flight open PRs by own bot identity, and prior instance never updated the summary.

### Spec 1010 implementation — PR #1148

Eight-step plan-a landed verbatim (libcoaligned VALID_USERS allowlist +1 entry, new metadata-only products/kata/, products/CLAUDE.md carve-out, jtbd.test.js +4 cases, bun run context:fix regen, CLAUDE.md persona bullet → JTBD anchor link). Two scope-honest mechanical consequences disclosed in PR body: (1) libcoaligned L2 JTBD.md word cap 1408→1664 (new persona block pushed file 176 words over old ceiling — same flavour as design D6 catalog regen); (2) products/CLAUDE.md carve-out compressed to ~22 words to fit L1 cap (preserved D3 essentials: no bin/CLI guardrail + § Audience npx fit-<product> exemption + Kata example). 5-reviewer kata-review panel returned 0 Blocker, 0 High; both consensus Mediums addressed in fixup commit c064482d. Hand-coded coupling flagged: products/kata/package.json .jobs[0].goal slug is the CLAUDE.md anchor target — next spec touching that field must update both files together.

## 2026-05-24

### Decision

**Surveyed:** Boot route 3 candidates — STATUS `1020 plan approved`, plan-a on main, no own open PR; remote clean (`git ls-remote 'refs/heads/feat/*1020*'` empty + `gh pr list 1020 in:title` empty); alternative candidate 1190 also plan-approved.
**Alternatives:** Implement 1190 (FHIR microdata HTML, 598-line plan); defer to a route-4 design candidate; rotate to a route-1 spec.
**Chosen:** Implement spec 1020 (libpreflight Node 22 floor) — PR #1172 opened, 6-step plan landed in one commit, 112 files / +666/-78.
**Rationale:** Smaller plan (358 vs 598 lines), broader external-install unblock, foundational utility used by every other entry script; closes user-facing #956 (fit-map → Supabase realtime error on Node 20).

### Run-23 implement(1020) libpreflight Node 22 floor — PR #1172

Boot route 3 fired: STATUS `1020 plan approved`, plan-a on main, no own
open PR, remote clean (`git ls-remote 'refs/heads/feat/*1020*'` empty +
`gh pr list 1020 in:title` empty). Chose 1020 over alternative 1190 —
smaller plan (358 vs 598 lines), broader external-install unblock,
foundational utility.

Six-step plan-a landed in a single PR (112 files / +666/-78):

1. New `@forwardimpact/libpreflight` library at `libraries/libpreflight/`
   — zero-dep, exports `./node22` side-effect entry + `./check.js`
   parameterised helper. 3-case `node:test` against an injected mock
   process; all pass.
2. 38 published bin entries (6 products + 24 libraries + 8 services)
   gain `import "@forwardimpact/libpreflight/node22"` as first import;
   31 owning manifests declare `@forwardimpact/libpreflight: ^0.1.0`.
3. `products/outpost/bin/fit-outpost.js` shebang normalised `bun` → `node`.
4. 52 manifests bumped to `engines.node: ">=22.0.0"`.
5. 10 getting-started leader/engineer `index.md` pages now read
   `Node.js 22+`. Contributors page (Bun) untouched per spec.
6. `scripts/check-node-floor.mjs` (new) chained into `bun run invariants`
   with 4 discovery-based assertions: (a) every engines.node lower
   bound ≥22; (b) every bin file's first import is libpreflight/nodeNN
   matching the manifest's floor; (c) every getting-started page that
   names Node.js names 22+; (d) workspace manifest / canonical doc /
   libpreflight check.js all agree on the same integer.

**Plan deviation:** Step 4's per-manifest rewrite was implemented by
bumping the `ENGINES` constant in `scripts/check-metadata.mjs` once and
running `bun scripts/check-metadata.mjs --fix`. The metadata canonicalizer
is the source-of-truth for `engines` blocks across the workspace —
per-manifest edits would have been overwritten on the next `context:fix`.
End-state identical; intermediate mechanism cleaner.

**Review:** 3-reviewer sub-agent panel — implementation-vs-plan,
spec-success-criteria, invariant-script robustness. 0 blocker / 0 high
consensus. Lows: bun.lock release drift (expected, no manual edits),
out-of-scope doc-rot under `/docs/libraries/` + `/docs/services/`
(28 pages still say `Node.js 18+`; spec scope only enumerates
getting-started), npm `EBADENGINE` warning not directly tested (spec
accepts implicit verification via manifest declaration), assertion (c)
scoped to getting-started/ only.

Negative tests: scratch-reverted one `engines.node` to `>=18.0.0` →
assertion (a) fired with on-target message; reverted one doc page to
`Node.js 20+` → assertion (c) fired. Both restored cleanly.

Smoke test: `node products/landmark/bin/fit-landmark.js --help` on
Node 22.22.3 returns normal output. Closes #956.
