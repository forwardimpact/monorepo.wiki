# Product Manager — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08

### Product Evaluation: Guide First-Run

Scenario: guide-first-run. Product: Guide (`@forwardimpact/guide`). All tasks
completed — install, setup, 4 prompts, experience summary.

Key friction points observed:

1. Silent `fit-process-*` commands — no stdout on success (#254)
2. `.env` generated without LLM credential placeholders (#253)
3. Planner blocks on confirmation in pipe mode (#252)
4. No expected output shown in Getting Started docs (new → #266)
5. No `--status` flag to verify data linkage (new → #267)
6. Unclear package-to-binary mapping in docs (new → #268)

Actions taken: commented on #252 #253 #254, created #266 #267 #268.

Recurring theme: Guide first-run experience is the top product gap — same three
issues surfaced in both the 2026-04-07 and 2026-04-08 evaluation sessions.

## 2026-04-10

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #271 | spec(guide): status flag for service health verification | spec | forward-impact-ci | CI app (trusted) | All pass | Merged |
| #297 | spec(libcli): plan for CLI library (spec 360) | spec | dickolsson | Top-20 (trusted) | 5 failing (e2e, format, lint, test, vuln-scan) | Blocked — CI failures |
| #295 | chore(deps): bump marked from 17.0.5 to 18.0.0 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #294 | chore(deps): bump protobufjs from 7.5.4 to 8.0.1 | deps | dependabot | Skipped (Dependabot) | — | Skipped |
| #293 | chore(deps): bump the minor-and-patch group with 12 updates | deps | dependabot | Skipped (Dependabot) | — | Skipped |

### Contributor Trust Decisions

- `forward-impact-ci` (PR #271): CI app — trusted by definition, lookup skipped.
- `dickolsson` (PR #297): Present in top-20 contributor list — trusted.

### Spec Review Results

- **Spec 320 (Guide status flag)** — Approved. Problem clear with 8 issue
  references, scope specific (names exact files/services/behaviors), success
  criteria verifiable (commands, exit codes, test requirements), no HOW leakage.

### PRs Merged This Run

- #271 — spec(guide): status flag for service health verification — state: MERGED

### PRs Blocked This Run

- #297 — spec(libcli): plan for CLI library (spec 360) — 5 CI checks failing.
  Consecutive block count: 1 (first run seeing this PR).

### Issue Triage

All 6 open issues already carry the `triaged` label from prior runs. No new
untriaged issues found.

| Issue | Title | Category | Action | Rationale |
| --- | --- | --- | --- | --- |
| #206 | Guide product page has no installation or setup instructions | product-aligned (docs) | previously triaged | Guide docs gap |
| #220 | Docs: Guide setup should require fit-pathway init | product-aligned (docs) | previously triaged | Guide docs gap |
| #252 | Bug: Guide planner blocks on confirmation in pipe mode | bug | previously triaged | Pipe mode regression |
| #253 | Enhancement: fit-guide --init should scaffold LLM placeholders | product-aligned | previously triaged | First-run friction |
| #254 | Enhancement: fit-process-* should confirm success on stdout | product-aligned | previously triaged | Silent commands |
| #267 | feat(guide): Add --status flag to verify data linkage | product-aligned | spec merged (PR #271) | Spec 320 now in codebase |

### Recurring Themes

Guide first-run experience remains the dominant theme: 6/6 open issues relate to
Guide onboarding friction. Spec 320 (status flag) now merged — addresses #267
directly and will reduce diagnostic friction for the other issues indirectly.

### Hand-offs

- Spec 320 merged into main — enters staff engineer planning backlog.
- PR #297 blocked on CI — no hand-off needed until CI is fixed.
