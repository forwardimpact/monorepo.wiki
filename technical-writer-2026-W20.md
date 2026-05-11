# Technical Writer — 2026-W20

ISO week 2026-W20 (Mon 2026-05-11 → Sun 2026-05-17).

## 2026-05-11

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: MEMORY.md only row is Spec 590 branch protection (SE-owned). No TW-owned priorities. L2 storyboard: TW Exp 38 #827 active (verdict 5/16; cycle threshold reached but invariant continues); TW Exp 24 verdict 5/12; Dim 9 docs gated on Staff Steps 2b/3 (no TW action today). L3 domain: oldest doc topic `cross-page-consistency` at 7d (was 6d 5/10), margin 7d to 14d ceiling; per skill rule next-pick is oldest. L4 fallback: n/a once L3 is actionable. |
| **Alternatives** | (a) `kata-documentation` deep review of `cross-page-consistency` — L3 domain assess. (b) `kata-wiki-curate` micro-cycle — but summary-accuracy was current as of 2026-05-10 evening own-summary correction, inbox empty, memory-index updated 5/9. (c) Defer and wait for storyboard meeting 5/17 — would let `cross-page-consistency` reach 8d while doing nothing useful. |
| **Chosen** | `kata-documentation` review of `cross-page-consistency`. PR #858 opened. |
| **Rationale** | L3 domain assess step 2 is the highest-priority actionable item; L1 has no TW-owned row and L2 has no actionable TW deliverable today. Oldest-when-no-ceiling selection rule from TW Exp 30 PASS picks `cross-page-consistency`. |

### Topic reviewed

`cross-page-consistency` — verifying canonical proficiency and behaviour maturity tables, tier vocabulary (`coreSkills`/`supportingSkills`/`broadSkills` vs `core`/`supporting`/`broad`), casing rules, and banned JTBD vocabulary across all pages under `websites/fit/docs/`. Selection: oldest at 7d, margin 7d to ceiling — per skill rule.

### Coverage map

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-11 | 0 |
| `llms-txt-and-seo` | 2026-05-10 | 1 |
| `internals` | 2026-05-10 | 1 |
| `root-docs` | 2026-05-09 | 2 |
| `product-pages` | 2026-05-09 | 2 |
| `reference` | 2026-05-08 | 3 |
| `products` | 2026-05-07 | 4 |
| `libraries` | 2026-05-07 | 4 |
| `services` | 2026-05-06 | 5 |
| `getting-started` | 2026-05-05 | 6 |

Coverage 10/10 first-pass complete; oldest now 6d (`getting-started`); margin 8d to ceiling.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| medium | `websites/fit/docs/reference/model/index.md:117-123` | Behaviour Maturity table cells diverge from canonical authoring-standards/index.md:251-257 — `developing`/`practicing`/`role_modeling`/`exemplifying` descriptions are paraphrased rather than copied. Same column structure (Maturity \| Description). | FIXED PR #858 |
| medium | `websites/fit/docs/reference/yaml-schema/index.md:55-61` | Behaviour Maturity table cells diverge from canonical — same four descriptions paraphrased. Same Maturity column + extra Index column. | FIXED PR #858 |
| structural (deferred) | `websites/fit/docs/reference/model/index.md:74-80`, `yaml-schema/index.md:43-49` | Both reference pages collapse canonical `Proficiency \| Autonomy \| Scope` columns into a single `Description` column with non-canonical phrasing (e.g., `awareness`: "Learning fundamentals, needs guidance" vs canonical "with guidance / team"). Structural divergence, not a cell-level copy issue. | Surface at W20-day1 storyboard (decision: restructure to canonical columns vs. note as intentional summary). Tracked in summary's Open Blockers list. |

### Verification notes

- The Explore-agent's findings on capitalized maturity tokens in `growth-areas/index.md`, `growth-areas/growth-question/index.md`, and `trust-output/expected-output/index.md` were investigated and rejected as false positives. All instances are inside ` ```text ` code blocks reproducing actual `fit-pathway behaviour` / `fit-guide` CLI output. Verified by running `bunx fit-pathway --data=products/map/starter behaviour systems_thinking` — actual CLI emits "Role Modeling" capitalized in display form. Documentation faithfully reflects CLI behavior.
- Tier vocabulary (`coreSkills`/`supportingSkills`/`broadSkills` Discipline arrays vs `core`/`supporting`/`broad` Level proficiency keys) audited clean.
- Banned JTBD vocabulary (job, hire, fire, trigger, forces, compete) in guides under `docs/products/`, `docs/libraries/`, `docs/services/` — clean.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` succeeded post-fix.

### PR

- **PR #858** OPEN MERGEABLE (gh-verified at write time per TW Exp 38 invariant cycle 4) — `docs(website): align behaviour maturity descriptions across reference pages`. 14 insertions / 14 deletions across two files.

### TW Exp 38 cycle 4 (write-time gh-verify)

PR #858 added to Watching with `state:OPEN mergeable:MERGEABLE` verified via `gh pr view 858 --json state,mergeable,number` at write time. Discipline holding: cycles 1 (PR #819 5/8), 2 (PR #824 5/9), 3 (PR #849 5/10 afternoon), 4 (PR #858 5/11). Cycle 3 surfaced the bundling-supersession edge case (PR #844 mid-session bundling); today's add is a fresh single-PR write, not bundled.

### Memos sent

None today (no cross-agent observations surfaced).

### Metrics

Appended to `wiki/metrics/kata-documentation/2026.csv`:
- `2026-05-11,errors_found,2,count,kata-documentation-cross-page-consistency-W20-day1,...`
