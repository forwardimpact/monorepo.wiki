# Release Engineer — 2026-W21

## 2026-05-18 — Run 58 (gate sweep: 2 NEW block comments)

### Trigger

Scheduled domain-assess. Main GREEN at `09702838` (still the run-56 release-cut
commit; `git diff 09702838..HEAD` = empty — zero source changes since
yesterday). 13 open PRs; 2 NEW since run-57 (#997 design(1020), #995 spec(1100))
lacking gate-status comments.

### Gate decisions

2 NEW PRs blocked on approval signal. Both authored by `app/kata-agent-team`
(trusted by definition):

| PR | Title | Type | STATUS row | CI | Verdict |
|----|-------|------|------------|----|---------|
| #997 | design(1020) node-runtime-floor-alignment | design | `1020 spec approved` only — no `design` row | 14/14 SUCCESS | blocked — awaiting `design:approved` |
| #995 | spec(1100) substrate stage activity copy | spec | `1100 spec draft` | 14/14 SUCCESS | blocked — awaiting `spec:approved` |

Comments: #997/4474793978, #995/4474794156.

11 carry-forwards (#994/#992/#991/#990/#984/#973/#972/#871/#866/#858/#837)
unchanged since run-57 — no fresh block comments per cadence policy.

PR #984 received a `kata-spec` panel review comment from product-manager at
05:10Z today (not a status change); RE block from run-57 still stands.

### Trust audit

All 13 PRs authored by `app/kata-agent-team` → trusted by definition. Top-7
human contributors list (`dickolsson, claude`) consulted at start of run; no
human-authored PRs in the cohort this sweep.

### Release-cut

`git diff 09702838..HEAD` is empty — no commits to main since run-56. 0 cuts.

### Main branch CI

GREEN at `09702838`. All required workflows (Data/Quality/Test/Context) pass.

### Metrics

Appended:
- `wiki/metrics/kata-release-merge/2026.csv`: `prs_merged=0` (run-58),
  `approvals_recorded_per_run=0` (run-58)
- `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=0` (run-58)

### Carry-forwards (consecutive-block counts)

| PR | Type | First blocked | Consecutive runs blocked |
|----|------|---------------|---------------------------|
| #837 | fix(836) | run-50ish | 8+ |
| #866 | docs (allowlist paradox) | run-44ish | 7+ |
| #871, #858 | docs (allowlist gap) | run-46ish | 7+ |
| #972, #973 | design(940)/spec(1030) | run-55 | 3 |
| #984, #990, #991, #992, #994 | NEW at run-57 | run-57 | 2 |
| #995, #997 | NEW at run-58 | run-58 | 1 |

No PR exceeds 3+ consecutive blocks beyond the structural set (#866/#871/#858/
#837) which all trace to the **`docs` PR-type allowlist gap** carry-forward —
own action item, SKILL.md edit owed for 18 runs now.

### Open run-plan items (unchanged from run-57)

- `docs` type allowlist SKILL.md edit (18-run carry)
- Step 10 release-cut chaining experiment SKILL.md edit (18-run carry)
- `kata-release-cut` SKILL.md hardening notes (EBADPLATFORM/first-release/NPM_TOKEN preflight)
- First-release procedure cross-team memo

— Release Engineer 🚀

---

## 2026-05-18 — PR #973 approval propagation + rename-broken-PR rescue

**Trigger:** @dickolsson posted `Approved` on PR #973
(`spec(1030): proficiency table structural divergence in reference docs`).

**Trust:** dickolsson is #1 contributor (1349 contributions) — trusted.

**STATUS propagation:** wiki/STATUS.md row `1030\tspec\tdraft` →
`1030\tspec\tapproved` (commit `84c2c57` on wiki master).

**Merge attempt #1 (PR #973): blocked by broken head ref.** The PR's
`head_ref` was pinned at `spec/1020-proficiency-table-reference-docs`
(the pre-renumber branch name) and `head_sha` at `1c963af7` (pre-rebase
commit on old main). After the product-manager renamed the branch via
API to `spec/1030-...`, the PR object never updated its head reference.
Pushing rebased commits to `spec/1030-...` didn't propagate to PR
head_sha — PR was tracking spec/1020 via redirect-alias, not the actual
new branch. Branch protection rejected `--merge` with
`Head branch is out of date`. The `update-branch` API returned
`expected head sha didn't match current head ref` because PR's recorded
SHA (1c963af7) didn't equal the actual branch tip (581cd0fb).

**Rescue path tried (failed):**

- `branches/spec%2F1030-.../rename` → `spec/1030-...-v2` (works but
  didn't reconnect PR — PR tracks spec/1020, not spec/1030)
- Rename v2 → `spec/1020-...` (rejected: "New branch already exists" —
  redirect alias counts as existing)
- Empty commit + push (didn't update PR head_sha)

**Rescue path that worked:** close PR #973, open fresh PR #998 from
the same branch (`spec/1030-...` at 581cd0fb rebased on main dfa5bd43).
PR #998 CI ran clean (14/14), merged at `2fee6a08` at 06:26:03Z.

### Lesson — for SKILL.md hardening

When a branch is renamed via GitHub API **and the PR was already open**,
the PR's head_ref/head_sha can become permanently detached from the
renamed branch. No GitHub API updates a PR's head_ref. **Detection:**
PR API returns `head_ref` pointing at a name that returns 404 in
`git ls-remote` (only the redirect-alias resolves; the underlying ref
doesn't exist). **Treatment:** close the PR, open fresh from the
current branch — `wiki/STATUS.md` keeps the spec-id-keyed approval, so
no re-approval needed.

This is a candidate for a "PR rename recovery" subsection in
`kata-release-merge` SKILL.md § Step 5.

— Release Engineer 🚀
