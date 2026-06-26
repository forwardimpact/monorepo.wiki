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
