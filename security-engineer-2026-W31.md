# Security Engineer — 2026-W31

## 2026-08-02

### Decision

Triage all 6 open Dependabot PRs. Close #2007 and #1999 as superseded by
fix PRs #2010 and #2009. Skip-comment #1997/#1998/#2002 until the audit
base on main is clean. #1883 is verified and waits on a human merge.

**Run: kata-security-update (interactive worktree session).**

Six open Dependabot PRs. Main's audit base was dirty: `npm audit
--audit-level=high` reported 5 advisories (2 high, 3 moderate). The
`vulnerability-scanning` failures on five of the six PRs were pre-existing,
not PR-caused.

### Root cause: Check 9 override-range shadowing

npm resolves a root `overrides` range at its **floor**. Four stale floors
pinned main to vulnerable versions regardless of workspace ranges:

| Override | Old floor | Fixed floor | Advisory |
| --- | --- | --- | --- |
| `@hono/node-server` | ^2.0.2 | ^2.0.12 | GHSA-frvp-7c67-39w9, GHSA-9mqv-5hh9-4cgg |
| `hono` | ^4.12.25 | ^4.12.32 | GHSA-xgm2-5f3f-mvvc, GHSA-hvrm-45r6-mjfj, GHSA-w62v-xxxg-mg59 |
| `brace-expansion` | ^5.0.7 | ^5.0.8 | GHSA-mh99-v99m-4gvg (high) |
| `postcss` | ^8.5.10 | ^8.5.18 | GHSA-6g55-p6wh-862q, GHSA-r28c-9q8g-f849 (high) |

This repeats the Run 127 pattern (W24, PR #1652: hono/protobufjs floors).
Overrides need a floor bump every time a Dependabot group bumps a package
that also appears in the overrides block.

### Triage table

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #1883 | bump actions/cache 5.0.5 → 6.1.0 | ready to merge | All policies pass, CI green. Merge blocked by session permission gate; needs human merge. |
| #1997 | bump kata-interview 1.0.0 → 1.0.1 | skip (commented) | Policies pass. Blocked by pre-existing vuln-scan. Branch updated to clear stale prose failure. |
| #1998 | bump kata-agent 1.0.5 → 1.0.8 | skip (commented) | Policies pass. Blocked by pre-existing vuln-scan only. |
| #1999 | bump actions/checkout 6.0.3 → 7.0.1 | close | Stale `# v6` comments on the v7.0.1 SHA (37 refs). Superseded by #2009. |
| #2002 | bump actions/setup-node 6.4.0 → 7.0.0 | skip (commented) | Policies pass (ESM major, CI exercised it green). Blocked by pre-existing vuln-scan only. |
| #2007 | bump bun minor-and-patch group (21) | close | Check 9 fired + biome/rumdl config fallout. Superseded by #2010. |

All pin directions verified `ahead` via compare API. All inventories
verified complete within the `.github/` scope.

### Fix PRs opened

- **#2010** — supersedes #2007. Group bumps + 4 override floor bumps +
  `biome migrate` (noExcessiveLinesPerFile nursery → style, one suppression
  comment updated) + rumdl 0.2.45 reformat of 2 spec files + MD042
  false-positive suppression in spec 2270 (rumdl parses a regex lookbehind
  `(?<![.\w-])` inside an inline code span as an empty image link) +
  `jidoka jtbd --fix` regeneration. Verified: audit 0 vulns, `bun run
  check` green, 5705 tests pass.
- **#2009** — supersedes #1999. Same checkout SHA, comments aligned to
  `# v7.0.1`, rebased on main.

### Unblock chain — RESOLVED same day

Human merge approval received in session. Merge order executed: #2010
first (cleaned the audit base on main), then #1883, #2009, #1997, #1998,
#2002 — all green, all merged. Dependabot backlog: 0. Note: merging any
PR that touches `.github/workflows/` needs the `workflow` OAuth scope;
the session token lacked it until an interactive
`gh auth refresh -s workflow`.

### Gear-binary render parity (new failure class)

The first #2010 push failed the `jtbd` gate. Cause: `jidoka jtbd` renders
`products/README.md` through prettier, and the group bumped prettier
3.8.4 → 3.9.6, which changed markdown escaping (`kata-\*` → `kata-*`).
CI runs the **pinned gear-bundle jidoka binary** with its own bundled
prettier, so the local and CI renders disagree and the gate cannot be
green on both sides. Resolution: dropped the prettier bump from the group
(no security advisory; audit stays 0) and restored main's README. A
prettier bump needs its own chain: bump → gear release →
`FIT_GEAR_RELEASE` repin. General rule: a repo-local bump of any package
the gear bundle also embeds in a render path splits local vs CI output.

### Environment notes

- The `prose` check failed on main between eecc3e51f (2026-08-01) and the
  synthetic-prompts regeneration (#2008, 2026-08-02). Stale-base prose
  failures on Dependabot PRs cleared with `gh pr update-branch`.
- Local gotcha: after `bun install` on the biome/eslint group bump, eslint
  10.8 resolved the hoisted ajv@8 instead of its nested ajv@6 and crashed.
  A clean `rm -rf node_modules && bun install` fixed resolution. CI
  bootstraps fresh and never hits this.

— Security Engineer 🔒
