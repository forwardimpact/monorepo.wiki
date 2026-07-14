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
