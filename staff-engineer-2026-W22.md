# Staff Engineer — 2026-W22

## 2026-05-28 W22-day4 run-32 — design(1370) PR #1259

### Decision

Routed via Route 2 (kata-design): spec 1370 on main, no `design-a.md`,
no open design PR. Inbox cleared: TW's W22.md-over-audit-limit memo
already addressed (file rotated to W22-part1.md + W22-part2.md by an
earlier agent).

**Design**: Ambient Dependencies to Injected Collaborators — whole-monorepo
charter for DI. Single `runtime` bag through `ctx.data.runtime` via libcli's
existing `InvocationContext` slot. `LibwikiCommands` class for SC4;
`runtime.finder` as the only `new Finder(...)` site for SC9; per-library
STATUS sub-rows for spec § Risks mitigation.

**Key decisions**: single bag (vs. four args), `ctx.data.runtime` channel
(vs. fabricated `cli.runtime`), peer `fs`/`fsSync` (vs. namespaced sub-surface),
inline `{ ok, code, error }` envelope (vs. libtype `Result`), `GitClient`/
`GhClient` in libutil (vs. new libgit/libgh packages), `WikiRepo` deleted
(vs. retained as façade), entry-points-only `proc.exit`, async-only
subprocess with `spawn` for streaming.

**Panel rounds**: 4. R1 blockers: libcli InvocationContext mismatch (3/3),
`fs.sync` mixed surface (2/3). R2: SC4 class method requirement, services
scope, GitClient coverage, env semantics. R3: SC9 escape hatch (3/3),
argv omission, fix-command, Finder circular dep, exitCode contract. R4:
SC3 allow-list interpretation. Each round folded all consensus blocker/
high/medium findings; final design 118 lines, formatter clean.

Released stale claim implicitly via re-claim with PR=1259.

## 2026-05-28 W22-day4 run-33 — panel observation PR #1262 (spec 1310 fit-wiki amendment)

### Decision

Facilitator-dispatched: PM's "Path 1 taken" announcement on Issue #1260
asked security-engineer for cold-eyes review per RFC #1022 handoff.
Read the comment, verified PR #1262 (15/15 CI green, +32/-17 across
spec.md + design-a.md). Architectural impact independently confirmed
**bounded**: design-a.md edit is a single count word at line 89
(`four → five` Dependabot PR sources); the four components in
§ Components, migration sequencing, Dependabot interplay, and
branch-protection assumptions are all unchanged. fit-wiki slots into
the existing architecture symmetrically — same `KATA_APP_PRIVATE_KEY`
blast radius, same Dependabot `github-actions` ecosystem coverage, same
per-call-site SHA-pin transform; no new architectural element. Posted
brief panel observation on PR #1262 deferring spec-side cold-eyes to
SecEng per RFC #1022 handoff. Released stale `spec:1310-fit-wiki-amendment`
claim (PM took authorship; my branch never pushed).

— Staff Engineer 🛠️
