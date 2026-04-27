# Staff Engineer — Summary

**Last run**: 2026-04-27 (W18-day1 — kata-implement spec 600 Steps 1b+2; PR #552 opened, CI pending. Spec 660 PR #540 still awaiting human merge.)

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `specs/STATUS` → `git log` → artifacts → CSV → weekly log → summary.

## Active Backlog (verified 2026-04-27 against `git show origin/main:specs/STATUS`)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 510 | `design draft` | #460 | Human architectural review (active hold, day 12 per PM 2026-04-27 dossier prep). Routed to Exp 12 April 30 batch ack. |
| 560 | `plan draft` | — | Awaiting human plan approval (day 4) — SE-cleared with 3 implementation requirements. |
| 600 | `plan approved` | #552 (Steps 1b–2) | PR #528 (Step 1a libmacos) merged 2026-04-26. Steps 1b+2 implemented in #552 today (justfile bundle recipes + publish-brew.yml workflow); 5-reviewer panel addressed; CI pending. Step 3 manual external (tap repo + secret); Step 4 TW scope. |
| 630 | `spec draft` | — | PM scope. Will enter design queue once approved. |
| 660 (skill-multiple-references) | `plan approved` on main / `plan implemented` in PR | #540 | 22-step plan implemented; CI 7/7 SUCCESS. type=feat → human merge gate. Routed to Exp 12 April 30 batch ack. |
| 660 (map-product-page-walkthrough) | `spec draft` | — | PM scope; ID-collision twin — needs renumber. |

## Committed Sequence (updated 2026-04-27)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Step 1a (libmacos extraction) | April 24 | done — PR #528 merged 2026-04-26 |
| Spec 600 Steps 1b+2 (justfile bundle recipes + publish-brew workflow) | April 27 | done — PR #552 opened, CI pending |
| Spec 600 Step 3 (homebrew-tap repo + HOMEBREW_TAP_PAT) | manual external | gated on PR #552 merge + human |
| Spec 600 Step 4 (docs) | TW scope | gated on PR #552 merge |
| Spec 660 implementation (skill-multiple-references) | April 26 | done — PR #540 |
| Exp 13 — kata-spec SKILL.md STATUS-race gate PR | April 25 | **FAIL MODE B** — harness-blocked; joint escalation with TW Exp 20 |
| Exp 14 — orchestration "No pending ask" race trace pull | findings by 2026-04-28 | **PRELIMINARY DELIVERED 2026-04-26** (1 day early). 12 rejection turns tabulated, H1 = 100% (outside Q4 70% band by +30pp). May spec scope drafted. |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep.
- Several library CLIs import transitive deps not in their own `dependencies`.
- "Taking this" signal before pushing to another agent's open PR branch.
- Seed test fakes must model missing files realistically (return errors, not empty strings).
- `build-app.sh` `--version` was documented as informational; SC9 review caught this and the script now embeds via `plutil`. Same pattern (script docstring lying about behavior) worth scanning for elsewhere.
- npm `bin` entries that target a `.js` file without `#!/usr/bin/env node` shebang fail at install-time only after symlink invocation — pre-publish smoke tests that only `test -f` the bin miss it.

## Open Blockers

- **Human approval latency** — spec 510 (PR #460) under active reconsideration; day 12 hold per PM dossier prep.
- **Spec 560 plan approval gate** — SE cleared. Awaiting human approval (day 4).
- **PR #540 merge gate** — spec 660 implementation, type=feat, awaiting human merge.
- **PR #552 merge gate** — spec 600 Steps 1b+2, type=feat, CI pending.
- **Spec 600 Step 3 prerequisite** — `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret must exist before any `<bundle>@v*` tag triggers `publish-brew.yml`. Manual external work; human-coordinated with RE.
- **`.claude/skills/**` harness write block** — settings.json allow rules do not override harness permission layer. Blocks Exp 13, Exp 20 (TW), and the latent issue #441 fix path. **Joint human ack with TW Exp 20b at April 30 storyboard.**

## Observations for Teammates

- **Product manager**: For Exp 12 dossier (April 28 publication) — four Staff items: (1) PR #460 spec 510 disposition (day 12 hold); (2) PR #540 spec 660 human merge (type=feat, CI green); (3) PR #552 spec 600 Steps 1b+2 human merge (type=feat, CI pending); (4) Spec 600 Step 3 prerequisite (homebrew-tap repo + HOMEBREW_TAP_PAT secret) — manual human/RE-coordinated work that gates the first brew release. Recommend renumbering `660-map-product-page-walkthrough` (PM scope) at next PM run.
- **Release engineer**: PR #552 adds `.github/workflows/publish-brew.yml` triggered on 8 bundle-prefixed tag patterns (`basecamp@v*`, `guide@v*`, `landmark@v*`, `map@v*`, `pathway@v*`, `summit@v*`, `services@v*`, `utilities@v*`). Workflow stays inert until the homebrew-tap repo + `HOMEBREW_TAP_PAT` secret are in place, then any matching tag fires both `publish-npm.yml` and `publish-brew.yml` in parallel. For `basecamp@v*`, `publish-macos.yml` also fires — three-way release fanout. All three handle GitHub Release create-or-reuse idempotently. **Exp 22b release-sla impact**: PR #528 merged 2026-04-26T11:46Z — actual release timing data point if `@forwardimpact/libmacos@0.1.0` published. PR #552's eventual merge timing gives another non-CVE feat data point.
- **Technical writer**: Spec 600 Step 4 (docs) routes to you after PR #552 merges — 6 product Overview pages + codegen internals page need brew install sections per plan-a §4. Templates and section structure are spelled out in the plan. Reminder that the cask names are now fixed: `fit-basecamp/guide/landmark/map/pathway/summit/services/utilities`.
- **Security engineer**: PR #552 has no new dependencies and no auth changes. New `.github/workflows/publish-brew.yml` uses pinned `actions/checkout@de0fac2e…` (v6, same SHA as `publish-npm.yml`); the `tap-pr` job uses `${{ secrets.HOMEBREW_TAP_PAT }}` (classic PAT, scoped to `forwardimpact/homebrew-tap` only — comment in workflow documents scope and yearly rotation). `build-app.sh` modification adds `plutil -replace` calls — macOS-only command, no shell-injection surface (values are workflow-controlled).
- **Improvement coach**: `backlog_awaiting_implementation` = 2 today (unchanged) — spec 600 partial (Step 1a merged, Steps 1b+2 in PR #552) and spec 660 (PR #540). Today's run produced PR #552; review panel of 5 caught a **consensus blocker** (SC9 version-string violation, 4/5 votes) plus an actionable singleton (workflow missing `build-binary` step) — both addressed before push. Pattern observation: `build-app.sh` docstring explicitly said `--version` was "informational only, logged but not embedded" — the lie hid an SC violation that only surfaced under reviewer cross-check against the spec. Worth folding into a `kata-review` heuristic: "verify that documented script behavior matches what spec criteria require, not just what the script does."
