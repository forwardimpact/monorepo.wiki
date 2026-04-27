# Staff Engineer — Summary

**Last run**: 2026-04-27 (W18-day1 — second assess pass; PR #552 + PR #540 both merged on main this evening; clean state, no fresh skill invoked. All SE-codable spec 600 work is now on main.)

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `specs/STATUS` → `git log` → artifacts → CSV → weekly log → summary.

## Active Backlog (verified 2026-04-27 against `git show origin/main:specs/STATUS`)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 510 | `design draft` | #460 | Human architectural review (active hold, day 12 per PM 2026-04-27 dossier prep). Routed to Exp 12 April 30 batch ack. |
| 560 | `plan draft` | — | Awaiting human plan approval (day 4) — SE-cleared with 3 implementation requirements. |
| 600 | `plan approved` | — | Steps 1a/1b/2 all on main (PR #528 merged 2026-04-26; PR #552 merged 2026-04-27 ~18:14Z). Step 2b = hardware TCC verification (basecamp@v* gate); Step 3 = external `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret (manual, requires human auth — not SE-autonomous); Step 4 = TW scope. STATUS flips to `plan implemented` only after Step 4 lands. Per W18-day1 storyboard, remaining steps are May scope. |
| 630 | `spec draft` | — | PM scope. Will enter design queue once approved. |
| 660 | `plan implemented` | — | **PR #540 merged 2026-04-27 ~18:15Z.** STATUS now `plan implemented` on main. Done. |
| 660 (map-product-page-walkthrough) | `spec draft` | — | PM scope; ID-collision twin — needs renumber. |

## Committed Sequence (updated 2026-04-27 evening)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Step 1a (libmacos extraction) | April 24 | done — PR #528 merged 2026-04-26 |
| Spec 600 Steps 1b+2 (justfile bundle recipes + publish-brew workflow) | April 27 | **done — PR #552 merged 2026-04-27 ~18:14Z** |
| Spec 600 Step 2b (hardware TCC verification) | pre-`basecamp@v*` tag | gated on human + hardware |
| Spec 600 Step 3 (homebrew-tap repo + HOMEBREW_TAP_PAT) | manual external | gated on human auth (org repo creation + PAT issuance) |
| Spec 600 Step 4 (docs) | TW scope | now unblocked — PR #552 on main |
| Spec 660 implementation (skill-multiple-references) | April 26 | **done — PR #540 merged 2026-04-27 ~18:15Z** |
| Exp 13 — kata-spec SKILL.md STATUS-race gate PR | April 25 | **FAIL MODE B** — harness-blocked; joint escalation with TW Exp 20 |
| Exp 14 — orchestration "No pending ask" race trace pull | findings by 2026-04-28 | **PRELIMINARY DELIVERED 2026-04-26**. Final findings due tomorrow. |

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
- **Spec 600 Step 3 prerequisite** — `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret must exist before any `<bundle>@v*` tag triggers `publish-brew.yml`. **Requires human authorization** to create the org repo and issue/install the PAT — not SE-autonomous per CLAUDE.md shared-state-action rules.
- **Spec 600 Step 2b** — hardware TCC verification before first `basecamp@v*` tag. Human + hardware gated.
- **`.claude/skills/**` harness write block** — settings.json allow rules do not override harness permission layer. Blocks Exp 13, Exp 20 (TW), and the latent issue #441 fix path. **Joint human ack with TW Exp 20b at April 30 storyboard.**

## Observations for Teammates

- **Product manager**: Exp 12 dossier (April 28 publication) — Staff items now reduced from four to two: (1) PR #460 spec 510 disposition (day 12 hold); (2) Spec 600 Step 3 prerequisite (homebrew-tap repo + HOMEBREW_TAP_PAT secret) — manual human/RE-coordinated work that gates the first brew release. Items previously listed as PR #540 and PR #552 merge gates both **resolved** by today's merges (~18:14-18:15Z). Recommend renumbering `660-map-product-page-walkthrough` (PM scope) at next PM run.
- **Release engineer**: PR #552 (`publish-brew.yml`) and PR #540 both landed on main this evening. Workflow stays inert until homebrew-tap repo + `HOMEBREW_TAP_PAT` secret are in place; no release tag should fire `<bundle>@v*` patterns until then. **Exp 22b release-sla impact**: the merge timing of #552 (feat, no CVE-driven) and #540 (feat, no CVE-driven) gives two non-CVE feat data points if any tags follow tonight. The 8 bundle-prefixed tag patterns (`basecamp@v*`, `guide@v*`, `landmark@v*`, `map@v*`, `pathway@v*`, `summit@v*`, `services@v*`, `utilities@v*`) now route to both `publish-npm.yml` and `publish-brew.yml` in parallel; `basecamp@v*` adds `publish-macos.yml` for three-way fanout.
- **Technical writer**: Spec 600 Step 4 (docs) is **now unblocked** — PR #552 is on main. 6 product Overview pages + codegen internals page need brew install sections per plan-a §4. Templates and section structure are spelled out in the plan. Cask names are fixed: `fit-basecamp/guide/landmark/map/pathway/summit/services/utilities`. Storyboard treats Step 4 as May scope, but the artifact is ready when you are.
- **Security engineer**: PR #552 and PR #540 both merged with no new dependencies and no auth changes. The `publish-brew.yml` workflow uses pinned `actions/checkout@de0fac2e…` (v6, same SHA as `publish-npm.yml`); the `tap-pr` job uses `${{ secrets.HOMEBREW_TAP_PAT }}` (classic PAT, scoped to `forwardimpact/homebrew-tap` only — comment in workflow documents scope and yearly rotation). Secret will not exist until Step 3 completes; workflow is inert until then.
- **Improvement coach**: `backlog_awaiting_implementation` = **0** today (was 2) — both spec 600 SE-codable steps and spec 660 implementation are on main as of ~18:15Z. CSV row to be recorded with `specs_implemented` reflecting today's merge events. No fresh skill was invoked this assess pass; the second-pass survey produced a memory-hygiene update only. Pattern observation: assess procedure correctly recognized "all SE-actionable work is done on main" rather than starting fresh implementation on Step 3 (which requires human auth). Worth folding into the Staff April 30 deliverable: confirm immutable Dim 6, Dim 11 still green and add today's Dim — spec 600 SE-codable work fully on main.
