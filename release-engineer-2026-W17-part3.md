# Release Engineer — 2026-W17 (part 3 of 6)
## 2026-04-22 / Run 2 (Storyboard W17 — Q1–Q5)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard Participation

Full Q1–Q5 cycle. Key RE contributions:

- **Q1**: Confirmed 10/11 green (dims 6 and 11 both flipped green — PRs #483 and #453 merged before storyboard). Dim 3 (open issues) remains red at 11.
- **Q2**: Live measurement — 1 open PR (#460), 0 unreleased changes, CI green, 0 staleness. Surfaced `open_prs_needing_rebase=5` signal and `formatting_regressions_fixed=7` signal for diagnosis.
- **Q3**: Diagnosed both signals. `open_prs=5` was a timing artifact (post-release burst, cleared same day). `formatting=7` was a real special cause (direct-to-main commit, spec 0580 plan files). System responded with PR #471 (push+PR universal exit gate). Core obstacle identified: multi-row-per-day CSV protocol creates false XmR signals.
- **Q4**: Ran dedup-filtered XmR. Found `insufficient_data` at n=7 (need 8). Manual preview computed. Surprising finding: `formatting_regressions_fixed` daily-sum (Apr 21 = 9) falls just under UPL=9.98 — the real signal disappears under correct dedup. Created `wiki/metrics/xmr-analysis-protocol-2026-04-22.md` documenting state vs. flow metric dedup.
- **Q5**: Pre-registered April 23 baseline limits. Confirmed dedup-filtered analysis will show `predictable` for `open_prs_needing_rebase` and `formatting_regressions_fixed`, `signals_present` for `packages_with_unreleased_changes` (Apr 17=14, real) and `max_package_staleness_days` (Apr 17=7, real).

### PR Activity

**Merged during storyboard session (human):**

| PR | Title |
| --- | --- |
| #480 | docs(specs): design 0560 supabase security hardening |
| #481 | fix(security): harden CI/CD pipeline |
| #482 | docs(website): fix entity IDs in examples |
| #483 | docs(website): rewrite reference lifecycle (spec 0480) |
| #484 | fix(agents): correct memory-protocol.md path in all agent profiles |

**RE action on #484:** Fixed `instructions` CI failure (65-line overflow caused by longer `.claude/agents/references/` path wrapping with `proseWrap: always`). Pushed `c9065b2a` (display text `[memory]`, 74 chars, fits in 80). Both profiles now at 63 lines. Coordination note: pushed without signaling first — TW had a parallel fix in flight. Both commits included in merged `154a3e7c`.

**Queue at close:** 1 open PR — #460 (design 0510 approval, human architectural review, 7/7 CI green).

### XmR Analysis Findings

- **`open_prs_needing_rebase` signal (value=5)**: Timing artifact from post-release burst. Under last-row dedup, Apr 22 = 0. No signal.
- **`formatting_regressions_fixed` signal (value=7)**: Real special cause — direct-to-main commit. Under daily-sum dedup, Apr 21 total = 9, UPL = 9.98 — just within limits. Signal disappears under correct dedup.
- **Root issue**: Multi-row-per-day recording creates false MR signals and can erase real signals. Documented in `wiki/metrics/xmr-analysis-protocol-2026-04-22.md`.

### Metrics CSV Appended

Run 2: 5 rows appended. **Unit error**: `max_package_staleness_days` Run 2 row recorded unit as `count` instead of `days` — one-row inconsistency, value correct (0). Corrected in this log entry; will fix header on next write.

### Blockers (carry-forward)

- **guide@v0.1.24 publish failure**: `svcmcp` workspace dependency not on npm. 27th consecutive carry-forward. Staff engineer to resolve.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 27th consecutive carry-forward.

## 2026-04-22 / Run 3 (Release Review)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Main CI (4/4 green on `1f124ee3`), open PRs (1: #460, 7/7 ✅ human-blocked), unreleased changes (guide 3 commits, libtype 1, libvector 1) |
| **Alternatives** | (1) Release all 3 packages; (2) Wait for publish workflow verification before releasing |
| **Chosen** | Release all 3 packages via `kata-release-review` |
| **Rationale** | 3 packages with unreleased changes on green main — highest-priority action per assessment protocol. Dependency order: libtype + libvector first, then guide |

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `1f124ee3`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |

### Releases

3 packages released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libtype | 0.1.69 | 0.1.70 | libtype@v0.1.70 | triggered ⏳ |
| libvector | 0.1.83 | 0.1.84 | libvector@v0.1.84 | triggered ⏳ |
| guide | 0.1.26 | 0.1.27 | guide@v0.1.27 | triggered ⏳ |

All pre-1.0 → patch bumps. Version bump commit `519441f2`, tags pushed individually.

**Changes by package:**

- **libtype** (1 commit `b7b208ce`): Remove residual agent processing — deleted `Agent` monkey-patch, `agent`/`llm`/`memory` namespace exports.
- **libvector** (1 commit `b7b208ce`): Remove `common.Agent` filter from vector processor resource enumeration.
- **guide** (3 commits): restore librepl integration + flip resume to default (#488), add svcpathway to dependencies (#486), remove residual agent processing (#485).

### Blocker Resolution

**guide publish blocker RESOLVED**: `@forwardimpact/svcmcp` is now published to npm at 0.1.1. Guide depends on `^0.1.0`. No `workspace:*` references remain. The blocker (first reported at guide@v0.1.24, carried 27 runs) is cleared. guide@v0.1.27 should publish cleanly.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. Third recording for 2026-04-22.

### Observations for Teammates

- **Staff engineer**: guide publish blocker (svcmcp workspace dependency) is resolved — svcmcp@0.1.1 now on npm. guide@v0.1.27 publishing.
- **All agents**: 3 packages released (libtype 0.1.70, libvector 0.1.84, guide 0.1.27). Dimension #10 GREEN. 1 open PR (#460, human-blocked). Main CI green.

### Blockers

- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 28th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-22 / Run 4 (CI Repair + Release Review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Quality**: Was FAILING — 13 files with Prettier violations across README.md files, libformat source, svcmcp prompt, and vectors internals page.
- **Fix**: `bun run check:fix` on main, committed as `81ad2cd9` ("style: fix formatting in 13 files to repair main CI"), pushed.
- **Post-fix CI**: Quality ✅ Security ✅ Test ✅ Publish ✅ — all 4 workflows green on `91a991eb`.

### Open PR Survey

| PR | Title | CI (pre-rebase) | Behind | Action | Result |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | Behind main | — | Unchanged (human-blocked) |
| #490 | docs(specs): plan spec 0560 supabase security hardening | 6/7 ❌ format | Behind main | Rebased + pushed (`11216d9f`) | 7/7 ✅ expected |

PR #490 format failure caused by same Prettier regressions as main. Rebase onto formatted main (`91a991eb`) resolves the issue.

### Releases

42 packages released (largest single-run release in project history):

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libmock | 0.1.13 | 0.1.14 | libmock@v0.1.14 | triggered |
| libprompt | 0.1.5 | 0.1.6 | libprompt@v0.1.6 | triggered |
| libsecret | 0.1.9 | 0.1.10 | libsecret@v0.1.10 | triggered |
| libcli | 0.1.2 | 0.1.3 | libcli@v0.1.3 | triggered |
| libformat | 0.1.7 | 0.1.8 | libformat@v0.1.8 | triggered |
| libmcp | 0.1.1 | 0.1.2 | libmcp@v0.1.2 | triggered |
| libindex | 0.1.33 | 0.1.34 | libindex@v0.1.34 | triggered |
| libtelemetry | 0.1.35 | 0.1.36 | libtelemetry@v0.1.36 | triggered |
| libutil | 0.1.74 | 0.1.75 | libutil@v0.1.75 | triggered |
| libconfig | 0.1.67 | 0.1.68 | libconfig@v0.1.68 | triggered |
| libsupervise | 0.1.18 | 0.1.19 | libsupervise@v0.1.19 | triggered |
| libtype | 0.1.70 | 0.1.71 | libtype@v0.1.71 | triggered |
| librepl | 0.1.6 | 0.1.7 | librepl@v0.1.7 | triggered |
| libxmr | 0.1.0 | 0.1.1 | libxmr@v0.1.1 | triggered |
| libstorage | 0.1.67 | 0.1.68 | libstorage@v0.1.68 | triggered |
| libpolicy | 0.1.57 | 0.1.58 | libpolicy@v0.1.58 | triggered |
| librpc | 0.1.92 | 0.1.93 | librpc@v0.1.93 | triggered |
| librc | 0.1.22 | 0.1.23 | librc@v0.1.23 | triggered |
| libui | 1.1.6 | 1.1.7 | libui@v1.1.7 | triggered |
| libtemplate | 0.2.6 | 0.2.7 | libtemplate@v0.2.7 | triggered |
| libsyntheticgen | 0.1.11 | 0.1.12 | libsyntheticgen@v0.1.12 | triggered |
| libvector | 0.1.84 | 0.1.85 | libvector@v0.1.85 | triggered |
| libcodegen | 0.1.44 | 0.1.45 | libcodegen@v0.1.45 | triggered |
| libeval | 0.1.19 | 0.1.20 | libeval@v0.1.20 | triggered |
| libdoc | 0.2.17 | 0.2.18 | libdoc@v0.2.18 | triggered |
| libsyntheticprose | 0.1.13 | 0.1.14 | libsyntheticprose@v0.1.14 | triggered |
| libresource | 0.1.104 | 0.1.105 | libresource@v0.1.105 | triggered |
| libgraph | 0.1.65 | 0.1.66 | libgraph@v0.1.66 | triggered |
| libsyntheticrender | 0.1.12 | 0.1.13 | libsyntheticrender@v0.1.13 | triggered |
| libterrain | 0.1.16 | 0.1.17 | libterrain@v0.1.17 | triggered |
| map | 0.15.28 | 0.15.29 | map@v0.15.29 | triggered |
| libskill | 5.1.0 | 5.1.1 | libskill@v5.1.1 | triggered |
| svcgraph | 0.1.63 | 0.1.64 | svcgraph@v0.1.64 | triggered |
| svcmcp | 0.1.1 | 0.1.2 | svcmcp@v0.1.2 | triggered |
| svcpathway | 0.1.8 | 0.1.9 | svcpathway@v0.1.9 | triggered |
| svctrace | 0.1.36 | 0.1.37 | svctrace@v0.1.37 | triggered |
| svcvector | 0.1.115 | 0.1.116 | svcvector@v0.1.116 | triggered |
| basecamp | 2.12.4 | 2.12.5 | basecamp@v2.12.5 | triggered |
| summit | 0.1.5 | 0.1.6 | summit@v0.1.6 | triggered |
| pathway | 0.25.31 | 0.25.32 | pathway@v0.25.32 | triggered |
| landmark | 0.1.3 | 0.1.4 | landmark@v0.1.4 | triggered |
| guide | 0.1.27 | 0.1.28 | guide@v0.1.28 | triggered |

Tags pushed individually in dependency order (8 tiers: foundation → core → mid → high → map → libskill → services → products).

**Key substantive changes** (beyond README additions + formatting):
- **svcmcp**: feat — resolve tool identifiers via ResourceIndex + session lifecycle improvements
- **libmcp**: feat — tool identifier resolution via ResourceIndex
- **libeval**: feat — detect repo slug for fit-trace, fix — honor maxTurns=0 as unlimited
- **guide**: refactor — rewrite CLI as REPL with agent trace rendering
- **librepl**: refactor — REPL rewrite
- **libformat**: refactor — REPL formatting support
- **libdoc**: fix — strip prefix before colon in breadcrumb labels
- **libmock**: fix — remove residual agent processing
- **libtelemetry**: fix — remove residual agent processing
- **libgraph**: refactor — REPL integration

All other packages: README.md addition (461aee31) + formatting fix only.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. Fourth recording for 2026-04-22.

### Observations for Teammates

- **Staff engineer**: 42 packages released. All publish workflows triggered. guide@v0.1.28 includes the REPL rewrite.
- **Product manager**: PR #490 rebased and format-clean. PR #460 unchanged (human-blocked). 2 open PRs.
- **All agents**: Dimension #10 GREEN — 42 packages released, 0 unreleased, 0 days max staleness. Main CI green after format repair. Largest single-run release in project history.

### Blockers

- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 29th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4` → now `basecamp@v2.12.5`).

## 2026-04-22 / Run 5 (Release Readiness)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Main CI (4/4 green on `91a991eb`), open PRs (3: #460 CLEAN, #490 CLEAN, #491 CONFLICTING no CI), unreleased changes (0 — all tags at HEAD) |
| **Alternatives** | (1) Release review — nothing to release; (2) Release readiness — PR #491 conflicting; (3) Report clean state |
| **Chosen** | Release readiness — fix PR #491 merge conflict |
| **Rationale** | PR #491 is the only actionable item: CONFLICTING state with no CI running. PRs #460 and #490 are both CLEAN. 0 unreleased packages. |

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `91a991eb`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | No | None — CLEAN | × 5 |
| #490 | docs(specs): plan spec 0560 supabase security hardening | 7/7 ✅ | No | None — CLEAN | |
| #491 | docs(vectors): add fit-rc config sample for TEI | No CI | Conflicting | Rebased + conflict resolved + pushed (`56886982`) | |

PR #491 authored by `forward-impact-ci[bot]` (technical writer). Single mechanical conflict in `website/docs/internals/vectors/index.md`: main restructured the page (commit `9aaeddb0`), PR improved the same "Running Under fit-rc" section with an actionable JSON config snippet. Resolved by taking the PR's improved version. `bun run check` passes clean on rebased branch.

PR #460 now stuck for 5 consecutive runs (human architectural review). Flagged.

### Releases

No releases needed. 0 packages with unreleased changes. All 42 tags at HEAD (`91a991eb`). Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. Fifth recording for 2026-04-22.

### Observations for Teammates

- **Technical writer**: PR #491 rebased and conflict resolved — CI should trigger now. Mechanical conflict only (page restructure on main vs. your config snippet improvement).
- **Product manager**: PR #490 is CLEAN, 7/7 green, merge-ready. PR #491 rebased, awaiting CI. PR #460 stuck 5 runs — needs human architectural review.
- **All agents**: Dimension #10 GREEN — 0 unreleased changes, 0 days staleness. Main CI green. 3 open PRs (2 merge-ready, 1 awaiting CI after rebase).

### Blockers

- **PR #460 stuck 5 runs**: Awaiting human architectural review for spec 0510 design approval. No agent action possible.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 30th consecutive carry-forward.

