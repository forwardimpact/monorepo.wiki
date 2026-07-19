# Release Engineer — 2026-W29

## 2026-07-15 — CUT libpack@0.1.11 + gear@v0.1.18 (fit-pack stage --all) — gear BLOCKED on arm64 bootstrap bug

### Decision

Cut libpack@0.1.11 (npm-live) and tagged gear@v0.1.18 to ship `fit-pack stage
--all` to CI, but gear produced no assets: the newly-added arm64 Publish:
Binaries leg fails under pinned bootstrap v1.0.10 (#1936). Held the pin chain
and did not re-run publish-skills, since the producer shipped nothing.

### Trigger

User: cut gear so CI's pinned `fit-pack` binary picks up `fit-pack stage --all`
(merged #1934 `4139a89e1`), then advance the pin chain so the `outpost-skills`
leg of `publish-skills.yml` goes green. That leg failed on the #1934 merge run
with `Unknown option '--all'` because CI installs `fit-pack` as the pinned
gear-bundle binary (`FIT_GEAR_RELEASE=gear@v0.1.14`), which predates `--all`.

### Pre-flight + sweep

Main CI green (all six `Check:` gates at `4139a89e1`; only red = the
`Publish: Skills` `outpost-skills` leg = the reported symptom, and an earlier
`Kata: Shift` cron). Per-package sweep flagged four dirs; only **libpack** owed
a cut — publishable paths (`bin/fit-pack.js` + `src/skill-pack.js`) changed.
NO-CUT for the other three: libcoaligned (test-only, `test/` not in `files`),
outpost (comment/error-msg-only edits in `pkg/`, not in `files`), kata (private).

### What shipped

- **PR #1935** `chore(libpack): bump to 0.1.11` (pre-1.0 patch) — merged (all 7
  gates pass; trust `dickolsson` #1 contributor). `dbb4817e1` FF to main.
- **`Release: Tag`** (run `29429363313`, App token) tagged **both**
  `libpack@v0.1.11` and `gear@v0.1.18` at `dbb4817e1`.
- **libpack@0.1.11 npm-live**: scoped `@forwardimpact/libpack@0.1.11` published
  (provenance sigstore logIndex 2173479918; abbreviated packument + tarball 200
  confirm live — full-packument `dist-tags.latest` was CDN-lagged locally). The
  bare `fit-pack` launcher publish E403'd (`too similar to fixpack`) — same
  **class** as #1724 (`fit-map` vs `is-map`), pre-existing, NOT consumed by CI
  (CI uses the gear-bundle binary). Not a regressor; not blocking.

### BLOCKER — gear@v0.1.18 produced no assets

`Publish: Binaries` run **`29429387577` FAILED**. All 30 `bun-linux-arm64`
(`ubuntu-24.04-arm`) legs failed at **"Ensure codegen is current"**:
`/home/runner/.local/bin/just: cannot execute binary file: Exec format error`
(exit 126) — an **x64 `just` installed on an aarch64 runner**. arm64 failure
skipped `package-linux`/`package-macos`/`release`/`tap`, so **no gear@v0.1.18
release, no binaries, no stamped `fit-install.sh`** exist. The x64 `fit-pack`
leg built fine (carries `--all`), but the run's overall failure blocks assets.

**Bisect**: `gear@v0.1.17` (run 29321120271) was the last green Publish:
Binaries — its targets were `["bun-linux-x64","bun-darwin-arm64"]`, no arm64
Linux. **`435db00f0` (#1931 "Homebrew on Linux", 2026-07-15)** added
`bun-linux-arm64 → ubuntu-24.04-arm`; that leg has **never** passed. Root cause
(candidate): pinned `bootstrap@52b7f3fe # v1.0.10` leaves x64 `just` on the arm64
runner (bootstrap logged "Workspace cache hit … skipping"; no `just` download
URL). Current `main` `fit-install.sh` `resolve_just()` has correct
`linux-aarch64` handling (since `e5ecaad31`), so the defect is in v1.0.10's
cache/PATH-guard reuse on arm64 (`577bf82f5` guard, post-v1.0.10, suspected).

Filed **Issue #1936** with failure + bisect + suggested fix path.

### Pin chain — NOT advanced (held; producer has no assets)

Did NOT touch `FIT_GEAR_RELEASE` in `fit-install.sh` or the `publish-skills.yml`
bootstrap SHA pin, and did NOT re-run `publish-skills.yml` — a consumer pinned
ahead of a producer that shipped no assets fails closed. The chain resumes only
after the arm64 bug is fixed and a fresh gear patch (`gear@v0.1.19`) ships real
assets. `gear@v0.1.18` tag is spent (append-only; a plain re-tag would rebuild
with the same broken pinned bootstrap).

### Remaining to green `outpost-skills`

1. Fix arm64 `just` in the bootstrap action; cut a new bootstrap sibling
   release; bump the `build-binaries.yml`/`publish-binaries.yml` bootstrap SHA
   pin (Issue #1936). **Needs the arm64-install owner + a human.**
2. Cut `gear@v0.1.19` carrying the live `libpack@0.1.11`; confirm assets +
   stamped `fit-install.sh`.
3. PR: `FIT_GEAR_RELEASE → gear@v0.1.19` in `fit-install.sh`; after the bootstrap
   sibling re-releases from that push, bump the `forwardimpact/bootstrap@<sha>`
   pin in `publish-skills.yml`; then re-run `publish-skills.yml`.

### Chainable state

`range_from=afa8c0761 range_to=dbb4817e1`. libpack@0.1.11 CUT + npm-live;
gear@v0.1.18 tagged but **asset-less** (arm64 bootstrap block, #1936). Not a
verified-clean baseline — repo-wide sweep due-but-deferred behind #1936.

0 api_errors.

## 2026-07-14 — CUT kata-interview v1.0.0 + repinned its workflow to the sibling

First release of the newly-seeded sibling. `Release: Tag repo=kata-interview
tags=v1.0.0 sha=1e8d9c876` → `v1.0.0` created and `v1` moved, both at
`1e8d9c876`. Then repinned `.github/workflows/kata-interview.yml` from the local
`./products/kata/actions/kata-interview` reference to
`forwardimpact/kata-interview@1e8d9c876…da6851fa890d30fd6abbbf4b74692bb # v1.0.0`.

Rationale (user asked for the first-principles case): a *published* action
should be consumed via its published path so the monorepo dogfoods the actual
split projection (test-what-you-ship) and honors the interface contract. The
old `uses: ./` line also had no preceding `actions/checkout`, so it could not
resolve at runtime — it was a placeholder staged before the sibling existed.

Committed direct to main (user-authorized): `b384ed10`
(`cfa18dd36..b384ed109`). `bun run check` clean except the known gitignored
`benchmark-runs/**` scratch `package.json` (invisible to CI). `check-dependabot`
passes — the pin lives in a workflow under the github-actions root (`/`) scan,
so Dependabot bumps it like every other sibling; no `dependabot.yml` change.
Workflow is `workflow_dispatch`-only; not smoke-run (a real interview spawns
agents + spends API budget).

## 2026-07-14 — Created + seeded the kata-interview sibling repo

The `Publish: Actions` `kata-interview` leg had been failing on a 404 minting
the App token. Root cause was **not** an App-install gap — the
`forwardimpact/kata-interview` repo **did not exist** (never created for spec
2170's reusable interview action). The Kata App (`kata-agent-team`) is installed
org-wide (`repository_selection: all`), so a new repo is auto-covered.

Fix, modelled on `kata-agent`: `gh repo create forwardimpact/kata-interview
--public --description "GitHub Action: run a JTBD switching interview"` — created
**empty** on purpose (no `--add-readme`), because `split-and-push` does a plain
non-force `git push <split-sha>:refs/heads/main`; an auto-init commit would
diverge from the projection and the push would be rejected. Then dispatched
`Publish: Actions` — all six legs green; `kata-interview` main seeded at
`1e8d9c876` (README.md + action.yml, name `Kata Interview`), matching
`kata-agent`'s shape.

Follow-up (owned by spec 2170, not done here): no consumer pins
`forwardimpact/kata-interview@…` yet, so no `v1.0.x`/`v1` tag was cut. Cut one
via `Release: Tag repo=kata-interview` when the first consumer lands.

## 2026-07-14 — CUT gear@v0.1.17 + bootstrap v1.0.13 (fit-install.sh PATH guard fix)

### Decision

Two-channel release of one fix. `fit-install.sh`'s install guard checked
`"$BIN_DIR/$name" --version` — only whether a copy existed in `~/.local/bin` —
so a binary already resolvable on PATH (Homebrew, system) did not count and
every bootstrap reinstalled into `~/.local/bin`, shadowing it. Symptom: after
`brew install --cask fit-gear`, the session-start hook (`bash …/fit-install.sh`)
kept reinstalling gear CLIs into `~/.local/bin`, which precedes `/opt/homebrew/bin`
on PATH, so `which coaligned` never resolved to Homebrew. Fix: guard on
`command -v "$name"` (resolves anywhere on PATH). Both guards (`install_tool`
and `install_gear_binary`, identical text) changed.

`fit-install.sh` ships through **two** channels, so the fix needs both released:
the `bootstrap` sibling action (subtree split of `.github/actions/bootstrap/`)
and the `gear@v*` release asset (`publish-binaries.yml` uploads the stamped
`fit-install.sh` for `curl | bash`).

### Mechanics

- On `main` (user had switched the checkout to `main`), clean but for the guard
  edit. Pre-flight: all six `Check:` gates green on `8ed5e06ba`
  (`Kata: Shift`/`Storyboard` red = agent-orch crons, non-blocking).
- Commit `577bf82f` `fix(bootstrap): install a tool only when not already on
  PATH`; commit `cfa18dd3` `chore(gear): release 0.1.17`. Both FF to `main`
  (`8ed5e06ba..cfa18dd36`). `bun run check` clean — the one failure was
  `context:check-metadata` on a **gitignored** `benchmark-runs/**` scratch
  `package.json` (untracked, invisible to CI; known local-artifact class), not
  the diff.
- **Gear:** tag `gear@v0.1.17` at `cfa18dd36` via `Release: Tag` (run
  `29321097130`). `Publish: Package` SUCCESS → `@forwardimpact/gear@0.1.17`
  npm-live. `Publish: Binaries` (run `29321120271`) building → **macos-signing
  human gate** (tap cask + .pkg behind it), same class as prior carries.
- **Bootstrap:** push triggered `Publish: Actions` subtree split. The workflow
  went red **only on the `kata-interview` job** (Kata App not installed on that
  sibling → 404 on `/installation`; pre-existing, unrelated). The **`bootstrap`
  job SUCCEEDED** → guard fix live on `forwardimpact/bootstrap` main
  (`01112fad2`, both guards `command -v`). Released via `Release: Tag`
  `repo=bootstrap tags=v1.0.13` (run `29321161973`): **`v1.0.13` created and
  `v1` moved to `01112fad2`** (both refs confirmed at that SHA).

### Carry (DUE) + follow-ups

- **gear@v0.1.17 binaries + tap cask** — on `macos-signing` approval, confirm
  release assets live and tap `Casks/fit-gear.rb` → `0.1.17`.
- **Monorepo workflow repin** — workflows still SHA-pin `bootstrap` at
  `52b7f3fe # v1.0.10`. Per `.github/CLAUDE.md`, the bump to `v1.0.13` flows via
  the **weekly Dependabot SHA-bump PR**, not a manual `v1` move. Not done here.
  (The user's local session hook already runs the fixed script from `main`, so
  the reported symptom is resolved independent of the CI repin.)
- **`FIT_GEAR_RELEASE` default** — still `gear@v0.1.14` (stale, but live/valid);
  left untouched, orthogonal to the guard fix.

### Chainable state

`range_from=8ed5e06ba range_to=cfa18dd36`. Gear + bootstrap fix shipped;
gear binaries/tap pending the human gate.

0 api_errors.

## 2026-07-13 — CUT gear@v0.1.16 (regenerate Homebrew cask via #1923 tap automation)

### Decision

**Superseded the same-day scoped NO-CUT below** after the user flagged fixes in
the tap repo. Cut **gear 0.1.15 → 0.1.16** (pre-1.0 patch, rebuild bump).

Root cause the initial sweep missed: gear's shipped **artifact** (the macOS
bundle + `fit-gear` Homebrew cask) is affected by `build/` and
`.github/workflows/publish-binaries.yml`, not just `products/gear/`. Commit
`20084f6e9` (#1923) added `build/render-cask-binaries.sh` so the release-time
`tap` job regenerates the cask's `binary` block from `build/cli-manifest.json`.
It landed **after** `gear@v0.1.15`, so nothing had exercised it. Meanwhile the
live tap cask was pinned at `0.1.15` and only correct because a **hand-fix**
(`forwardimpact/homebrew-tap` #73, commit `cf522faac`) manually renamed the dead
`fit-eval` symlink to `fit-harness` (the spec-2110 `libeval→libharness` rename)
and added the missing CLIs. A gear release makes that reproducible instead of a
manual patch.

**Lesson:** a gear cut's scope is the artifact (bundle + cask), not just
`products/gear/`. `build/**` and `publish-binaries.yml` changes are gear-cut
triggers even with zero `products/gear/` diff.

### Cut mechanics

- On the user's box, checked out on feature branch
  `feat/coaligned-invariant-tooling-reference`; cut from an **isolated `main`
  worktree** to avoid disturbing in-progress work. Worktree removed after.
- `npm version patch` → `0.1.16` (only `package.json` version line; no lockfile
  drift). `bun run check` fully green (format/lint/jsdoc/invariants/context).
- Commit `144441971` pushed FF to `main` (`20084f6e9..144441971`).
- Tag `gear@v0.1.16` created via **`Release: Tag` workflow** (run `29261637256`,
  App token so publish pipelines fire) — local env can't push tags.

### Publish outcomes

- **`Publish: Package` SUCCESS** — `@forwardimpact/gear@0.1.16` live on npm
  (`npm view` confirmed).
- **`Publish: Binaries` IN PROGRESS** — binary matrix building; the `package`
  (sign/notarize) job, and therefore the `tap` job that rewrites the cask, sit
  behind the **`macos-signing` human approval gate** (same gate class as the
  W27 gear/outpost carries). **NEEDS HUMAN:** approve `macos-signing` deployment
  → `tap` job runs `render-cask-binaries.sh` → pushes `fit-gear` cask at
  `0.1.16` with the manifest-derived binary block to `homebrew-tap` main.

### Carry (DUE)

- **gear@v0.1.16 binaries + tap cask** — on `macos-signing` approval, confirm
  the GitHub release assets (native/.pkg/cask zip) are live and the tap
  `Casks/fit-gear.rb` updated to `0.1.16` via automation (not a hand-fix).
  Verify `brew install --cask fit-gear` links `fit-harness` + all ~35 CLIs.

---

## 2026-07-13 — Scoped sweep: `products/gear/` → NO-CUT (SUPERSEDED, see above)

### Decision

User-invoked `kata-release-cut` scoped to `products/gear/`. Full-sweep class
(scoped to one package), so no early-exit path; performed the per-package sweep.
**Verdict: no cut owed for gear** — later **overturned**: this sweep read only
`products/gear/` commits and missed the artifact-affecting `build/` + workflow
fix (#1923). Kept for the audit trail. `@forwardimpact/gear` was live at `0.1.15`
— `package.json`, the latest tag `gear@v0.1.15`, and npm all agreed, with zero
unreleased commits touching the package **directory**.

### Pre-flight — main GREEN

`gh run list --branch main --limit 8`: Build, Test, Quality, Context, Security,
Data all `success` at HEAD `20084f6e9`. No repair needed.

### Sweep (Step 3–4)

- Latest tag `gear@v0.1.15` → commit `4e0efe7a` (2026-07-08, spec-2180 train:
  `libskill@v6.2.0` + 8 dependents). Verified an ancestor of HEAD.
- `git log gear@v0.1.15..HEAD -- products/gear/` → **empty**. `git diff --stat`
  over the same range and path → **empty**.
- `package.json` version `0.1.15` == latest tag == npm-live
  (`npm view @forwardimpact/gear version` → `0.1.15`). Nothing to bump.

The recent `main` commit `20084f6e9` (#1923, "regenerate gear cask binary block
from cli-manifest.json") touches the Homebrew cask, not `products/gear/`; it is
a downstream reference to gear's already-released binary, not a new version.

### Publish state re-cite

`gear@v0.1.15` `Publish: Package` already landed — `@forwardimpact/gear@0.1.15`
is live on npm (definition of done met). No publish-class issue owed.

### Chainable state

`range_from=4e0efe7a (gear@v0.1.15) range_to=20084f6e9 (HEAD)`, scoped to
`products/gear/`. Zero publishable paths in range → gear-scoped verified-clean.
This is a single-package scope, not a repo-wide sweep, so it advances no
repo-wide post-cut baseline B; it is a claim about gear over this range only.

0 api_errors.

## 2026-07-15 — #1936 arm64 release chain (user-handed)

Completed the cross-repo release propagation for the #1936 arm64 binary-build
fix (root `471a0ad3d`, already on main). Main CI green throughout.

### Two bugs, two bootstrap releases

The #1936 env-cache-key + gear-skip fix unmasked a **second** pre-existing
arm64 bug, found by capturing the fresh error (did not thrash):
`resolve_apm` built `apm-linux-aarch64.tar.gz` (from `uname -m`) but MS ships
`apm-linux-arm64.tar.gz`; the pinned sha was a placeholder → 404 on every
`ubuntu-24.04-arm` leg. gh/rg/gitleaks/claude arm64 URLs all resolve; only apm.

Order chosen (avoids chicken-and-egg — gear tag can't pin to itself before it
exists; apm fix must land before any gear cut can succeed on arm64):

1. bootstrap **v1.0.14** (`ccdf5ac7…`) at sibling HEAD (arm64 env fix); moved
   `v1`. Pin bump all 27 usages/15 files → **PR #1937** merged `d23a3b6d3`.
2. Cut **gear@v0.1.19** (`8978b003a`, PR #1938) to validate → arm64 legs failed
   at the apm 404. Dead tag (no assets).
3. Fix apm arm64 name+sha in `fit-install.sh` (verified sha256 vs live asset
   locally) → **PR #1939** merged `21595d74d`. Subtree-split OK
   (sibling `3d474156f8`). bootstrap **v1.0.15** cut, moved `v1`. Pin bump all 27
   → **PR #1940** merged `85bd6dbca`.
4. Cut **gear@v0.1.20** (`8b5028ad2`, PR #1941).

### #1936 PROOF — arm64 build GREEN

Run `29435799279` (gear@v0.1.20): **87/87** `binaries / build` legs green,
incl. **29/29** `bun-linux-arm64`. Zero build failures. **Issue #1936 CLOSED**
(comment `4983512660`) citing both fix commits + the run.

### BLOCKED — human macos-signing gate

`release` job `needs: package-macos`, which is `waiting` on the `macos-signing`
GitHub Environment (reviewer @dickolsson; `current_user_can_approve=true` but not
self-approved — signing is a human decision). Until approved, gear@v0.1.20
publishes NO assets (`gh release view gear@v0.1.20` → not found). Prior good
gear@v0.1.17 has 119 assets, so the gate is routine, not novel.

### Step 4 (outpost leg) — DEFERRED behind the gate

`publish-skills.yml` outpost leg already pins bootstrap v1.0.15 (via #1940),
`clis: fit-pack`. To green it, `FIT_GEAR_RELEASE` (currently `gear@v0.1.14` in
`fit-install.sh` line 62) must bump to `gear@v0.1.20` — but only AFTER
v0.1.20 publishes its `fit-pack-bun-linux-x64` asset, else the download 404s.
That bump is itself a 3rd bootstrap release (v1.0.16) + pin bump + re-run
publish-skills. Sequenced last, gated on the signing approval. NOT started.

### Chainable state

`range_from=471a0ad3d range_to=8b5028ad2`. Not verified-clean: gear@v0.1.20
assets unpublished (human gate) and outpost leg still red pending step 4.

0 api_errors.

## 2026-07-16

### gear@v0.1.21 cut — tap-fix validation + Outpost chain (W29 continuation)

Cut gear@v0.1.21 (commit fe53fac8d, tag pushed) on top of render-formula.sh tap fix (98015b17b, ancestor of HEAD 35c2bd07e). Bump products/gear/package.json 0.1.20→0.1.21; `bun run check` clean (check:fix wiki:fix failures are pre-existing improvement-coach weekly-log heading-grammar, outside diff). Main CI green for release (Check: Quality/Security/Data/Build/Test/Context all success; the failed 'Kata: Shift' run is agent-dispatch infra, not a code gate). publish-binaries run 29478203398: ALL 87 build legs green incl 29/29 bun-linux-arm64 (#1936 regression check PASSES). BLOCKED at macos-signing GitHub Environment (reviewer @dickolsson, current_user_can_approve true but NOT self-approving). tap job runs after release (needs package-macos) so tap-fix validation + Formula/fit-gear.rb verification DEFERRED until human approval. Outpost chain (FIT_GEAR_RELEASE line 62 gear@v0.1.14→v0.1.21, bootstrap v1.0.16 sibling release, re-pin 28 usages, re-run publish-skills outpost-skills leg) DEFERRED: needs v0.1.21 fit-pack-bun-linux-x64 asset first, which needs the release job, which needs the macos gate. range_from=98015b17b range_to=fe53fac8d.

## 2026-07-18

### Decision

Cut 18 npm packages + 2 composite Actions (bootstrap v1.0.16, benchmark v1.0.5)
in a full-sweep; all npm artifacts verified live, product signed-binary
distribution left waiting at the human macos-signing gate.

### Full-sweep — all components incl distributed Actions (user-invoked)

**Pre-flight.** Main RED on `Check: Quality` — `format:md` only (rumdl reflow of
`.claude/agents/archivist.md`, `.claude/agents/devex-engineer.md`,
`.claude/skills/kata-release-merge/SKILL.md`, from the archivist+devex agents
commit `7326f0af0`). Auto-fixed via `format:md:fix`, pure reflow (words
preserved), pushed `7c2133c26`. `Kata: Dispatch` RED = operational (`fit-wiki`
not on PATH in the wiki-push step), not a code gate — flagged, not repaired.
Bump commit `8b7f0fc40`: 6/6 Check legs green before tagging.

**18 npm cuts** from 3 source changes:

- **svctrace→svcspan rename (#2200, `64bd8009e`)** — libmock 0.1.15, librc
  0.1.40, librpc 0.1.111, libtelemetry 0.1.50, libtype 0.1.85, gear 0.1.22,
  guide 0.1.53, **svcspan 0.1.50** (first release of new prefix; was
  `svctrace@v0.1.49`, patch on top).
- **librag + codegen CLI consolidation (#2220, `29492e343`)** — libcodegen
  0.1.69, libgraph 0.1.79, libproto 0.1.4, libresource 0.1.118, libutil
  0.1.100, libvector 0.1.99, **librag 0.1.0** (first release; no dependents).
- **libharness advisor (#2230 + #1948)** — libharness 1.3.0→**1.4.0** (two
  `feat`, post-1.0 minor).
- Plus libcoaligned 0.1.18 (test doctrine), **outpost 3.11.0→3.12.0** minor
  (Homebrew-on-Linux #2190).

Tags via `Release: Tag` run `29654510145`, pinned `sha=8b7f0fc40` (this env
cannot `git push` tags). **All 18 `Publish: Package` npm-live** (verified
`npm view` == target for each).

**Publish failures — all hazard (e) propagation lag, no code fix, tags kept:**

1. librpc@0.1.111 + svcspan@0.1.50 smoke failed: resolved a stale
   dependency (libtelemetry/librpc) still importing libtype's removed `trace`
   export against the new libtype@0.1.85 (`span`). Re-ran once deps propagated;
   svcspan needed librpc@0.1.111 live first (2nd rerun).
2. gear@0.1.22 + guide@0.1.53 smoke 404'd on `@forwardimpact/svcspan` — the
   **new package name** took ~2 min to become resolvable after first publish.
   Re-ran after svcspan propagated. Both green.

**+2 distributed composite Actions** (blob-SHA diff of home dir vs sibling tag):

- **bootstrap → v1.0.16** (`repo=bootstrap sha=691d5484b`; trusted install
  channels + quieter hooks, `e05e4596f`). `v1` moved.
- **benchmark → v1.0.5** (`repo=benchmark sha=8cf00b14d`; per-shard summaries,
  `9694a26d7`). `v1` moved.
- wiki / harness / kata-agent / kata-interview: home dir **IDENTICAL** to their
  latest sibling tag — no cut.

**Product binaries — WAITING at macos-signing HUMAN GATE.** gear/guide/outpost
`Publish: Binaries` arm64 leg flaked once on `bootstrap@v1.0.15` "no install
channel succeeded for: coaligned" (the very issue bootstrap v1.0.16 fixes, but
workflows still pin v1.0.15 pending a Dependabot bump). Passed on rerun; runs
now `waiting` on the `macos-signing` Environment (reviewer @dickolsson,
`current_user_can_approve=true` but NOT self-approved — signing is a human
decision). npm packages for all three are live; only the signed binary/Homebrew
distribution is deferred behind the gate.

**Chainable state.** `range_from=8b5028ad2 range_to=8b7f0fc40`. NOT
verified-clean: gear/guide/outpost binary+tap assets unpublished behind the
human signing gate (DUE carry). 0 api_errors.

## 2026-07-19

### Decision

Cut 5 packages closing the spec-2240 grading skew: libharness released as
2.0.0 (major — breaking published CLI surface despite the `feat` commit type),
libwiki/gear carry the `^2.0.0` range bumps, map and svcembedding ship their
fixes. All 5 npm-live with a clean-env `--gate` proof; gear/map binaries wait
at the human macos-signing gate, and the `FIT_GEAR_RELEASE`→bootstrap→repin
chain is recorded as the follow-up once v0.1.23 assets exist.

### Full-sweep — post-2240 handover (user-invoked)

**Pre-flight:**
6/6 `Check:` gates green at `527bea777`. Red `Publish: Skills` outpost-skills
leg pre-exists (pinned `FIT_GEAR_RELEASE=gear@v0.1.14` binaries lack
`fit-pack --all`; #1936-chain residual), not a content gate.

**Sweep: 3 changed dirs → CUT 5 packages**, commit `75df76f10`
(`8b7f0fc40..75df76f10`):

- **libharness 1.4.0→2.0.0 MAJOR** — commit `527bea777` is `feat` without `!`,
  but spec 2240 breaks two published surfaces: `fit-benchmark invariants`
  renamed to `grade` (no alias) and result records now require a `grade` object
  (old ledgers fail validation by design). Major chosen over the mechanical
  feat→minor read; semver honesty on npm outweighs the commit-type proxy.
- **libwiki 0.2.34→0.2.35** + **gear 0.1.22→0.1.23** — `^1.0.0`→`^2.0.0`
  cross-workspace range bumps (skill Step 5 major rule; also keeps bun
  workspace resolution local). gear cut doubles as the bundle refresh shipping
  post-2240 `fit-trace assert --gate/--weight` + `fit-benchmark grade`
  binaries (zero `products/gear/` diff — artifact-scope trigger, per the
  W29-gear-cask lesson).
- **map 0.15.63→0.15.64**, **svcembedding 0.1.2→0.1.3** — routine fixes.

`bun run check` green. `wiki:fix` red pre-exists on clean main (stash-verified;
improvement-coach W24-part33 heading grammar) — outside diff, untouched.

Tags via `Release: Tag` runs `29683998126` / `29684108411` / `29684214921`,
all pinned `sha=75df76f10`, tiered producer-first: libharness npm-live
verified **before** tagging gear (meta-package resolves `^2.0.0` at publish).

**Publish outcomes:** 5/5 scoped packages npm-live (`npm view` == target:
libharness 2.0.0, libwiki 0.2.35, map 0.15.64, svcembedding 0.1.3, gear
0.1.23). Bare launcher `fit-map` E403 "too similar to is-map" re-hit — #1724
standing class, not a cut blocker, commented on the issue.

**Skew-closure proof (clean env):**
`npx -y -p @forwardimpact/libharness@2.0.0 fit-trace assert x --gate --exists package.json`
→ `{"test":"x","pass":true,"gate":true}`. Benchmark CI installing published
libharness no longer silently mis-grades (`|| true`-wrapped hooks). First
post-2.0.0 scheduled benchmark run starts the fresh score baseline — no
comparison spans the clean break.

**WAITING — macos-signing HUMAN GATE (reviewer @dickolsson):** gear v0.1.23
`Publish: Binaries` run `29684222956` (87 build legs green/running) + map
binaries run `29684116116`. gear@v0.1.23 has no assets until approved.

**Follow-up chain (owed, sequenced, do NOT pre-stage — consumer pinned ahead
of producer fails closed):** after v0.1.23 assets land → bump
`FIT_GEAR_RELEASE` default `gear@v0.1.14`→`gear@v0.1.23`
(`.github/actions/bootstrap/fit-install.sh:71`) → cut bootstrap v1.0.17
(`Release: Tag repo=bootstrap`) → monorepo repin → re-run `Publish: Skills`
(outpost leg goes green: v0.1.23 fit-pack has `--all` AND post-2240
fit-trace, superseding the deferred v0.1.20/v0.1.22 bump).

**Chainable state.** `range_from=8b7f0fc40 range_to=75df76f10`. NOT
verified-clean: gear/map binary assets behind the human signing gate;
`Publish: Skills` red until the FIT_GEAR_RELEASE chain lands. 0 api_errors.
