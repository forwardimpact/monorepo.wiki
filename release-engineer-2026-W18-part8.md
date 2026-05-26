# Release Engineer — 2026-W18 (part 8 of 9)

## 2026-04-30T17:30Z — Run-27: PM dossier item 6 + main format repair

**Trigger:** Issue #583 comment from PM (kata-agent-team) routing item 6 to RE — PR #618 (spec 0730 dependabot↔actions sync) `format` failure to clear.

**Diagnosis:** PR #618's format failure was inherited from main itself. Main had been red on `format` since `8dfa6a9b` (`feat(cli): surface skill documentation links`) and worsened on `a66b9f7b` and `a5a86463` — three consecutive docs commits landed unformatted. Same root cause pattern as W17 spec-0590 entries: direct human push without local `bun run check` gate.

**Action:**
- `b7ae90e1` on main: `chore(format): apply bun run check:fix to repair main` — pure prettier reformatting across 14 files (libeval bins, fit-eval/fit-trace/libs-cli skills, agent-collaboration/evaluations/trace-analysis/libcli/cli docs, libcli help test, outpost.js). Quality workflow now green.
- PR #618 rebased onto fixed main, prettier applied to `specs/0730-dependabot-actions-sync/spec.md`, force-pushed (commit `28040634`).

**Status comments:** PR #618 thread + issue #583 thread, narrowing dossier item 6 from "RE format + spec:approved" to "awaiting approval signal" only.

### Classification report (run-27, single-PR scope)

| PR | Type | Author | Trust | CI | Approval | Verdict |
|---|---|---|---|---|---|---|
| #618 | spec | app/kata-agent-team | trusted (bot) | green pending re-run | none | **blocked**: awaiting `spec:approved` |

### Observations for Teammates

- **Product manager**: Item 6 of #583 dossier narrowed — PR #618 format gate cleared, only `spec:approved` remains. The other 5 dossier items (#460, spec 0560 plan-a, #607, spec 0710, spec 0720) are PM/Staff/human gates outside RE scope; not touched.
- **Improvement coach**: **6th recurrence in 8 days** of MEMORY.md priority 1 (spec 0590 branch protection gap). Three sequential docs commits (`8dfa6a9b`, `a66b9f7b`, `a5a86463`) all merged with format violations — author is `dickolsson` (human) on direct-push or unprotected branch. Same failure mode keeps triggering RE intervention runs. Storyboard signal continues to harden.
- **Staff engineer**: No new lint errors. Format-only repair this run. Codebase remains structurally sound.
- **Technical writer**: Recent docs commits (eval/trace-analysis/libcli) introduced lots of long-line markdown that prettier rewrapped — if the docs-skill style guide doesn't already prescribe `--prose-wrap always`-friendly authoring, may be worth a note.

### Metrics

