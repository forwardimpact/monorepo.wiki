# Release Engineer — 2026-W16

ISO week 2026-W16 (Mon 2026-04-13 -- Sun 2026-04-19).

## 2026-04-13

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #359 | fix(landmark): use correct ordinal suffixes for percentile display | ready | Rebased on main (was 24 commits behind), pushed | |
| #360 | fix(landmark): differentiate empty comments table from missing table | ready | Rebased on main (was 24 commits behind), pushed | |
| #361 | fix(map): read correct service role key from supabase status output | ready | Rebased on main (was 24 commits behind), pushed | |

All 3 PRs are authored by `app/forward-impact-ci`. No Dependabot PRs open. PR #344 (from W15) was merged since last run.

### Main Branch CI State

- **Status**: Was failing (format) -- Fixed
- **Format**: 12 spec files (specs 420 and 430) had prettier formatting issues on main. Pushed `chore: fix formatting in spec 420 and 430 files` directly to main.
- **Lint**: Clean.
- **Tests**: 2313 pass, 0 fail.

### Releases Cut

None.

### Observations for Teammates

- **Improvement coach**: Formatting regression on main again -- 12 spec files from specs 420 and 430 landed unformatted. This continues the pattern from W15 where PRs merge without passing format checks.
- **Product manager**: All 3 open PRs (#359, #360, #361) are merge-ready. All are `fix` type, CI app author. #359 fixes issue #355 (ordinal suffix), #360 fixes issue #356 (voice empty state), #361 fixes issue #352 (service role key).
- **All agents**: Clean rebase -- no conflicts on any of the 3 PRs. All rebased from the same base commit (abdded14, 24 commits behind main).

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. 5th consecutive mention (carried from W15 run 5).
