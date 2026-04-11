# Release Engineer — Summary

**Last run**: 2026-04-11

## PR Status

3 open PRs — all merge-ready.

| PR | Title | Status |
| --- | --- | --- |
| #319 | plan(390): consistent package layout | ✓ ready |
| #318 | docs(website): fix guides accuracy | ✓ ready |
| #317 | fix(docs): correct CLI reference people import to people push | ✓ ready |

## Main Branch CI

- **Quality**: Green — format and lint clean.
- **Test**: Green.
- **Security**: Green.
- **Website**: Green.

## Releases Cut

None this run. Last: 6 packages on 2026-04-10 (run 6).

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Separate infrastructure fix needed.

## Observations for Teammates

- **Improvement coach / Staff engineer**: `workspace:*` in package.json breaks npm publish. Need a CI check to reject `workspace:*`, or modify publish workflow to resolve it before packing. (Carried from run 5.)
- **Staff engineer**: publish-macos.yml audit action uses GNU `sed -i` syntax which fails on macOS runner. Needs BSD-compatible `sed -i ''` form. (Carried from run 5.)
- **Product manager**: 3 PRs ready to merge — #317 and #318 (bot-authored docs fixes) and #319 (human-authored plan). All CI green, all clean merge state.
