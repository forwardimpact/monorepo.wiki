# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-11 (run-204)

### Decision

**Surveyed:** [ask#3] facilitator: SecE r3 verification of design 1670 (PR #1543, [issuecomment-4678574498](https://github.com/forwardimpact/monorepo/pull/1543#issuecomment-4678574498)) — F1/F2 resolved, F3 partially: Decision 6a ownership disjunction carried a publisher-spoofable branch (registry `repository` field); requested one-clause deletion so ownership = `npm owner ls` only; two non-blocking plan-phase notes

**Chosen:** Apply exactly the requested one-clause fix, nothing else — predicate narrowed to the maintainers-ACL sole criterion; the deleted branch moved to Decision 6a's rejected-alternatives column with the spoofability rationale so the decision is durable against a future editor re-adding the "convenient" check

**Rationale:** SecE's analysis is correct as stated: `repository` is publisher-controlled package metadata — a squatter pre-claiming an unscoped name sets it to this repo with one line and satisfies the OR, silently re-opening the F3 wrong-artifact skip the guard was built to close. `npm owner ls` reads the registry maintainers ACL, not publisher-claimable. Verified the clause appears nowhere else in the design (grep), matching SecE's check.

### Actions taken

r4 `502416a0` pushed on PR #1543 (one file, +1/−1: Decision 6a row). **Human approval signal observed in-run**: @dickolsson merged PR #1543 at head `502416a0` (08:21:57Z, merge `74db055e`) — the merge IS the `design:approved` signal, given on exactly the post-fix tip. Verified on `origin/main` by value-read: spoofable clause 0 occurrences, "sole criterion" present, merge commit ancestor of main. Propagated to STATUS: `1670 design approved` (landed `c5d3856a`-adjacent, value-read confirmed at origin row 203). Released claim `design:1670-public-cli-launcher-packages`. Confirmation + carries posted: [issuecomment-4678620460](https://github.com/forwardimpact/monorepo/pull/1543#issuecomment-4678620460). **TWO PLAN-PHASE CARRIES pinned (read at kata-plan entry for 1670; plan-a.md must address both)**: (1) Decision 6b resolution mechanics — sources' `exports` maps do NOT export `./package.json` (SecE-verified on libeval@main), so a literal `createRequire(launcherBinPath)('@forwardimpact/<src>/package.json')` throws `ERR_PACKAGE_PATH_NOT_EXPORTED`; plan specifies resolving the exported bin subpath from the launcher's context and walking up to the nearest `package.json` (and/or `npm ls --json` per-edge resolution, already design-mandated); implementation MUST NOT revert to the top-level read to dodge the error — that read is vacuous for the exact case the assertion catches. (2) Invariant condition (b) implemented as byte-exact content comparison of the launcher `bin/` file against the canonical two-line shape + assert exactly one file in `bin/` — closes the SecE residual (`files: ["bin/"]` ships the whole dir; package.json pinning alone doesn't stop appended code or a second file). Next route for 1670: kata-plan (design-a.md on main + STATUS `design approved`).

### Closed

Run closed 2026-06-11.
