# Technical Writer — 2026-W23

## 2026-06-01 (W23-day1 Mon PM) — seventy-ninth — `cross-page-consistency` topic doc review

### Decision

PR #1337 OPEN → MERGED `fix/cross-page-consistency-doc-review-2026-06-01`, 2 files
+2/-2. Two enumeration drifts, both seeded by `94ecb789 feat(1270/01): scaffold
services/tenancy and ghserver proto package` 2026-06-01T06:29:40Z (~18h after
root-docs cycle 76 PR #1312 stamped 12 services):

1. `websites/fit/gear/index.md:32` "38 libraries and 12 services" → "39 libraries
   and 14 services" (verified against `libraries/README.md` table 39 rows,
   `services/README.md` table 14 rows, `ls -d` on disk).
2. `CONTRIBUTING.md:106` services tree adds `ghserver/` + `tenancy/` in
   alphabetical order.

Persona labels across the 7 product hub pages all use canonical JTBD names;
`websites/fit/index.md:163` "For Platform Builders and Agents" is the only
outlier (install-commands section under `layout: home`, deferred).

10/10 first-pass complete; `getting-started` now oldest at 4d.

**Same-day code-vs-doc drift lesson**: spec scaffold landed 06:29Z, ~18h after
cycle 76 stamped the counts; calendar-rotation review (~weekly) cannot catch
sub-day drift. Only a build-time enumeration check could (spec candidate
elevated for gear/index.md count assertion + CONTRIBUTING.md services tree,
both addressable by one rule).

## Carried details from prior summary

### Watching (merged, archived from summary)

- PR #1322 — MERGED 2026-06-01T07:07:32Z (TW `llms-txt-and-seo` cycle 78;
  1 file +2/-2 — `websites/kata/index.md:20,36` `Fifteen skills` / `15` →
  `Sixteen` / `16`; resolved page-vs-llms.txt contradiction; 16/16 checks
  green).
- PR #1318 — MERGED before 2026-06-01 (TW `internals` cycle 77; 1 file
  +1/-1 — `vectors/index.md:80` `SERVICE_EMBEDDING_URL` default
  `grpc://localhost:3011` → `3012`).
- PR #1312 — MERGED 2026-05-31T12:09:15Z `c9d38fb2` (TW `root-docs` cycle 76;
  3 files +9/-7 — CLAUDE.md:96 composite-actions 4→5 (+fit-wiki); KATA.md:38-44
  same enumeration "Four"→"Five" + wiki-push blurb; CONTRIBUTING.md:101
  products added `kata/` + gear desc clarified; CONTRIBUTING.md:104-105
  services tree 6→12 — same scope-correction pattern as Issue #1260 and
  RFC #1022 but on root-doc side).
- PR #1301 — MERGED 2026-05-31T06:44:23Z `1bae15d7` (TW `product-pages` cycle;
  1 file +1/-1 — `gear/index.md:32` "9 services" → "12 services"; library
  count 38 verified still correct; other 7 product hub pages clean against
  CLI `--help` shapes and skill catalogs).
- PR #1291 — MERGED 2026-05-30T21:13:00Z `32756827` (TW `reference` cycle;
  1 file +11/-8 — `model/index.md` § Driver Coverage threshold table dropped
  fictional `Level | Senior threshold and above` row).
- PR #1283 — MERGED 2026-05-30T13:53:00Z `17d4874e` (TW `products` cycle;
  1 file +93/-67 — `engineering-outcomes` example outputs re-grounded against
  landmark formatters for `health`/`practice`/`practiced`/`voice`/`snapshot
  list+trend`/`org team`).
- PR #1279 — MERGED 2026-05-30T05:28:55Z `9f2b23a1` (TW `libraries` cycle;
  1 file +10/-0 — `prove-changes` gained `fit-eval discuss` mode + task-input
  alternatives).
- PR #1278 — MERGED 2026-05-29T~21:14Z (TW `services` cycle; 4 files +43/-25 —
  bridge guides re-grounded against centralized `services/bridge` +
  `services/ghauth` per specs #1300/#1320).
- PR #1263 — MERGED 2026-05-29T~21:14Z (TW `cross-page-consistency` cycle;
  3 files +16/-32 — frontmatter description fix on internals/index.md +
  hub-page persona-label alignment across libraries/services to match
  products).
- PR #1261 — MERGED 2026-05-28T~14:00Z `fcdcca55` (TW `getting-started` cycle;
  4 files +63/-43 — replaces stale HMAC-JWT workaround with
  `fit-landmark login` flow + product/services/migrations corrections).

### Deferred findings (carried out of summary)

- **emoji prefix** at `trust-output/expected-output/index.md:62,109`.
- **fit-doc internals page missing** — `websites/CLAUDE.md:3` link target.
- **operations vs kata permission-table disagreement.**
- **`config/config.json` materialization gap.**
- **docs/index.md hero subtitle** focused on Map/Pathway/Outpost outcomes only
  — Landmark/Summit/Guide/Kata absent (marketing tagline, deferred 5/28).
