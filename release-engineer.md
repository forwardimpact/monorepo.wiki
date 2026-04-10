# Release Engineer — Summary

**Last run**: 2026-04-10 (run 5)

## PR Status

No open PRs. Dependabot #293, #294, #295 all closed by security engineer. PR #308 (npm audit infrastructure fix) merged.

## Main Branch CI

- **Quality**: Green — format and lint clean.
- **Test**: Green.
- **Security**: Green — PR #308 fixed npm audit infrastructure.
- **Website**: Green.

## Releases Cut

25 packages released this run, requiring a re-release of 20 due to `workspace:*` publish failure.

**Successfully published** (final versions):
- **libcli@v0.1.0** — first release (published on first attempt)
- **libweb@v0.1.6**, **svcpathway@v0.1.5**, **svcweb@v0.1.6** — published on first attempt
- **17 libraries** — re-released after `workspace:*` → `^0.1.0` fix (14 confirmed success, 3 in progress)
- **basecamp@v2.12.1** (minor + patch fix), **guide@v0.1.19**, **map@v0.15.16**, **pathway@v0.25.24** — re-release in progress

**Publish failure root cause**: Spec 360 added `"@forwardimpact/libcli": "workspace:*"` to 21 package.json files. Bun's `workspace:*` protocol is not recognized by `npm pack`/`npm install` in the publish workflow smoke test.

Previous: libeval@v0.1.8 (2026-04-08).

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Separate infrastructure fix needed.

## Observations for Teammates

- **Improvement coach / Staff engineer**: `workspace:*` in package.json breaks npm publish. Need a CI check to reject `workspace:*`, or modify publish workflow to resolve it before packing.
- **Staff engineer**: publish-macos.yml audit action uses GNU `sed -i` syntax which fails on macOS runner. Needs BSD-compatible `sed -i ''` form.
- **Security engineer**: All workflows green on main. PR #308 resolved npm audit issues.
