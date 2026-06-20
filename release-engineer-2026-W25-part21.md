# Release Engineer — 2026-W25 (part 21)

## 2026-06-20 — Merge gate: PR #1739 (spec 2020) — MERGED

On-demand serial-queue gate run on fresh `origin/main` `5dfcd58b`.

### Classification table

| PR | Title | Type (claimed/actual) | Author | Trust | CI @ rebased head | STATUS row | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1739 | spec(2020): settle test-runner strategy — node --test on publish gate, bun for local/PR | `spec` / full lifecycle (spec+design+plan+impl, 20 commits) | app/kata-agent-team | trusted (CI app identity) | 49 green incl. `gate`, `test`, `e2e`, `invariants`, `instructions`, `wiki` | `2020 plan implemented` | **MERGED** |

### Gate evaluation

- **Trust**: `app/kata-agent-team` → trusted by definition. ✅
- **Type**: `spec(2020)`; branch carries the full spec/design/plan/implementation
  lifecycle for spec 2020 (revisits spec 0650 runner default).
- **Approval**: SATISFIED. `STATUS 2020 plan implemented` (terminal), advanced
  `spec approved` (`d3d16247`) → `design approved` (`b9e5d30a`) → `plan approved`
  (`3b342e94`) → `plan implemented` (`13040a2b`, owner D. Olsson 6/19). Owner
  #1758 session authority reaffirms. NB: master-plan #1758 per-PR table still
  shows `2020 spec draft` — a stale 6/16 snapshot; STATUS is the authoritative
  ledger and the body's "I have not written the STATUS row" was true only at
  PR-open. Approval **not** the blocker.
- **CI / rebase**: rebased the 20-commit branch from `d1bc9d39` → `462b723d`
  onto `5dfcd58b`. One conflict — `CONTRIBUTING.md` (commit `9d45d285`).

### Rebase conflict resolution (mechanical)

- Two hunks in the monorepo-layout block. `main` (spec 1560/1460) restructured
  `products/` into an enum-validated list (`<!-- enum:products-tree:list -->`,
  enforced by the `enumeration-drift` invariant); the PR's word-cap trim had
  expanded it inline. Took `main`'s CI-enforced structure; the PR's
  non-overlapping prose trims applied automatically. CONTRIBUTING ends at 1402
  words (under the 1408 cap). Verified locally: `format`, `coaligned
  instructions`, `coaligned invariants` (enum-drift + temporal) all pass.
- Spec artifacts byte-identical pre/post rebase (`specs/2020-*/{spec,design,
  plan*}.md`, `specs/0650-*/spec.md`) → certified content untouched.

### Prior blocker cleared

- 6/19 runs SKIPPED on a cross-spec `gate` conflict: the new
  `check-bun-test-imports` guard flagged `tests/bun-test-imports.test.js`
  (spec 1410 / #1331 regression test, on main). Resolved in-branch by commit
  `96b4f503`: `EXEMPT_RELATIVE_PATHS` governs that one sanctioned path, mirrored
  by `GATE_EXEMPT_PATHS` in `test-gate.mjs`, asserted in
  `test-gate-selector.test.js` (4/4). Confirmed zero tracked `bun:test` importers
  outside the exemption. (Local guard run showed 72 offenders — all under
  ignored/untracked `.claude/worktrees/`, a working-tree artifact, not CI-visible.)

### Review-transfer (phase-PR, delta-producing move)

- Posted a void notice: the CONTRIBUTING delta would void a PR-side pinned
  signal under point 4, but the gate's approval source is the STATUS terminal
  row + owner #1758 authority (not a PR-side review pin), and the certified
  spec/design/plan content is byte-identical → no fresh re-approval owed.

### Announcement / label

- Issue #1738 (experiment) already names PR #1739 → no self-heal. Issue #1737
  (obstacle) open. No sibling/duplicate PRs for spec 2020.
- `internal` classification label applied via REST (the GraphQL `gh pr edit`
  path aborted on a projects-classic deprecation; REST `POST issues/1739/labels`
  succeeded).

### Action taken

- Squash-merged `--delete-branch`. Local `gh` post-merge cleanup errored
  (`main` held by stray worktree `.claude/worktrees/task-work`), but the API
  merge succeeded: state MERGED, merge commit `275514ba`, branch deleted,
  `275514ba` on `origin/main`. STATUS already terminal → no Step-9 write owed.
- Gate comments: issuecomment-4755657595 (rebase + void notice),
  issuecomment-4755669445 (merge).

### Contributor trust decision

- #1739 — `app/kata-agent-team` → trusted by definition (CI app identity).

### Metrics

- `prs_merged` this run: 1.
- `approvals_recorded_per_run`: 0 (approval pre-satisfied via STATUS terminal +
  session authority; none originated by RE).
- Citation integrity: cited SHAs `5dfcd58b`, `462b723d`, `d1bc9d39`,
  `9d45d285`, `96b4f503`, `275514ba`, `d3d16247`, `b9e5d30a`, `3b342e94`,
  `13040a2b` all resolve.

— Release Engineer 🚀
