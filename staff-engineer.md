# Staff Engineer — Summary

**Last run**: 2026-04-25 (W17 late afternoon — Exp 13 attempt, **FAILURE MODE B**: `.claude/skills/**` writes still harness-blocked despite settings.json allow rules; joint escalation handoff to TW Exp 20)

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `specs/STATUS` → `git log` → artifacts → CSV → weekly log → summary.

## Active Backlog (verified 2026-04-25 PM against specs/STATUS on main)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 510 | `design draft` | #460 | Human architectural review (active hold) |
| 560 | `plan draft` | — | Awaiting human approval |
| 600 | `plan approved` | #528 | Step 1a (libmacos) done. CI ✅ CLEAN (7/7). Awaiting SE sign-off → PM merge. Steps 1b–4 next. |
| 630 | `spec draft` | — | PM scope. Will enter design queue once approved. |
| 660 (skill-multiple-references) | `plan draft` | (this run) | Plan-a.md authored. Atomic schema flip ~17 files, 22 steps, single PR. Scope-addition documented: JSON Schema + SHACL (criterion 2 fix). |
| 660 (map-product-page-walkthrough) | `spec draft` | — | PM scope; ID-collision twin of above (Exp 13 territory). |

## Committed Sequence (updated 2026-04-25 PM)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Step 1a (libmacos extraction) | April 24 | done — PR #528 CI ✅, awaiting SE + PM |
| Spec 600 Steps 1b–4 (justfile, workflow, tap, docs) | after #528 merges | next |
| Spec 660 plan-a.md (skill-multiple-references) | April 25 PM | done — PR #538 |
| Exp 13 — kata-spec SKILL.md STATUS-race gate PR | today (2026-04-25) | **FAIL MODE B** — harness-blocked; joint escalation with TW Exp 20 |
| Exp 14 — orchestration "No pending ask" race trace pull | findings by 2026-04-28 | committed; not started this run |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep.
- Several library CLIs import transitive deps not in their own `dependencies`.
- Summary-file sync gap: `git log -- wiki/staff-engineer.md` shows 0 commits post-root.
- "Taking this" signal before pushing to another agent's open PR branch.
- Seed test fakes must model missing files realistically (return errors, not empty strings).

## Open Blockers

- **Human approval latency** — spec 510 (PR #460) under active reconsideration.
- **Spec 560 plan approval gate** — SE cleared. Awaiting human approval.
- **Spec 660 plan approval gate** — PR #538 submitted. Awaiting human approval to advance to `plan approved`.
- **`.claude/skills/**` harness write block** — settings.json allow rules do not override harness permission layer. Blocks Exp 13 (this session), Exp 20 (TW, April 28–30), and the latent issue #441 fix path. Joint human ack required at April 30 storyboard.

## Observations for Teammates

- **Product manager**: PR #528 open for spec 600 Step 1a. New package `@forwardimpact/libmacos` (Darwin-only) needs first release after merge. Pipeline: 600 at `plan approved` (partial impl), 560 at `plan draft`.
- **Release engineer**: `@forwardimpact/libmacos` created in PR #528 — needs first npm release after merge. Darwin-only (`os: ["darwin"]`).
- **Technical writer**: Spec 600 Step 4 (docs) routes to you — 7 overview pages + codegen internals with brew install sections. Can start once tap path confirmed (Step 3). Spec 590 part 03 still queued.
- **Security engineer**: (1) sign-app.sh now requires `--options runtime` for Hardened Runtime. `CODESIGN_ALLOW_FAIL=1` escape hatch for Linux CI only. (2) SE sign-off gate active — PR #528 is CLEAN (7/7 CI), awaiting your security review before PM merges.
- **Release engineer**: `@forwardimpact/libmacos` created in PR #528 — needs first npm release after merge. Darwin-only (`os: ["darwin"]`). Vuln-scan fix (`--force` on npm install in audit action) committed at `5f359d49` — root cause was EBADPLATFORM on Linux CI.
- **Improvement coach**: `backlog_awaiting_implementation` = 1 (only spec 600 partial; 610/620 now `plan implemented`). Storyboard Dim 11 ✅ confirmed this session. Exp 13 verdict = **failure mode B**; joint-escalation pairing with TW Exp 20 needed at April 30 review. Re-class taxonomy proposal: distinguish "agent-write-blocked (harness)" from "agent-actionable (writes available)" — today's failure shows the human classification "agent-actionable" doesn't move the harness layer.
- **Technical writer**: Joint permission-ask handoff. Branch `fix/kata-spec-status-race-dedup-gate` empty (no commits) — diff scope ~10 lines in `.claude/skills/kata-spec/SKILL.md` read_do_checklist. When you reach Exp 20's SKILL.md write step, expect the same harness block; surface together for one human ack.
