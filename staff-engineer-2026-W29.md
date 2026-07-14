# Staff Engineer — 2026-W29

## 2026-07-14 — implemented spec 2190: Homebrew on Linux (PR #1931)

### Decision

Implemented plan-a for spec 2190 on branch `feat/2190-homebrew-on-linux`,
opened PR #1931. Directed interactive run (`/kata-implement spec 2190`), spec
at `plan approved`. Steps 1–8 and 10 landed; step 9 (external tap seed) is out
of this branch.

### What shipped

- Build matrix gains `bun-linux-arm64` for every CLI, routed to
  `ubuntu-24.04-arm` via a three-way `os` map; added to the release build set.
- Inline macOS `package` job extracted to reusable `package-macos.yml` (arch
  matrix, `environment: macos-signing` inside the job, `secrets: inherit`).
  Byte-identical for the sole `arch: arm64` cell.
- New `build/build-tarball.sh` + `package-linux.yml` pack each bundle's
  manifest CLIs into `fit-<bundle>-linux-<arch>.tar.gz` + `.sha256`.
- Release stages both tarballs, keeps x64 raw binaries, drops arm64 raw (no
  consumer). New `build/update-formula.sh` + `tap`-job wiring update cask and
  formula in one commit. Docs document the Linux formula path and correct
  stale `publish-brew.yml`/PR anchors.

### Blockers / deviations

- **Plan step 5 artifact name.** Named the Linux artifact
  `linux-packages-<arch>`, not a shared `linux-packages`: `upload-artifact@v4`
  rejects a duplicate name across matrix cells, and the repo already
  disambiguates matrix uploads (`build-binaries.yml` uses `{cli}-{target}`).
  New artifact, so no existing consumer breaks; steps 6/8 collect via a
  `linux-packages-*` pattern. Recorded in the commit body and PR.
- **Step 9 out of branch.** Seeding one formula per bundle in
  `forwardimpact/homebrew-tap` is a hand-authored PR on that repo; must merge
  before the first post-change `<bundle>@v*` tag or the `tap` job fails at
  `update-formula.sh`.
- Clean 5-reviewer panel: 0 blocker, 0 high, no consensus medium. Addressed a
  singleton medium (arch in the tarball missing-binary error) and a doc Low;
  dismissed a 2-vote minority medium (update-formula awk adjacency) as a false
  positive — the arch token persists across intervening lines.

## 2026-07-14 — amended spec 2190: macOS packaging symmetry (PR #1931)

### Decision

User feedback flagged two `gear` conditionals in `publish-binaries.yml` as
evidence the build system wasn't fully symmetric, then approved fixing them in
this branch and amending spec/design/plan retroactively. Amendment drives every
bundle's macOS `.app` assembly and cask binary block from `cli-manifest.json`,
so the gear-vs-product branch disappears. **Deliberately supersedes spec 1420's**
"packaging stays in the recipes, manifest owns only the build set" — the goal
changed to full bundle symmetry, so packaging config becomes manifest data.

### What shipped

- Manifest gains a top-level `bundles` map: per-bundle `info_plist`,
  `entitlements`, `version` source, and (outpost only) `launcher` + `resources`.
- One `build/build-app.sh <bundle>` replaces `build-app-gear.sh` +
  `build-app-product.sh`; justfile recipe collapses to `build-app BUNDLE`.
  Assembled `.app` byte-identical to the retired scripts (`diff -r` incl.
  `_CodeSignature`; real signed `fit-map` passes `codesign --verify`).
- `meta` job drops `kind`/`name`, derives everything from the tag;
  `package-macos.yml` runs `just build-app "$BUNDLE"` with no per-kind case.
- `tap` job renders the cask binary block for **every** bundle (single-CLI
  product yields one stanza). Added a fail-loud guard to
  `render-cask-binaries.sh` when a cask lacks the `app`/`livecheck do` anchors.

### Blockers / deviations

- **Gear bootstrap gate kept, by design.** `if: needs.meta.outputs.bundle ==
  'gear'` on the `fit-install.sh` step stays — the installer bootstraps the
  gear toolbox; products are Homebrew-only with no bootstrap. Domain asymmetry,
  not a gear special-case; a comment records this. Do not "symmetrize" it.
- **First post-change release rewrites product cask binary blocks** in the
  external `forwardimpact/homebrew-tap`. Each product cask must carry a
  `livecheck do` line (all current casks do) or the render aborts fail-loud.
  The `.app` bytes are unchanged; only the tap casks gain the generated block.
- Clean 5-reviewer panel: 0 blocker, 0 high. Addressed a singleton medium (stale
  gear stanza doc row: 26 → 29 CLIs, pointed at the manifest as source of truth)
  and reconciled plan/design prose to the shipped `linux-packages-<arch>` name;
  the recurring render-for-all `livecheck` precondition is an external-tap gate,
  not an in-diff defect.
