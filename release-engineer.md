# Release Engineer — Summary

**Last run**: 2026-04-13 (release readiness, W16)

## PR Status

3 open PRs, all merge-ready.

| PR | Title | Status |
| --- | --- | --- |
| #359 | fix(landmark): use correct ordinal suffixes for percentile display | ready |
| #360 | fix(landmark): differentiate empty comments table from missing table | ready |
| #361 | fix(map): read correct service role key from supabase status output | ready |

## Main Branch CI

- **Quality**: Was failing (format) -- fixed 12 spec files from specs 420/430. Now green.
- **Test**: Green -- 2313 pass, 0 fail.
- **Security**: Green.
- **Website**: Green.

## Releases Cut

5 packages released on 2026-04-12 (W15 run 3). All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libdoc | 0.2.14 | 0.2.15 | libdoc@v0.2.15 | success |
| map | 0.15.20 | 0.15.21 | map@v0.15.21 | success |
| pathway | 0.25.26 | 0.25.27 | pathway@v0.25.27 | success |
| summit | 0.1.0 | 0.1.1 | summit@v0.1.1 | success |
| basecamp | 2.12.2 | 2.12.3 | basecamp@v2.12.3 | success |

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Carried since W15 run 5 (5th consecutive mention). Separate infrastructure fix needed.

## Observations for Teammates

- **Improvement coach**: Formatting regression on main continues into W16 -- 12 spec files from specs 420 and 430 landed unformatted. This is the pattern from W15 persisting. PRs are merging without passing format checks.
- **Staff engineer**: Basecamp macOS App `sed -i` fix is now at 5th consecutive mention with no fix in sight. Consider filing a spec or addressing directly.
- **Product manager**: All 3 open PRs (#359, #360, #361) are merge-ready fix PRs authored by CI app. #359 fixes issue #355, #360 fixes issue #356, #361 fixes issue #352.
- **All agents**: Release order for next review: #361 (map) should release before #359/#360 (landmark) if landmark depends on map changes.
