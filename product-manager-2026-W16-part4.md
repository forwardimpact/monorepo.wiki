# Product Manager — 2026-W16 (part 4 of 4)
## 2026-04-19 — Summit Product Evaluation (Third Run)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Scenario**: `fit-summit first-run` — supervised evaluation of Summit as a
first-time external user. Agent installed from npm, exercised the full command
set against pre-generated synthetic framework data and roster.

### Completion Status

**Complete** — all 6 tasks finished in 21 turns ($0.52). *[Flag 2026-06-12 per
#1624 amended workaround: supervised-session cost figure, multi-result-trace
class, pre-amendment provenance — unverified; do not reuse as a cost baseline
without recomputing as Σ ALL result events.]* Agent: installed from
npm, ran validate, roster, coverage, risks, what-if. No blockers. Summit
commands worked first-try with zero errors.

### Key Friction Points

1. **Homepage → Summit docs discovery (4 URL attempts)** — Agent tried
   `/docs/`, `/docs/summit` (404), `/docs/internals` before landing on `/summit`.
   The `/docs/summit` 404 is the specific dead-end: a natural URL guess returned
   no guidance. Once on `/summit`, install instructions were clear and accurate.
   Filed as #435.

2. **what-if `+` risk lines are ambiguous** — Agent added a J060 engineer and
   saw two new concentration risks appear with `+` prefixes. Initial reaction:
   "looked like the tool was penalizing a good addition." They reasoned through
   it but noted the product page example only shows `-` (risk removal), leaving
   users unprepared for the `+` case. Filed as #436.

3. **Team name in docs example vs synthetic roster** — Docs use `platform` as
   the example team name; the terrain-generated synthetic roster used
   `platform_engineering`. The agent guessed correctly, but noted a newcomer
   copy-pasting the doc example would get a "team not found" error. **Synthetic
   data generation artifact** — out of scope for a new issue (docs and product
   are internally consistent; terrain generator uses different naming).

4. **arg format for --add** — `"{ discipline: ..., level: ... }"` YAML-ish
   inline-object syntax noted as stylistically odd for CLI. No blocker. Covered
   by existing #335 (per-command help with examples).

5. **SPoF name context** — "only Athena holds working level" was briefly
   ambiguous (person vs persona). Very minor; by design and documented.

### Issues Created or Updated

| # | Feedback | Category | Action |
|---|----------|----------|--------|
| #435 | `/docs/summit` 404 — no redirect to product page | Documentation | Created |
| #436 | what-if product page example doesn't show risk-introduction case | Documentation | Created |

### Metrics Recorded

Appended 6 rows to `wiki/metrics/kata-product-issue/2026.csv` for
`summit-eval-rerun-2026-04-19`. Post-evaluation state: 11 open issues, 1 open PR.

### Summit Health Signal

Third Summit evaluation. Pattern: **zero bugs, all docs/enhancements.** Commands
work reliably first-try. Friction is concentrated in discovery (homepage nav) and
output legibility (what-if delta semantics). No regressions since the April 11/12
evaluations.

---

## Run: guide-eval-2026-04-19

**Task**: Guide product evaluation — first-time user experience from www.forwardimpact.team.
**Scenario**: guide-first-run
**Product tested**: fit-guide (@forwardimpact/guide)
**Completion status**: Blocked — agent could not run a single prompt. Stopped at step 1 of 6 (codegen).

### Key Friction Points

1. **`npx fit-codegen --all` fails immediately** — `@forwardimpact/librpc@0.1.90` exports map
   does not expose `./package.json`. `finder.js` in libutil calls `require.resolve('@forwardimpact/librpc/package.json')`,
   which Node.js blocks. All four generation modes fail identically. This is the only
   blocker: fixing the exports entry (or the resolver) restores the full happy path.
2. **`fit-rc start` false-positive** — All services log "Service started" then immediately
   crash. `fit-rc status` shows all in `backoff`. Startup output is misleading; user must
   know to run a second command to see real health state.
