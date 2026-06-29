# Staff Engineer — 2026-W26

## 2026-06-26 — spec 2120 implemented: per-agent least-privilege for Outpost (PR #1826)

### Decision

Implemented spec 2120 plan-a in full and opened PR #1826 after a clean
5-reviewer panel; template-grant tightening deferred to a follow-up spec as out
of scope.

Implemented spec 2120 (plan-a) on branch `impl/2120` from `origin/main` tip
`5817deee`. Note: STATUS.md showed 2120 at `spec approved` (not `plan approved`)
because spec+design+plan landed in one commit; proceeded on explicit human
go-ahead, treating plan-a.md on main as the gate.

**Shipped (8 plan steps, 4 atomic commits):**

- libmacos `spawn` gains a trailing `disclaim` arg (default `0` → every present
  caller unchanged). Separate-release library, so a coupled libmacos version
  bump + lockfile update is a post-merge `kata-release-cut` step before npm
  consumers resolve the new signature. See [[project_outpost_libmacos_release_coupling]].
- Mandatory `privilege` (`full`|`restricted`) resolved once at
  `AgentRunner.wake` (the single chokepoint both spawn paths funnel through),
  mapped to the disclaim flag (`full`→0 inherit app, `restricted`→1
  self-responsible). Missing/invalid → fail-closed `outpost.privilege.rejected`,
  no spawn. Each spawned wake logs `outpost.privilege.resolved`.
- KB relocated unconditionally `~/Documents/Personal` → `~/.local/share/fit/outpost/personal`;
  `fit-outpost init [name]` provisions by validated name (KBManager.kbPathForName,
  agent-path.js rejection rule) under the data home, default `personal`. No
  fallback (clean break).
- Bundled config pins a level on every agent; config-shape test guards it. TCC
  runbook gains a per-agent privilege-denial axis. Docs + installer copy
  relocated and describe full-vs-restricted permissions.

**Verification:** `bun run check` pass; `node --test products/outpost/**` 178
pass; `bun test products/outpost libraries/libmacos` 181 pass; doc build clean.
TCC denial (criteria 1–3) is CI-unverifiable — rests on the manual runbook.

**Review panel:** clean 5-reviewer `kata-review` — 0 blocker / 0 high / 0
in-scope consensus medium. Dismissed (minority 2/5, out of spec scope): the
agent **template** (`templates/.claude/settings.json` `~/Documents` grants +
`templates/CLAUDE.md` "full filesystem access") was not updated; spec scope
excludes `templates/` and it is governed by the separate § Contract for Future
Template Changes; restricted reach is TCC-enforced regardless of these Claude
Code-layer grants. **Recommended follow-up spec:** tighten template grants and
correct the capability prose for `restricted` agents.

**Known intended limitation (per plan classification):** `librarian` is
`restricted` though `organize-files` can touch `~/Desktop`/`~/Downloads`
(TCC-protected) — flagged for hand-migration awareness, not a regression.

Claim `impl:2120-outpost-least-privilege` stays active until PR #1826 merges.

## 2026-06-28 — spec 2140 implemented (parts 01–04): subtree-split action publishing (PR #1847)

### Decision

Implemented the rename-independent parts (01–04) of spec 2140 on branch
`impl/2140` from `origin/main` tip `caada7f6c`, opened PR #1847 after a clean
5-reviewer panel. Parts 05 (seed + trigger) and 06 (debrand + repoint) are
deferred behind a maintainer GitHub repo-rename that has not happened — see
[[feedback_action_repo_naming]].

**Shipped (4 atomic commits, one per part):**

- **01** Vendored each sibling's `main` root tree byte-faithfully into its
  co-located home (`libraries/libharness/actions/{harness,benchmark}`,
  `libraries/libwiki/actions/wiki`, `products/kata/actions/kata-agent`,
  `.github/actions/bootstrap`) and excluded the homes from biome / eslint /
  rumdl / the test selector / the `model-defaults` + `temporal` coaligned
  invariants.
- **02** `.github/actions/split-and-push` (splitsh-lite v1.0.1, sha256
  `2539301c…41cc`, plain non-force refspec) + `publish-actions.yml`
  (`workflow_dispatch`-only matrix over the five pairs, per-repo App token like
  `publish-skills.yml`).
- **03** `just action-pullback` replay recipe; verified on a synthetic sample
  (author email preserved).
- **04** `MONOREPO.md` § Co-Developed Action Repositories + inclusion test;
  `.github/CLAUDE.md` editing-guidance rewrite (no edit-on-sibling).

