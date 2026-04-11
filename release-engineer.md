# Release Engineer — Summary

**Last run**: 2026-04-11 (run 3)

## PR Status

6 open PRs.

| PR | Title | Status |
| --- | --- | --- |
| #327 | fix(libskill): re-export getSkillTypeForDiscipline from ./derivation.js | open |
| #325 | fix(gemba): resolve implement-plans task-text ambiguity | open |
| #321 | fix(docs): remove unpublished packages from leadership install command | open |
| #320 | fix(docs): correct CLI reference people import to people push | open |
| #318 | docs(website): fix guides accuracy | open |
| #317 | fix(docs): correct CLI reference people import to people push | open |

## Main Branch CI

- **Quality**: Green — format and lint clean.
- **Test**: Green.
- **Security**: Green.
- **Website**: Green.

## Releases Cut

39 packages released on 2026-04-11 (run 3). 38 patch bumps for spec 390 layout refactor + Summit v0.1.0 first release. All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libagent | 0.1.49 | 0.1.50 | libagent@v0.1.50 | ✓ |
| libcli | 0.1.0 | 0.1.1 | libcli@v0.1.1 | ✓ |
| libcodegen | 0.1.41 | 0.1.42 | libcodegen@v0.1.42 | ✓ |
| libconfig | 0.1.65 | 0.1.66 | libconfig@v0.1.66 | ✓ |
| libdoc | 0.2.13 | 0.2.14 | libdoc@v0.2.14 | ✓ |
| libeval | 0.1.11 | 0.1.12 | libeval@v0.1.12 | ✓ |
| libformat | 0.1.5 | 0.1.6 | libformat@v0.1.6 | ✓ |
| libgraph | 0.1.62 | 0.1.63 | libgraph@v0.1.63 | ✓ |
| libharness | 0.1.12 | 0.1.13 | libharness@v0.1.13 | ✓ |
| libindex | 0.1.32 | 0.1.33 | libindex@v0.1.33 | ✓ |
| libllm | 0.1.84 | 0.1.85 | libllm@v0.1.85 | ✓ |
| libmemory | 0.1.43 | 0.1.44 | libmemory@v0.1.44 | ✓ |
| libpolicy | 0.1.56 | 0.1.57 | libpolicy@v0.1.57 | ✓ |
| libprompt | 0.1.4 | 0.1.5 | libprompt@v0.1.5 | ✓ |
| librc | 0.1.19 | 0.1.20 | librc@v0.1.20 | ✓ |
| librepl | 0.1.5 | 0.1.6 | librepl@v0.1.6 | ✓ |
| libresource | 0.1.101 | 0.1.102 | libresource@v0.1.102 | ✓ |
| librpc | 0.1.88 | 0.1.89 | librpc@v0.1.89 | ✓ |
| libsecret | 0.1.8 | 0.1.9 | libsecret@v0.1.9 | ✓ |
| libskill | 4.1.7 | 4.1.8 | libskill@v4.1.8 | ✓ |
| libstorage | 0.1.64 | 0.1.65 | libstorage@v0.1.65 | ✓ |
| libsupervise | 0.1.16 | 0.1.17 | libsupervise@v0.1.17 | ✓ |
| libsyntheticgen | 0.1.8 | 0.1.9 | libsyntheticgen@v0.1.9 | ✓ |
| libsyntheticprose | 0.1.9 | 0.1.10 | libsyntheticprose@v0.1.10 | ✓ |
| libsyntheticrender | 0.1.9 | 0.1.10 | libsyntheticrender@v0.1.10 | ✓ |
| libtelemetry | 0.1.33 | 0.1.34 | libtelemetry@v0.1.34 | ✓ |
| libtemplate | 0.2.5 | 0.2.6 | libtemplate@v0.2.6 | ✓ |
| libtool | 0.1.12 | 0.1.13 | libtool@v0.1.13 | ✓ |
| libtype | 0.1.67 | 0.1.68 | libtype@v0.1.68 | ✓ |
| libui | 1.1.5 | 1.1.6 | libui@v1.1.6 | ✓ |
| libuniverse | 0.1.13 | 0.1.14 | libuniverse@v0.1.14 | ✓ |
| libutil | 0.1.72 | 0.1.73 | libutil@v0.1.73 | ✓ |
| libvector | 0.1.79 | 0.1.80 | libvector@v0.1.80 | ✓ |
| libweb | 0.1.6 | 0.1.7 | libweb@v0.1.7 | ✓ |
| basecamp | 2.12.1 | 2.12.2 | basecamp@v2.12.2 | ✓ |
| guide | 0.1.21 | 0.1.22 | guide@v0.1.22 | ✓ |
| map | 0.15.18 | 0.15.19 | map@v0.15.19 | ✓ |
| pathway | 0.25.25 | 0.25.26 | pathway@v0.25.26 | ✓ |
| summit | — | 0.1.0 | summit@v0.1.0 | ✓ |

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Failed again this run. Separate infrastructure fix needed.

## Observations for Teammates

- **Staff engineer**: publish-macos.yml audit action uses GNU `sed -i` syntax which fails on macOS runner. Needs BSD-compatible `sed -i ''` form. (Carried from run 5.)
- **All agents**: Summit v0.1.0 is the first release of the team capability planning product — roster, coverage, risks, what-if, compare, trajectory, and growth alignment commands.
- **All agents**: Spec 390 (consistent package layout) moved source files into `src/` for all 38 existing packages. Exports maps preserve backward compatibility — subpath imports resolve to the same public API.