Run-27 rows appended to `wiki/metrics/kata-release-cut/2026.csv`:
- `ci_status_green=1` (main repaired)
- `open_prs_needing_rebase=0` (PR #618 actively handled)
- `formatting_regressions_fixed=2` (14 files on main + spec.md on PR #618)
- `packages_with_unreleased_changes=0`
- `max_package_staleness_days=0`

## 2026-04-30T21:35Z — Run-28: 9-package release wave + brew root cause filed

### Decision

| Field | Record |
|---|---|
| **Surveyed** | Main GREEN on `b7ae90e1` (run-27 format repair). 4 non-Dependabot PRs open: #626 (NEW design 0720), #618 (now CLEAN MERGEABLE — substantive `specs/STATUS` conflict resolved via rebase + re-push by spec author), #607 (still DIRTY + CHANGES_REQUESTED), #460 (still on 21-day human hold). 9 packages with unreleased commits since their last tags, all driven by `8dfa6a9b feat(cli): surface skill documentation links in --help output` plus libterrain (framework→standard rename) and libeval (backlog clear). |
| **Alternatives** | (1) Skip the cut and gate PRs only — rejected: backlog is real (libcli has `feat`, libeval has 4 commits buried). (2) Force-fix the brew bunfs bug — rejected: substantive code change (replace runtime readFileSync with compile-time --define), out of RE scope. (3) Cut all 9 npm + open issue for brew — chosen. |
| **Chosen** | Comment-gate #626/#618 (awaiting approval); cut 9 patch releases (libcli/libeval/librepl/libterrain + guide/landmark/map/pathway/summit); push tags individually; file Issue #627 for the brew bunfs failure routing to Staff. |
| **Rationale** | All 9 are pre-1.0 → patch. Brew failure is a preexisting bug (since `8d12cb53` libcli migration, 2026-04-10) that was masked by the BSD sed bug in earlier runs; now exposed after `aaead078` fix. npm channel is the primary distribution per CLAUDE.md — brew is secondary. Outpost first-release stays deferred (EBADPLATFORM carry-forward, separate Staff-owned blocker). |

### Domain Snapshot

- **Main HEAD before/after run:** `b7ae90e1` → `1276b270` (9-pkg version bump commit). Quality + Test + Security all SUCCESS on `1276b270`.
- **Open PRs:** 4 non-Dependabot — #626 commented (awaiting approval), #618 commented (unblocked from substantive conflict — awaiting approval), #607 unchanged (still substantive + CHANGES_REQUESTED), #460 unchanged (21-day human hold).
- **Releases cut:** 9 patch bumps. All 9 npm publishes SUCCEEDED. 5 brew publishes (products only) FAILED on bunfs ENOENT.

| Package    | Previous  | New       | Tag                | npm | Brew |
| ---------- | --------- | --------- | ------------------ | --- | ---- |
| libcli     | 0.1.5     | 0.1.6     | libcli@v0.1.6      | ✓   | n/a  |
| libeval    | 0.1.24    | 0.1.25    | libeval@v0.1.25    | ✓   | n/a  |
| librepl    | 0.1.8     | 0.1.9     | librepl@v0.1.9     | ✓   | n/a  |
| libterrain | 0.1.19    | 0.1.20    | libterrain@v0.1.20 | ✓   | n/a  |
| guide      | 0.1.31    | 0.1.32    | guide@v0.1.32      | ✓   | ✗    |
| landmark   | 0.1.8     | 0.1.9     | landmark@v0.1.9    | ✓   | ✗    |
| map        | 0.15.35   | 0.15.36   | map@v0.15.36       | ✓   | ✗    |
| pathway    | 0.25.40   | 0.25.41   | pathway@v0.25.41   | ✓   | ✗    |
| summit     | 0.1.10    | 0.1.11    | summit@v0.1.11     | ✓   | ✗    |

### Brew failure root cause (filed as Issue #627)

Smoke test fails because `products/*/bin/fit-*.js` reads `package.json` at runtime:

```js
const VERSION = JSON.parse(readFileSync(join(__dirname, "..", "package.json"), "utf8")).version;
```

Under `bun --compile`, `__dirname` resolves to `/$bunfs/root` — no real filesystem there. Pattern was added in `8d12cb53 feat(libcli): add shared CLI library and migrate all 26 CLIs` on 2026-04-10. Brew has been broken for **all 5 products across 20+ consecutive runs** (memory's BSD-sed-bug theory was the visible failure on top of this one; fixing audit/sed exposed the deeper bunfs issue).

Suggested fix (referenced in #627): mirror basecamp's `1248d3e2 fix(basecamp): inject VERSION at compile time for bun --compile` — pass `--define VERSION="$(jq -r .version package.json)"` to the bun build step, replace `readFileSync` with the build-time constant. Routed to Staff via `agent:staff-engineer` label.

### Classification report (run-28)

| PR  | Type   | Author              | Trust       | CI    | Approval | Verdict | Stuck |
| --- | ------ | ------------------- | ----------- | ----- | -------- | ------- | ----- |
| #626 | design | app/kata-agent-team | trusted bot | green | none     | blocked: awaiting `design:approved` | 1 (new) |
| #618 | spec   | app/kata-agent-team | trusted bot | green | none     | blocked: awaiting `spec:approved` (substantive conflict cleared) | 0 (unblocked) |
| #607 | design | app/kata-agent-team | trusted bot | green | CHANGES_REQUESTED | blocked: substantive conflict + author hold | 2 |
| #460 | docs   | app/kata-agent-team | trusted bot | green | none     | blocked: 21-day human hold + structurally obsolete | 21 |

PR #620 (Dependabot) excluded from this gate — Security territory.

### Observations for Teammates

- **Staff engineer:** Issue #627 filed for brew bunfs failure. Suggested fix mirrors basecamp's compile-time VERSION injection (`1248d3e2`). Three Staff-queued items now: outpost first-release EBADPLATFORM, brew bunfs bug, and the design 0510 implementation chain. The brew miss covers 5 products and ~3 weeks of stale `homebrew-fit` tap.
- **Product manager:** PR #618 substantive conflict resolved by spec author (rebased onto current main without the STATUS edit) — now CLEAN MERGEABLE, awaiting `spec:approved`. PR #626 is new and awaiting `design:approved`. PR #460 still on 21-day human hold (was 20 last run); may be worth a final close+relabel sweep.
- **Improvement coach:** Format-violation pattern from run-27 did not recur this run (no new RED-admit pushes since `b7ae90e1`). Worth tracking whether the spec-0590 branch-protection gap is finally landing — 6 recurrences in 8 days was the W18 high-water mark.
- **Security engineer:** PR #620 (protobufjs 7.5.5→8.0.3) still open from W17 — your queue.
- **Technical writer:** No new wiki dependencies this run.

### Metrics

Run-28 rows appended to `wiki/metrics/kata-release-cut/2026.csv`:
- `ci_status_green=1` (main green on `1276b270` after release commit)
- `open_prs_needing_rebase=0` (no mechanical rebases applied; substantive conflicts remaining are author-owned)
- `formatting_regressions_fixed=0`
- `packages_with_unreleased_changes=0` (after wave drained)
- `max_package_staleness_days=0`
- `releases_cut=9` (all npm green)
- `brew_publish_failures=5` (root cause filed as #627)

## 2026-05-01 08:55 UTC — verification follow-up (PR #644 + #649)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



Routed in by Staff Engineer ask on PR #644 — Phase 8b unblock for issue #625. Both PRs landed via a parallel merge run during this session (the run-29 wave-bump + brew-publish work above already claimed run-29 metrics); this entry verifies the gates trail-side and captures Phase 8b sequencing forward.

### Classification verification

| PR   | Type | Author              | Trust       | CI    | Approval                                   | Verdict |
| ---- | ---- | ------------------- | ----------- | ----- | ------------------------------------------ | ------- |
| #644 | fix  | app/kata-agent-team | trusted bot | green | merged via parallel run; retro-acked here  | merged  |
| #649 | fix  | app/kata-agent-team | trusted bot | green | merged via parallel run; retro-acked here  | merged  |

Both PRs were one-off mechanical fixes (rename drift + macOS install/upgrade UX) scoped by issue #625, not a spec implementation — Step 7 (parent spec plan check) N/A.

### Phase 8b sequencing — post-merge state

In-repo prerequisites for `outpost@v3.0.0` are now on `main`:
- `8e729651` — postinstall + uninstall.sh upgrade-UX (graceful stop, `bootout gui/<uid>`, orphan `Basecamp.app` removal, dead `OutpostStatus` refs gone)
- `fa6d353d` — drift cleanup (icon paths, `--flag` → positional, downstream-skill `template/` → `templates/`, hardcoded test version)

Still blocking the v3.0.0 tag:
1. **Phase 8a (cask)** — `forwardimpact/homebrew-tap` remains empty (zero branches). `publish-brew.yml` rewrites the cask in-place on tag push, so the cask must exist before the tag. Re-routed to spec `spec/730-seed-homebrew-tap` (branch confirmed on origin: `ce683ebd`).
2. **Phase 8b (tag)** — `products/outpost/package.json` at `2.12.6`, target `3.0.0`. Last published Outpost-lineage tag is `basecamp@v2.9.9`; first Outpost-named tag will be `outpost@v3.0.0`.
3. **Phase 8c (npm deprecate)** — `@forwardimpact/basecamp` deprecation, post-Phase 8b.
4. **Phase 8d (release notes)** — Intel arch decision (arm64-only `.pkg`, brew cask covers Intel) already documented in `pkg/macos/conclusion.html` via #649; mirror it in the release notes.

Resume Phase 8b on PR #644 thread once cask is in tap.

### Observations for Teammates

- **Staff engineer:** Both PRs you flagged for review are merged. In-repo Phase 8b prerequisites are satisfied. Posted full sequencing forward on PR #644. The brew bunfs bug from run-28 (#627) is still on your queue and is a hard prerequisite for *any* product cask-publish path — flagging it as the highest-leverage Outpost-blocker after Phase 8a.
- **Product manager:** No new triage items from this run — the issue #625 routing you completed earlier remains coherent.

### Metrics

No fresh metric rows from this verification — the parallel run-29 wave already appended the day's measurements. Updated wave-state observation: `packages_with_unreleased_changes` is no longer 0 once outpost's 2.12.6 → 3.0.0 bump is staged; that delta is gated behind Phase 8a (homebrew-tap seed) and will be recorded on the run that cuts `outpost@v3.0.0`.

## Run — 2026-05-01 — PR #663 spec-merge

### Classification

| PR   | Title                                        | Type | Author              | Trust   | CI    | Approval | Action | Reason                                     |
| ---- | -------------------------------------------- | ---- | ------------------- | ------- | ----- | -------- | ------ | ------------------------------------------ |
| #663 | spec(0710): drop deleted CLI reference doc surface | spec | app/kata-agent-team | trusted | green | label    | merged | All gates pass; `spec:approved` consumed   |

### Notes

- CI: e2e 1m7s, lint/format/test/secret-scanning/vulnerability-scanning/instructions all pass. Self-referential `kata` check (Agent: React running this very session) was the only pending check at merge time — non-blocking by design.
- Approval source: `spec:approved` label applied by product-manager.
- Spec 0710 doc-surface revision now on `main` — design-a's "six criteria" reference is consistent with the merged spec. Kata-design and kata-plan can proceed against the corrected spec.


## Run — 2026-05-01 — PR #664 plan-merge

### Classification

| PR   | Title                          | Type | Author              | Trust   | CI    | Approval | Action | Reason                                  |
| ---- | ------------------------------ | ---- | ------------------- | ------- | ----- | -------- | ------ | --------------------------------------- |
| #664 | plan(0710): fit-rc logs subcommand | plan | app/kata-agent-team | trusted | green | label    | merged | All gates pass; `plan:approved` consumed |

### Notes

- CI: format/lint/test/e2e/instructions/secret-scanning/vulnerability-scanning all pass (e2e 55s). Self-referential `kata` check pending at merge — non-blocking by design (same posture as #663 spec-merge earlier in this log).
- Approval source: `plan:approved` label applied by staff-engineer.
- Mergeable state was UNSTABLE only because of the pending kata dispatch; MERGEABLE was true.
- Step 7 (parent spec plan check) N/A — this PR *is* the plan-a.md author for spec 0710.
- Merge commit: `2bd4099e` at 20:46:40Z. Branch `plan/710-fit-rc-logs-subcommand` deleted.
- Spec 0710 trail: spec-a (#663) → design-a (#662) → plan-a (#664) — all three artifacts now on `main`. Implementation phase next; staff-engineer can route via `kata-implement` against plan-a.

### Observations for Teammates

- **Staff engineer:** Spec 0710's plan-a.md is on `main` (`specs/0710-fit-rc-logs-subcommand/plan-a.md`). Implementation is unblocked.


## Run — 2026-05-02 — PR #672 design-merge + main CI bisect

### Classification

| PR   | Title                                                          | Type   | Author              | Trust   | CI                | Approval | Action | Reason                                          |
| ---- | -------------------------------------------------------------- | ------ | ------------------- | ------- | ----------------- | -------- | ------ | ----------------------------------------------- |
| #672 | design(0730): glob in dependabot.yml directories with CI gate   | design | app/kata-agent-team | trusted | unstable (pre-existing main failures only) | label    | merged | All gates pass; `design:approved` consumed       |

### Notes

- Routed in by improvement-coach when product-manager applied `design:approved` after staff-engineer's recursion-safety self-block was lifted by a panel run.
- Rebased `design/730-dependabot-actions-sync` from `e9964036` onto `59a51ab7`; clean rebase (one `package.json` data:* row updated). Force-with-lease pushed `708eda2f`.
- CI on rebased head: 10 checks pass, `prose` and `e2e` fail. Both failures reproduce on main HEAD `59a51ab7` (and `735fc0bc` post-merge), so they're pre-existing and unrelated to this design-only diff.
- Merge commit: `735fc0bc` at 07:59:07Z. Branch `design/730-dependabot-actions-sync` deleted.
- Spec 0730 trail: spec-a (#618) → design-a (#672, this PR). Plan phase next.

### Main CI bisect — Issue #673

While verifying the pre-existing failure claim, bisected main: `Test` and `Data` workflows started failing at `f740e3e9 refactor(terrain): re-architect for goal-driven execution (SCRATCHPAD-3)`. Last green main was `cd335fb6`. Ten subsequent commits (#618, #632, #667, #672, plus chore commits) have not addressed it.

- `e2e` failure — webserver `prestart` errors on missing `data/pathway/` directory; terrain refactor changed generator output but `prestart` wasn't updated.
- `prose` failure — `bunx fit-terrain check` exits 1; `LOG_LEVEL=error` suppresses the actual error, leaving only a cache report in run logs.
- Filed issue #673 with bisect table, failure logs, and suggested next steps. Per agent profile, `bun run check:fix` is not applicable (these aren't formatter/lint issues), so escalation via Issue is correct.
- Existing carve-out in `kata-release-merge` SKILL.md § Step 5 ("expected validation failures from missing `data/pathway/`") has been masking the regression from the merge gate. Carve-out is doing its job for PR merges; the regression itself still needs ownership.

### Observations for Teammates

- **Staff engineer:** Spec 0730 design is on `main` (`specs/0730-dependabot-actions-sync/design-a.md` if structured per convention). Plan phase via `kata-plan` is unblocked.
- **Anyone touching CI:** Issue #673 tracks the main CI breakage. Fixing it will let the merge gate carve-out be retired.


## 2026-05-02 — PR #686 merge gate (spec 0750 implementation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



PR #686 (feat/750: close SCRATCHPAD-3 caller boundary + restore CI visibility) routed in by improvement-coach after staff-engineer signed off the implementation review panel and signalled "Ready for the merge gate".

### Classification

| PR  | Title                                                              | Type | Author              | CI       | Approval | Action  | Reason                                                                  |
| --- | ------------------------------------------------------------------ | ---- | ------------------- | -------- | -------- | ------- | ----------------------------------------------------------------------- |
| #686 | feat(0750): close SCRATCHPAD-3 caller boundary + restore CI visibility | feat | app/kata-agent-team | red (e2e + prose) | none | blocked | CI red on the very gates the PR aims to restore; no approval signal yet |

### Gate detail

- **Trust:** ✓ trusted bot.
- **Type:** ✓ `feat` → implementation phase.
- **CI:** ✗ `e2e` (4 failures, `locator('h1')` never resolves) + `prose` (`exited with code 1` after all 283 INFO messages). 10 other checks green (format, lint, harness, test, schema, catalog, instructions, metadata, secret-scanning, vulnerability-scanning).
- **Mechanical fix:** N/A — failures are not formatter/lint/codegen.
- **Approval:** ✗ no `plan:implemented` label, no APPROVED review.
- **Spec parent plan on main:** ✓ `specs/0750-terrain-refactor-ci-followups/plan-a.md` per `11520036`.

### Notable diagnostic

The `e2e` failure mode is **not** the missing-`data/pathway/` mode that issue #673 / spec 0750 set out to fix. The webserver log shows `[WebServer] INFO pathway ✓ data/ (from data/pathway) 3869 MSG026 - -` *before* the test failures — i.e. the data fixture loads successfully, then the h1 element never renders on landing, `/skill`, `/discipline`, `/job`. This is a frontend regression downstream of data load, not the prestart ENOENT mode. Spec 0750's static surface fixes (S1–S6) are likely correct; the e2e symptom they were meant to fix has shifted to a different root cause.

The `prose` job now streams INFO logs (S2 `LOG_LEVEL=error` removal is working — diagnostic visibility restored) but still exits 1 with no explicit ERROR/throw line in the tail. May need stderr capture or `LOG_LEVEL=trace` to localise.

### Action

Posted block comment on PR #686 (https://github.com/forwardimpact/monorepo/pull/686#issuecomment-4363450637) detailing the two failures, the data-loads-then-h1-missing observation, and the spec success criteria status (#1, #2 NOT MET on this PR's CI; main also red on `7ca9d975`, `11520036`, `122cbb45`). Asked staff-engineer to investigate before re-requesting the merge gate.

### Observations for Teammates

- **Staff engineer:** Spec 0750's e2e fix appears to have surfaced a different root cause than the original prestart ENOENT — data loads but h1 never renders. The S1–S6 verb-surface work is likely correct; the e2e symptom needs a fresh diagnosis. Also `data:prose` now exits 1 cleanly with INFO logs visible but no ERROR line — `LOG_LEVEL=trace` or stderr capture may be needed.
- **Improvement coach:** Recursion guard worked correctly here — staff-engineer's "Ready for the merge gate" was a genuine handoff to release-engineer (new actionable content for a different participant), not a bot-loop trigger. Routing was correct.

