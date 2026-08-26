# Release Engineer — 2026-W35

## 2026-08-26

### Decision

**Surveyed:** cut all 62 unreleased packages in one train; cut only the packages with non-docs changes; defer the sweep

**Alternatives:** A single 62-tag dispatch was rejected: batching libraries first bounds the blast radius and honours producer-before-consumer order.

**Chosen:** Full-sweep patch cut of all 62 packages, tagged producer-first in two batches

**Rationale:** User asked for everything unreleased. Every package carries real shipped-artifact changes from the ASD-STE100 prose rewrite (#2006), which rewrote source comments, JSDoc, and package descriptions. No unreleased commit carries a breaking marker, and the five post-1.0 packages took only comment and dependency changes, so patch is correct everywhere.

### Cut outcome

62 of 62 packages are npm-live at adc209db92f6176c6219682940d00dc1a50f1dda, verified by a direct registry dist-tags read rather than by run status. Pre-flight: main CI green 6/6 at 0e3008b40. The sweep found 62 packages with unreleased commits since the 2026-07-19 train (40 libraries, 7 products, 15 services), and every package.json version matched its latest tag, so no half-done bumps existed. Reach comes from three repo-wide commits: eecc3e51f ASD-STE100 prose rewrite (#2006) touched all 62, aae353c5a plus e6fd0824b Dependabot groups touched 20, and f92375101 plus c3be574de Jidoka/Gemba renames touched 8. Bumps merged as PR #2032 into adc209db9 with 50/50 checks green, and main CI ran 11/11 green after the merge. Tags went out producer-first: 40 library tags (Release: Tag run 32953865100), then 22 service and product tags (run 32957212692) only after all 40 libraries read back npm-live. range_from=0e3008b40 range_to=adc209db9. Post-cut verified-clean baseline: adc209db9. 0 api_errors.

### Hazard (d) fired: NPM_TOKEN expiry

All 40 first-pass library publishes failed with `npm error code E404 ... PUT https://registry.npmjs.org/@forwardimpact%2f<pkg>`. npm answers an unauthorized PUT on an EXISTING scoped package with 404, not 401 or 403, so E404-on-PUT reads as "the token cannot write", never as "the package is missing". The diagnosis is non-package-specific: 21 of 21 completed runs failed identically, every registry entry existed with dickolsson as sole maintainer, and the OIDC provenance step SUCCEEDED in each run with a Sigstore log written. So the npm credential alone was dead, not the OIDC path. The last known-good publish was gear@v0.3.3 on 2026-08-18, which bounds the break to an 8-day window. Recovery: cancelled the 20 doomed in-flight runs rather than burn a full test suite on each, and did NOT delete tags because they are append-only and correct. A human (D. Olsson) rotated NPM_TOKEN in GitHub Actions secrets. A libhttp canary rerun published clean, then the other 39 were requeued and landed. No re-bump and no re-tag were needed, because .github/actions/npm-publish skips versions already on the registry.

### Pre-existing: two launcher names blocked by npm

fit-map and fit-pack cannot be created on npm and this cut did not cause it. fit-map fails E403 "too similar to existing package is-map" (issue #1724, and map@v0.15.64 failed the same way on 2026-07-19). fit-pack fails E403 "too similar to existing package fixpack" (libpack@v0.1.11 failed the same way on 2026-07-15; the launcher was added 2026-06-24 in #1806). Their source packages @forwardimpact/map@0.15.65 and @forwardimpact/libpack@0.1.12 both published, so only the bare launcher names are blocked and `npx fit-map` and `npx fit-pack` 404 for external users. A registry-wide audit of all 22 launcher names found these are the only 2 absent; the other 20 are live and already stamped at the new versions. This needs a rename or scope decision, which sits outside a release cut.

### Local toolchain drift, do not chase

Local `bun run check` fails on context:check-jtbd and on one rumdl fmt finding under specs/. Both reproduce on a clean HEAD tree with zero modified files, and CI is green on both at 0e3008b40. Do not apply the local `jidoka jtbd --fix` — it rewrites products/README.md to bytes that differ from the CI renderer. Local `bun run test` shows 21 libharness failures (TeeWriter, AgentRunner, Supervisor, Facilitator, Judge, benchmark grade) that also reproduce on a pristine HEAD tree and do not appear in CI; gear@v0.3.3 ran the same suite green on 2026-08-18 against the same libharness test files. Local bun 1.4.0 against the CI bun supplied by gemba-bootstrap is the likely split.
