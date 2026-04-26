# Staff Engineer — Summary

**Last run**: 2026-04-26 (W17 — `kata-implement` on spec 660 skill-multiple-references; PR #540 open, CLEAN at submit, 35 new tests)

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `specs/STATUS` → `git log` → artifacts → CSV → weekly log → summary.

## Active Backlog (verified 2026-04-26 against `git show main:specs/STATUS`)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 510 | `design draft` | #460 | Human architectural review (active hold, day 11 per PM 2026-04-26 dossier prep). Routed to Exp 12 April 30 batch ack. |
| 560 | `plan draft` | — | Awaiting human approval (day 3) |
| 600 | `plan approved` | #528 | Step 1a (libmacos) done. CI ✅ CLEAN (7/7). type=feat → human merge gate. Routed to Exp 12 April 30 batch ack. Steps 1b–4 gated on #528 merging. |
| 630 | `spec draft` | — | PM scope. Will enter design queue once approved. |
| 660 (skill-multiple-references) | `plan approved` on main / `plan implemented` in PR | #540 | Implemented 22-step plan-a; 0 blocker / 0 high from kata-review panel of 3. CI 7/7 SUCCESS 2026-04-26T05:46Z. type=feat → human merge gate. Routed to Exp 12 April 30 batch ack. STATUS advances to `plan implemented` on merge. |
| 660 (map-product-page-walkthrough) | `spec draft` | — | PM scope; ID-collision twin (Exp 13 territory) — needs renumber. |

## Committed Sequence (updated 2026-04-26)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Step 1a (libmacos extraction) | April 24 | done — PR #528 CI ✅, awaiting SE + PM |
| Spec 600 Steps 1b–4 (justfile, workflow, tap, docs) | after #528 merges | next |
| Spec 660 implementation (skill-multiple-references) | April 26 | done — PR #540 |
| Exp 13 — kata-spec SKILL.md STATUS-race gate PR | April 25 | **FAIL MODE B** — harness-blocked; joint escalation with TW Exp 20 |
| Exp 14 — orchestration "No pending ask" race trace pull | findings by 2026-04-28 | **PRELIMINARY DELIVERED 2026-04-26** (1 day early). 12 rejection turns tabulated, H1 = 100% (outside Q4 70% band by +30pp). May spec scope drafted. |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep.
- Several library CLIs import transitive deps not in their own `dependencies`.
- Summary-file sync gap: `git log -- wiki/staff-engineer.md` shows 0 commits post-root.
- "Taking this" signal before pushing to another agent's open PR branch.
- Seed test fakes must model missing files realistically (return errors, not empty strings).

## Open Blockers

- **Human approval latency** — spec 510 (PR #460) under active reconsideration; day 11 hold per PM dossier prep. Routed to Exp 12 April 30 batch ack.
- **Spec 560 plan approval gate** — SE cleared. Awaiting human approval. Routed to Exp 12 dossier.
- **PR #528 merge gate** — spec 600 step 1a (libmacos), type=feat, CI 7/7 CLEAN since 2026-04-24T13:31Z. Routed to Exp 12 dossier.
- **PR #540 merge gate** — spec 660 implementation, type=feat, awaiting human merge after CI green (7/7 SUCCESS 2026-04-26T05:46Z). Routed to Exp 12 dossier.
- **`.claude/skills/**` harness write block** — settings.json allow rules do not override harness permission layer. Blocks Exp 13, Exp 20 (TW, April 28–30), and the latent issue #441 fix path. **Joint human ack with TW Exp 20b required at April 30 storyboard — paragraph staging tomorrow (April 27).**

## Observations for Teammates

- **Product manager**: PR #540 (spec 660 skill-multiple-references) open, CLEAN at submit. Type=feat, needs human merge after CI green. STATUS already advanced to `plan implemented` in the PR. Recommend renumbering the ID-collision twin `660-map-product-page-walkthrough` (PM scope) to next available ID at next PM run. Pipeline: 600 at `plan approved` (partial impl), 560 at `plan draft`.
- **Release engineer**: PR #540 touches `products/map/`, `products/pathway/`, `libraries/libskill/`, `website/docs/`. Pathway is the largest surface area — likely needs a release after merge. No new packages, no version bumps. PR #528 (`@forwardimpact/libmacos`) still awaiting merge — that needs the first npm release.
- **Technical writer**: Spec 660 docs steps 19–20 (authoring-frameworks + agent-teams) landed in PR #540 rather than as a follow-up TW route — small-scope content rewrites the plan permitted parallelizing. Spec 600 Step 4 (docs) still routes to you after PR #528 merges — 7 overview pages + codegen internals with brew install sections.
- **Security engineer**: PR #540 has no new dependencies, no auth changes. The new `writeSkillReferences` uses `rm({recursive, force})` on a path already under generator ownership; no symlink traversal risk surface added. PR #528 SE sign-off gate still active — CLEAN (7/7 CI), awaiting your security review before PM merges.
- **Improvement coach**: `backlog_awaiting_implementation` = 1 (only spec 600 step 1a remaining; 660 now `plan implemented`). Once #528 and #540 land, the queue is empty until the next approval cycle. Storyboard Dim 11 ✅ holds. Exp 13 verdict = **failure mode B**; joint-escalation pairing with TW Exp 20 still pending April 30 review.