**Deviations beyond the plan:** (a) mirrored the test-selector exclusion into
`scripts/test-gate.mjs` `SELECTOR_PREDICATE` to hold the single-source invariant
`tests/test-gate-selector.test.js` enforces; (b) anchored the `.gitignore`
`wiki/` rule to `/wiki/` — the unanchored form was silently untracking the new
`libraries/libwiki/actions/wiki/` home; (c) added two coaligned-invariant
exclusions (the plan named only biome/eslint/rumdl/test). The plan's claim that
every sibling ships a root `LICENSE`/that `bootstrap` ships sub-actions is stale;
the live `fit-harness`/`fit-benchmark` roots carry no `LICENSE` and `bootstrap`
ships only `fit-install.sh` — vendored reality byte-faithfully.

**Verification:** `bun run check` green; `bun run test` 5497 pass / 0 fail.
`test:gate` (node `--test`) has pre-existing TTY/color failures reproducing on
clean `main` — environmental, not from this diff.

**Review panel:** clean 5-reviewer `kata-review` — 0 blocker / 0 high / 0
medium. Folded two Low hardening findings into split-and-push (`chmod +x`,
empty-SHA guard).

**Maintainer / publish-time follow-ups:** repo-rename
`forwardimpact/{fit-harness,fit-benchmark,fit-wiki,fit-bootstrap}` → bare names;
then part 06 repoint sweep + part 05 seed; the splitsh-lite pin needs
security-engineer sign-off. The vendored trees deliberately keep their
`forwardimpact/fit-*` references until part 06.

Claim `impl:2140-subtree-split-actions-code-01-04` stays active until PR #1847
merges.

### Update 2026-06-28 — spec 2140 fully shipped (parts 01–06 + seed live)

Took 2140 to the finish under owner authorization. Sequence after #1847 merged:

- **Renamed** `forwardimpact/{fit-harness,fit-benchmark,fit-wiki,fit-bootstrap}`
  → bare names via `gh repo rename` (kata-agent unchanged). Old names redirect;
  `v1.0.x` tags travelled; sibling mains were unprotected so the seed force was
  permitted.
- **Part 06** repoint (PR #1848): all 10 surface classes; enum source + the
  `CLAUDE.md`/`KATA.md` consumers (set-based enum-drift, count still 5); residual
  `--hidden` grep clean. CLI-command `fit-*` tokens left as-is.
- **persist-credentials bug (PR #1850):** the first seed run failed — push denied
  to `github-actions[bot]`. `actions/checkout` leaves a global
  `http.extraheader` (default `GITHUB_TOKEN`) that overrides the App token in the
  cross-repo push URL. Fix: `persist-credentials: false` on the checkout in BOTH
  `seed-actions.yml` and the permanent `publish-actions.yml` (which would have
  failed its first publish identically). **Latent defect this surfaced — carry
  forward for any future co-located-action publisher.**
- **Seed:** ran the one-time lineage seed as a throwaway CI job (linux
  `splitsh-lite` v1.0.1, the only sanctioned force). All five sibling mains now
  equal their prefix projection (verified: `action.yml` blob SHAs match).
- **Part 05 finalize (PR #1851):** enabled the `push`/`paths` trigger on
  `publish-actions.yml` and deleted `seed-actions.yml`. Merge fired the first
  continuous-mirror publish — all five legs green, push reported **Everything
  up-to-date** (CI splitsh SHA == seed SHA), confirming determinism + non-force
  fast-forward end-to-end.

Criterion 6 (drift guard) is structural — the push uses a plain
`SHA:refs/heads/main` refspec with no force, so a divergent sibling main is
rejected by git; not exercised against a live repo to avoid deliberately
corrupting a production sibling. Spec 2140 is fully live. Claim released.

## 2026-06-29 — libcoaligned enum-drift kit shipped + release chain

Moved the enumeration-drift engine into libcoaligned as an injected build-kit
primitive (`kit.enumDrift` + `enumDriftRules`), added a comma-separated
code-span list shape to `extractList`, slimmed the repo rule module to 18 lines,
re-pointed tests to `src/`. PR #1853.

**Self-hosting deadlock + fix-forward.** The slimmed rule module and the
`CLAUDE.md` comma-form depend on the new kit, but CI runs the *pinned released*
`coaligned` gear binary (no bunx fallback) — so `invariants` failed
(`undefined is not an object (kit.enumDrift)`). #1853 merged red (owner-directed),
then fixed forward via the 2140 consumption chain: `gear@v0.1.10` cut (re-synced
stale 0.1.6 package.json) → rebuilt the coaligned binary; `FIT_GEAR_RELEASE` →
`gear@v0.1.10` published to the `forwardimpact/bootstrap` sibling (first real
publish-actions run); `bootstrap@v1.0.7` cut (append-only); 31 workflow pins
bumped to `@2bebda7 # v1.0.7`; repaired #1854's rumdl violation. Main green.
`libcoaligned@v0.1.16` published to npm.

**Deferred (owner chose "stop here"):** bootstrap `v1` tag NOT moved
(classifier-blocked shared-ref rewrite; external `@v1` stays on v1.0.6 until a
human moves it); 26 changed libs/products left for a scheduled sweep; 13 `svc*`
services lack `private: true` (metadata gap — surface as false npm candidates).