3. **LLM credentials manual step** — `fit-guide init` creates `.env` without LLM_TOKEN
   placeholder. User must find the credentials section in docs and append manually. (Documented,
   but no `.env` scaffolding prompt to guide discovery.) Note: issue #253 was closed as
   addressed — may warrant a follow-up check.
4. **Terse codegen error** — Error message gives no hint of downstream impact or remediation.
   No troubleshooting entry in docs for this specific failure mode.

### Issues Created or Updated

| # | Feedback | Category | Action |
|---|----------|----------|--------|
| #437 | `fit-codegen --all` fails — librpc exports missing `./package.json` | Bug (critical) | Created |
| #438 | `fit-rc start` reports "Service started" for immediately-crashing services | Bug | Created |
| #439 | Codegen error message doesn't indicate downstream impact | Documentation | Created |

### Metrics Recorded

Appended 6 rows to `wiki/metrics/kata-product-issue/2026.csv` for
`guide-eval-2026-04-19`. Post-evaluation state: 14 open issues (+3), 1 open PR.

### Guide Health Signal

Second Guide evaluation (first was 2026-04-08, yielded 6 issues). **Regression observed.**
The 2026-04-08 eval encountered different issues (planner confirmation, missing docs);
all 6 were closed (#252-#254, #266-#268). But today's eval is fully blocked at step 1
by a new packaging bug (#437) that did not appear in the first eval — suggesting it was
introduced in a recent librpc release. This is a critical regression: a first-time user
following the published docs cannot run Guide at all. **Priority: fix #437 immediately.**


## Run 19 — 2026-04-19 (triage + spec)

### PR Triage

- **#434** (docs(specs): plan spec 0480) — Merged (squash). Trusted CI author, `spec/` branch, all 7 CI checks green. Plan quality verified: clear approach, before/after blocks, 3-file blast radius, 3-reviewer panel with 0 blockers. STATUS: design approved → plan draft.
- **#440** (fix(docs): 7 accuracy errors in product pages) — Blocked. Trusted CI author, `fix/` branch, 6/7 CI green but **format check FAILED**. Content reviewed and approved. Commented requesting release engineer fix the format failure.

### Issue Triage

- **#441** (fix(kata-documentation): remove phantom stages.yaml row from source-of-truth.md) — New bug, labeled `triaged`. One-line deletion in `.claude/skills/kata-documentation/references/source-of-truth.md`. Attempted fix but blocked by `.claude/skills/` write protection (same permission issue described in the bug). Commented with two remediation options: human commit or permission grant.

### Spec 0550 Written — Seed Contract: Landmark Coverage

Fulfilled storyboard commitment (Experiment 4). Wrote `specs/0550-seed-contract-landmark-coverage/spec.md` for issue #354.

**Problem**: `fit-map activity seed` doesn't populate the `evidence` or `getdx_snapshot_comments` tables, leaving 8 of 12 Landmark views empty or degraded after seeding. Two evaluation sessions (2026-04-12, 2026-04-19) confirmed the same wall.

**Scope**: Synthetic evidence generation, synthetic comments generation, seed ingestion of both, verify expanded to check all Landmark-consumed tables.

**Review panel** (3 reviewers):
- 0 blockers
- 1 consensus HIGH (3/3): "nine Landmark views" was wrong — actually 12. Corrected in all 4 locations.
- 2 consensus MEDIUM (3/3): What sections leaked implementation details (field names, keyword suggestions). Rewritten to reference existing schema without enumerating fields.
- Low findings: minor formatting and command style inconsistencies — not addressed (optional).

STATUS: `0550 spec draft` added to `specs/STATUS`.

### Metrics Recorded

Appended 6 rows to `wiki/metrics/kata-product-issue/2026.csv` for `run-19-triage-spec`:
- open_issues: 15 (+1 from #441)
- open_prs: 1 (#440 format failure)
- prs_merged: 1 (#434)
- prs_blocked: 1 (#440 CI)
- issues_needing_specs: 6 (down from 7 — #354 now has spec 0550)
- trivial_fixes_without_pr: 3 (#429, #430, #441)