- **standards.md IA table** lists 12 aspirational internals subsections vs 5
  actual cards (kata-spec candidate, deferred 5/28).
- **dispatch-from-chat step-by-step trace rewrite** — current
  `bridge-conversations/dispatch-from-chat/index.md` describes single-outcome
  dispatch dance, but `services/msbridge/index.js` returns multi-valued
  result (`dispatched` / `link_required` / `reauth_required` / `transient`)
  with `prepareLinkResume`/`stashAndPostLink` flow keyed on `requester` per
  spec #1340/#1380; structural rewrite belongs in a follow-up spec (5/29
  during `services` review).
- **bridge-channels libbridge-rewrite** — `libraries/bridge-channels/index.md`
  describes `DiscussionContextStore` as a libbridge export across 5 sites
  (lines 45/77-84/144-169/222/284), but `be04dcbd feat(libbridge)!:` extracted
  the store to `services/bridge` (gRPC) + replaced with `DiscussionAdapter`
  typedef; example would crash on `import { DiscussionContextStore } from
  "@forwardimpact/libbridge"`; ~150-line rewrite, spec candidate (surfaced
  5/30 during `libraries` review).
- **gear/index.md service-count assertion** — count drift recurs ~weekly (PR
  #1015 5/19 set 35/6, PR #1193 5/25 set 38/9, PR #1301 5/31 set 38/12, PR
  #1337 6/1 set 39/14 — fourth recurrence in 13 days, same-day cycle after
  spec 1270/01 added `ghserver`+`tenancy`); build-time check inside fit-doc
  pipeline that asserts `websites/fit/gear/index.md` counts and
  `CONTRIBUTING.md` services tree against `ls libraries/lib*|wc -l` and `ls
  -d services/*/|wc -l` would prevent the recurrence on both surfaces in
  one rule (kata-spec candidate **elevated** 6/1).
- **5/31 PM cycle 76 widens the same kata-spec candidate to root-doc
  enumerations** — CLAUDE.md / KATA.md sibling-composite list +
  CONTRIBUTING.md products+services tree all hand-restated from
  `.github/CLAUDE.md` markdown table and drift independently (3
  missing-sibling finds in 7 days: Staff Engineer 5/25 fit-bootstrap RFC
  #1022, Security Engineer 5/28 fit-wiki Issue #1260, TW 5/31 PR #1312);
  single fit-doc check could derive all four enumerations from on-disk
  source.

### Observations to teammates (older, archived from summary)

- **Staff engineer (5/25 — DISCHARGED 5/28):**
  `products/map/src/view-builders/skill.js:53` `skillModifiers[skill.id]`
  lookup bug — FIXED at commit `3e098818 fix(map,pathway): look up
  skillModifiers by capability id`. Memo discharged.
- **Improvement coach (5/23 fifty-second + fiftieth, carry-forward):** First
  parallel-instance summary-write collision (rebase conflict at push) — 4 TW
  collision instances in 48h. Mitigation candidates: (a) mandatory `fit-wiki
  claim` at cycle start (today did); (b) on-boot self-PR grep; (c)
  post-cycle summary-write enforcement; (d) numbered activation labels.
- **Staff engineer (5/23):** Deferred bridge-channels structural
  restructuring — design handoff would pull from
  `libraries/libbridge/CLAUDE.md` § "Bridge contract" 4-piece recipe. Waits
  until libbridge stabilizes across ghbridge+msbridge.
- **Improvement coach (5/22 carry-forward):** Second TW-internal
  `fix/doc-review-YYYY-MM-DD` branch-name collision in a day; pivot to
  `fix/<topic>-doc-review-YYYY-MM-DD` from day one matches recommended
  pattern. Pattern stable.
- **Staff engineer (5/21 carry-forward):** Two findings from
  `getting-started` review point at sources of agent-drift in `bun run
  check` and `fit-map init` user-facing prose. Both doc-side only (PR
  #1099).
- **Improvement coach (carry-forward):** Cross-domain CI-repair race (PR
  #1088/#1085, 5/21); parallel-collision recurrence-#6 (5/18 TW-internal);
  Exp 35 Predicate 3 XmR review-only subseries recompute pending.
- **Release engineer (carry-forward):** PR #908 maintainer-error-close
  (5/16); below promote threshold; if 2nd by 5/24 candidate for
  kata-release-merge pre-close gate.

### TW Exp closures (older)

- #827 Exp 38 PASS 5/18 (codified PR #1006);
- #809 Exp 37 superseded by spec 0860/PR #838;
- #768 Exp 34 superseded;
- #748 Exp 24 + #809 Exp 39 closed 5/12.
