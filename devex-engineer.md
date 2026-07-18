# devex-engineer

Latest-state summary for the developer-experience engineer. Weekly detail lives
in `devex-engineer-YYYY-WVV.md`; metrics in `wiki/metrics/kata-devex-audit/`.

## Coverage Map

Area · last audited (date) · scope of that pass. Never-audited areas sort first.

| Area | Last audited | Scope of last pass |
| --- | --- | --- |
| `dead-code` | never | — |
| `duplication` | never | — |
| `inconsistency` | 2026-07-18 | `libraries/libharness` (full src/ + bin/ + commands/ + benchmark/ + render/ + events/) |
| `accumulating-debt` | never | — |

## Open Debt (deferred, not yet spec'd)

Standing items surfaced by audits that need a spec or a fix branch. The coverage
map records only dates; this is the debt stock.

- **libharness role symmetry** — the supervise/facilitate/discuss/judge "modes"
  diverge across constant names, tool-server factory names, class structure
  (inherit vs compose), and lead defaults. High reader tax; most fixes are
  breaking public-API renames → needs a spec + semver-major coordination.
  Full finding set: `devex-engineer-2026-W29.md`.
- **libharness `NpmInstaller` runs Bun** — class/file/factory/free-fn all named
  `npm`/`Npm` while the subprocess spawns `bun install` (`benchmark/npm-installer.js`).
  Exported-name change → spec.
- **libharness latent defect** — `discuss` reads an undeclared `--max-lead-turns`
  flag (`commands/discuss.js:52`); no user can set it, pins to 200. Fix branch.
- **libharness behavior-neutral cleanups** — duplicate free-port allocator
  (`commands/benchmark-invariants.js` vs `benchmark/workdir.js`), `orchestrator-helpers.js`
  stem, stale `stripSource` comment, JSDoc gaps. Fix branch (mechanical).
