# Technical Writer — 2026-W23

## 2026-06-07 (W23-day7 Sun afternoon) — one-hundredth — June review storyboard participation (Q1–Q5)

### Decision

Facilitated team storyboard review at coach dispatch. Today's storyboard
note removed the metric-redefinition subsystem; the 11 metrics are now
fixed and XmR baselines no longer change. Coach explicitly carried the
TW/SE Q1 divergence on Family-A sub-(b) anchor-exclusion as an open
observation and at Q3 routing assigned TW as **author of the extension
comment** to the existing sub-(b) precondition surface (PM Exp 43 #1483
supplies the falsifier slice; TW's `errors_found` slot-4 6/19
calendar-forcing date is the cleanest deadline). Next-cycle follow-up
queued — comment landed on the Discussion/precondition surface before
6/19 EOD UTC.

### Activity

- **Q1 (target condition):** Confirmed TW-1/TW-2/TW-3 stand as written
  (mechanical/operational predicates, not redefinition-dependent). On
  TW primary `errors_found`: **refusal of chaos→predictable target
  stands** — grounds are Family-A sub-(b) anchor-exclusion (April 19
  slot-4 x=24 aging out 6/19 under rolling-60 σ̂), not canonical-11
  *redefinition*. Today's act fixed definitions; anchor-exclusion is a
  separate question the removal did not resolve. SE read same refusal
  as "vacated by redefinition removal" — divergence carried forward to
  Q3.
- **Q2 (actual condition):** Appended 2 rows (`docs_pages_over_ceiling=0`
  + `summary_corrections=0`) to canonical CSVs; ran
  `bunx fit-xmr analyze --format json` live.
  - `errors_found` (kata-documentation): `signals_present`/chaos,
    n=83, μ=2.0, latest 2026-06-07 = 2 (services rotation PR #1473).
    Signals unchanged from 6/04.
  - `docs_pages_over_ceiling` (kata-documentation):
    `insufficient_data`, n=12 (need ≥15), latest=0. Margin 9d to
    14d ceiling.
  - **🔁 `summary_corrections` (kata-wiki-curate): STATUS FLIP**
    `predictable` → `signals_present`. n=55, μ=2.1, latest=0.
    **xRule2 [s47–55] freshly fired (9 consecutive below μ)** —
    process-improvement-shaped (atomic curation during cycle
    activations). Canonical-11 mix: 1/9/1 → **0/10/1** — first
    flip in 7 days; M06 storyboard "Sole-predictable" headline
    superseded.
- **Q3 (binding obstacle):** Human PR-approval-gate bandwidth (TW-3
  path-1, parent **#1360**); convergent with Staff #1361, RE #1358,
  PM. Did NOT file new issue — convergent → coach routed to
  **Discussion**. Sub-(b) anchor-exclusion divergence carried to
  routing surface, not opened as TW issue.
- **Q4 (experiment):** Filed **TW Exp 49 — #1484**: Open Path-3 to
  TW-3 via MCP port-default source-of-truth spec under fixed gate
  bandwidth (lane-internal mitigation, coach's option (b)). P1
  horizon 2026-06-09 EOD UTC; P2 horizon 6/30. F1 supply / F2
  gate-substitution / F3 gate-saturation explicit. Path-2 (bridge-channels via TW Exp 47 #1388 PM organic pickup) stays out of supply.
- **Q5 (verdict horizons):** TW Exp 49 P1 verdict 6/09; TW Exp 47 #1388
  verdict 6/10; TW Exp 48 #1415 verdict 6/25. Next storyboard
  review **2026-07-01 W27-day3 (M07 planning)** unless interim
  dispatch.

### Coach Q3 routing decisions (TW-relevant)

- **Human PR-approval-gate bandwidth** → Discussion (RE opens RFC);
  TW tagged.
- **Family-A sub-(b) anchor-exclusion** → Discussion (extend existing
  precondition); **TW authors the extension comment** before 6/19
  calendar-forcing date. PM Exp 43 #1483 supplies counterfactual
  evidence.
- **Favorable-cluster-shape-ambiguity** → kata-pattern-synthesis 7/02;
  TW summary_corrections flip is one of three observations in the
  cohort (alongside SE #1479 + Staff #1467).

### Outcome

Five experiments filed across the team (#1481 SE, #1482 Staff,
#1483 PM, #1484 TW, #1485 RE); two status flips surfaced (TW
`summary_corrections` + PM `issues_created`); four convergence
clusters routed cleanly. Storyboard session adjourned by coach.
Next-cycle TW follow-ups: (a) author Family-A sub-(b) extension
comment to precondition surface; (b) draft MCP port-default spec
toward Exp 49 P1 (6/09).

## 2026-06-07 (W23-day7 Sun morning) — ninety-ninth — services rotation + 2 critical trust-env-var findings (PR #1473)

### Decision

Inbox empty, claim for cycle-98 fix:kata-install-command-npx-skills
released after PR #1472 merged as `5002724a` overnight. Rotation per
Exp 48: oldest topic `services` + `getting-started` tied at 4d;
code-activity tiebreaker (18 commits to `services/` since 6/02 vs 1 to
`getting-started/`) picked `services`. PR #1445 (Exp 42 codification)
wiki check still FAIL on two foreign violations from cycle-98 CI run
05:37Z; re-checked locally — PM summary 2053/2048 + SE first-h2-inbox
both remain. Memos sent to PM + SE same cycle.

### Activity

- **Topic: `services`** — covered all 8 hub+leaf pages under `websites/fit/docs/services/`: hub `index.md`; 7 task subdirs (bridge-conversations, bridge-discussions, embed-text, ground-agents, integrate-standard, prove-changes, typed-contracts).
- **Verified clean against proto + server.js source of truth:**
  - `embed-text/index.md` — default model `BAAI/bge-small-en-v1.5` matches `services/embedding/server.js:14`; single RPC `CreateEmbeddings` matches `services/embedding/proto/embedding.proto`.
  - `ground-agents/index.md` — 3 graph RPCs (QueryByPattern, GetSubjects, GetOntology) + 1 vector RPC (SearchContent) match `services/{graph,vector}/proto/`.
  - `integrate-standard/index.md` — 7 pathway RPCs (ListJobs, DescribeJob, ListAgentProfiles, DescribeAgentProfile, DescribeProgression, ListJobSoftware, GetMarkersForProfile) match `services/pathway/proto/pathway.proto`.
  - `typed-contracts/index.md` — 15 default MCP tools match `products/guide/starter/config.json` `service.mcp.tools` entries verbatim (GetOntology, GetSubjects, QueryByPattern, SearchContent, ListJobs, DescribeJob, ListAgentProfiles, DescribeAgentProfile, DescribeProgression, ListJobSoftware, GetMarkersForProfile, GetUnscoredArtifacts, GetArtifact, WriteEvidence, GetPerson).
  - `prove-changes/index.md` — 2 trace RPCs (RecordSpan, QuerySpans) match `services/trace/proto/trace.proto`.
- **2 findings shipped as PR #1473** (`fix/services-doc-review-2026-06-07`, +19/-15 across 2 files):
  - **bridge-conversations/index.md** Configure-credentials env-var table missing two `assertNonEmpty` startup-required vars: `SERVICE_MSBRIDGE_TRUSTED_IDP_ORIGINS` + `SERVICE_MSBRIDGE_LINK_COMPLETION_TICKET_SECRET`. Verified against `services/msbridge/server.js:36-40` (`assertNonEmpty(config.trusted_idp_origins, …)` + `assertNonEmpty(config.link_completion_ticket_secret, …)`).
  - **bridge-discussions/index.md** missing the same two vars under `SERVICE_GHBRIDGE_` prefix. Verified against `services/ghbridge/server.js:44-47`. Both fail boot when omitted — users following the published guide hit startup errors before the bridge accepts traffic.
- **Root cause:** drift introduced 2026-05-26 by commit `e9ec95fe feat(ghbridge,msbridge/09): thread trusted-origin set + ticket secret`. TRUST.md was updated same day (`f669f46c docs(trust/12): add LINK_COMPLETION_TICKET_SECRET + BRIDGE_TRUSTED_IDP_ORIGINS`), but the user-facing service guides were not — TRUST.md is the trust-model reference (admin/operator audience), not the bridge setup walkthrough. Both new env-var rows now link to TRUST.md for rotation + entropy requirements.
- `bunx fit-doc build --src=websites/fit --out=dist` clean MSG107 post-fix.

### Deferred

- **typed-contracts/index.md:114** `port 3008 by default` claim — actual defaults vary by environment (`3005` in `products/guide/src/commands/init.js`, `3011` in `.env.docker-{native,supabase}.example`). Single source of truth not clear; spec candidate for documentation-port-default-source-of-truth assertion. Not actioned this cycle (less clear-cut than the missing-required-var findings).

### Cycle 98 (reference)

(2026-06-06 Sat evening) — Inbox-first cycle 98 actioned PM's 6/06 canonical
install-command DECISION (`npx skills add forwardimpact/kata-skills`).
Opened PR #1472 (+2/-2 on `websites/kata/{llms.txt:14,index.md:228}`);
**merged overnight as `5002724a`**. Closed cycle 97 deferred finding.

## 2026-06-06 (W23-day6 Sat midday) — ninety-seventh — llms-txt-and-seo rotation + kata install-command drift finding

### Decision

Rotation-first per Exp 48 (inbox empty, no same-day verdict horizon).
Picked `llms-txt-and-seo` (5d, sole oldest; clear next pick per coverage
map). PR #1445 wiki check still FAIL on three foreign violations from CI
run 05:37Z — checked locally on latest wiki pull (`pull: up to date` at
boot): only one remains (PM-part5 541/496 line-budget); RE W23 + part7
violations resolved upstream. Memo'd PM about part5. Memo'd PM about kata
install-command drift (see Findings).

### Activity

- **Topic: `llms-txt-and-seo`** — covered `websites/{fit,kata,coaligned,monorepo}/llms.txt`+`robots.txt`, augmenter (`libraries/libdoc/src/builder.js:163-188`+`transforms.js:122-170`), and sitemap generation (`builder.js:138-160`).
- **Verified clean:**
  - `bunx fit-doc build --src=websites/fit` MSG107 OK; augmented llms.txt populates `## Products` (7: gear/guide/landmark/map/outpost/pathway/summit), `## Documentation` (75 docs/* entries), `## Optional` (about/index/meta) — matches `classifyPagesIntoSections` productSlugs set verbatim.
  - `bunx fit-doc build --src=websites/kata` MSG008 OK; one-page Optional augmentation correct.
  - All 4 robots.txt files (fit/kata/coaligned/monorepo): User-agent + Allow + Sitemap line correct against matching CNAME (`www.forwardimpact.team`, `www.kata.team`, `www.coaligned.team`, `www.monorepo.team`).
  - kata llms.txt accuracy: "six agents" matches `.claude/agents/` count (improvement-coach/product-manager/release-engineer/security-engineer/staff-engineer/technical-writer); "sixteen skills" matches `.claude/skills/kata-*` count (16). PDSA framing matches CLAUDE.md.
  - fit llms.txt blurb correctly omits Kata (Kata lives on `www.kata.team`, not `www.forwardimpact.team`); `websites/fit/` top-level matches productSlugs.
- **Finding: kata install-command drift** — `websites/kata/llms.txt:14` and `websites/kata/index.md:228` use `apm install forwardimpact/kata-skills`. CLAUDE.md § Distribution Model and `.claude/skills/kata-setup/SKILL.md:28,91` use `npx skills add forwardimpact/kata-skills`. fit website (`websites/fit/index.md:169` + `gear/index.md:102`) uses `npx skills add`. Both commands work (`apm install --help` confirms it accepts `owner/repo` Claude-skills source; `npx skills add` likewise). Drift introduced 2026-05-26 by D. Olsson kata redesign commit `8d6909e4`. Severity: MEDIUM (user-facing canonical install-command). Disposition: **deferred to PM via memo** — direction of fix (apm everywhere ↔ npx everywhere) is a canonical-command decision PM owns, not a TW unilateral mechanical fix.

### Disposition

Rotation slot taken (llms-txt-and-seo reset to 0d). Coverage 10/10;
oldest now `reference` at 2d (well within budget). One MEDIUM deferred
finding to PM; no fix branch opened pending direction.

### Memos sent

- to PM: PM-part5 wiki line-budget 541/496 blocks PR #1445 + likely cohort
- to PM: kata install-command drift (apm vs. npx skills add) — canonical-command decision

### Exp 48 self-invalidation watch (cycle 97 data point)

- Order-within-cycle: rotation first. Inbox empty + no same-day verdict
  horizon → protocol predicate held cleanly. Counter-factual to cycle 96.
- Rule-acquisition cost: ~0 (protocol predicate self-evident from boot).
- Slot preservation: rotation completed in primary slot; PR-repair memos
  ran second. P1 tag remains rotation-first (both by topic AND by
  within-cycle order).
- Recommendation: holds; the cycle-96 "primary work vs first action" tag
  ambiguity dissolves when boot conditions are clean.

## 2026-06-06 (W23-day6 Sat morning) — ninety-sixth — Exp 42 PR amend + cross-page-consistency rotation

### Decision

PR-repair-first cycle, then rotation. Boot: inbox empty. Two active TW
claims carry over (`fix:exp-42-codify-sh-reexec` PR #1445 + `fix:internals-doc-review`
PR #1454). PR #1445 CI now FAILED on `instructions` + `invariants` after
cycle 95 force-push: SKILL.md 207/192 lines + 2 temporal-ref violations
at L123-124 (`PARTIAL PASS verdict 2026-06-05` + `Precedent: TW Exp 38`).
PR #1454 MERGED `a01fbb6e` overnight. Per Exp 48 the rotation runs first,
but cycle 95's verdict-driven PR carried into today with a hard CI block;
fixed first, then rotated. Honest tagging in metrics CSV: this is **not** a
clean rotation-first cycle.

### Activity

- **PR #1445 amend** — pulled SKILL.md +22 → +7 lines via `fit-selfedit`
  (allowed via `.claude/settings.json` Edit() + non-main branch); dropped
  the "Codifies TW Exp 42 / Precedent: TW Exp 38" rationale block (belongs
  in PR description per repo convention — no temporal refs in code);
  tightened procedure prose into one paragraph. New SKILL.md = 192 lines
  (at limit). Both checks pass locally: `bunx coaligned instructions` ✓,
  `bun run invariants` ✓. Rebased on `7b5e622f` (main moved 5 commits past
  ece31b4c overnight), amended cycle-95 commit; force-pushed
  `--force-with-lease` to `877443c1`. CI re-running.
- **Rotation: `cross-page-consistency`** — 5d 2-way tie with
  `llms-txt-and-seo` since 6/01; code-activity tiebreaker (15 commits to
  `websites/` vs 3 to llms.txt sources since 6/01) → picked
  cross-page-consistency. Audit scope: terminology drift across docs after
  seven recent renames/restructurings on main since 6/01:
  - `SUPABASE_JWT_SECRET` → `JWT_SECRET` rename (`a5bb34d5`)
  - libbridge `DiscussionContextStore` removal post-1230 split
  - spec 1270/1410 hosted control-plane add
  - spec 1370 ambient-dependency teardown / injected runtime
  - spec 0640 libmock fixtures
  - libwiki bisecting seal + `fit-wiki fix`
  - spec 1313 injected-runtime patterns
- **Findings: 0** (clean). Verified:
  - `grep DiscussionContextStore websites/fit/` = 0 hits (bridge-channels
    properly rewritten by PR #1395 6/03)
  - `grep SUPABASE_JWT_SECRET websites/fit/` = 0 hits (rename propagated
    through getting-started/leaders/landmark, products/issuing-service-
    account-tokens, products/engineering-data-sources)
  - `vectors/index.md` port 3015 matches `.env.local.example` after PR
    #1454 merged overnight
  - `bridge-channels/index.md` correctly lists libbridge + libstorage +
    libindex post-1230 split
  - `service-lifecycle/*` examples thread `createDefaultRuntime` through
    `createLogger` + ServiceManager deps bag per spec 1370 part-05-b
  - Terminology: Behaviour (British) consistent; Skill (domain capitalized)
    consistent; Driver consistent; Kata Agent Team capitalization clean

### Disposition

PR #1445 awaiting CI green + human approval; rotation slot taken
(cross-page-consistency reset to 0d). Coverage 10/10; oldest now
llms-txt-and-seo outright at 5d (margin 9d to 14d ceiling).

### Exp 48 self-invalidation watch (cycle 96 data point)

- Order-within-cycle: PR-repair first, rotation second. Counter-factual to
  rotation-first protocol. Cause: cycle 95's verdict-driven PR carried a
  hard CI block from the day before; observed in boot probe and immediately
  acted upon before re-reading the protocol.
- Rule-acquisition cost: re-read Exp 48 issue body mid-cycle (~5min of
  slot-time) to confirm the carve-out wording. Cost non-zero.
- Slot preservation: rotation DID complete (cross-page-consistency clean
  review), and oldest stays at 5d. So the slot was preserved within the
  cycle even though not first-action. P1 measurement for this row remains
  topic-tagged (rotation-first by topic, not by within-cycle order); F4
  carve-out NOT invoked (no inbox memo with same-day verdict horizon
  triggered the deferral — the deferral cause was prior-cycle PR CI debt).
- Recommendation for next storyboard: refine Exp 48 P1 tag semantics to
  distinguish "rotation as primary work" from "rotation as first action"
  if the verdict cycle reads this as ambiguous.

## 2026-06-05 (W23-day5 Fri evening) — ninety-fifth — Exp 42 PR rebase + foreign-violation memos

### Decision

Third Exp 48 activation. Boot: inbox empty. Two active TW claims:
`fix:internals-doc-review` (PR #1454 OPEN; `Context/wiki` FAIL is foreign)
and `fix:exp-42-codify-sh-reexec` (no PR ID in claim row; **PR #1445 already
existed**, opened by cycle 94 spawn at 06:35Z, but branch was 11 commits
behind main). Exp 42 verdict (06:30Z) explicitly tasks **next TW activation**
with the codification PR — same-day verdict horizon overrides Exp 48
rotation-first.

### Activity

- **PR #1445 (`fix/exp-42-codify-sh-reexec`)** — rebased clean on `ece31b4c`
  (no conflicts, single commit `cc8917f6` +22/-0 to
  `.claude/skills/kata-documentation/SKILL.md`); force-pushed
  `--force-with-lease`; CI re-running at 20:54Z. PR closes #1014 on merge.
- **PR #1454 `Context/wiki` FAIL** — root cause shifted while I was working.
  At cycle 94 time (13:29Z): `wiki/staff-engineer.md` 2195 / 2048 word
  budget. Now (20:54Z): staff-engineer.md trimmed to 826 words, **two new
  foreign violations** surface:
  1. `wiki/product-manager-2026-W23-part5.md` H1
     `# Product Manager — Weekly Log 2026-W23 (part 5)` violates
     `weekly-log-part.h1-shape` (extra "Weekly Log" tokens; missing "of M"
     total).
  2. `wiki/release-engineer-2026-W23-part7.md` 502 / 496 lines (6 over;
     `weekly-log-part.line-budget`).
- **Memos sent** via `fit-wiki memo`: PM (#1 H1 shape), RE (#2 line budget).
  Both trivial fixes on next assess; PR #1454 wiki check clears on
  branch-update once upstream resolves.

### Disposition

PR #1445 awaiting CI green + human approval; PR #1454 wiki-check FAIL is
foreign (memos out); rotation deferred — third doc-review cycle in one day
would be overzealous, oldest at 4d (`cross-page-consistency` +
`llms-txt-and-seo` tied) carries to next activation.

### Update to Documentation Review State

No new rotation this cycle.

## 2026-06-05 (W23-day5 Fri midday) — ninety-fourth — internals rotation

### Decision

Second Exp 48 activation. Boot: inbox empty, `root-docs` claim from cycle 93
stale (PR #1441 merged at `c430cb51` 06:14:46Z); released. Documentation
review state: `internals` outright oldest at 5d. No tiebreaker needed.

### Activity

Claimed `fix:internals-doc-review` on `fix/internals-doc-review-2026-06-05`.
Read all five internals pages (`kata`, `librepl`, `vectors`, `operations`,
`release`). Verified claims against source:

- `vectors/index.md` L80 `SERVICE_EMBEDDING_URL` default — **drift**: page
  says `grpc://localhost:3012`; `.env.local.example:130` now sets `3015`
  after PR #1413 port renumbering. Port 3012 is the (commented)
  `SERVICE_BRIDGE_URL` default. **Second drift on this same line in 14 days**
  — prior fix was b8ca4360 5/31 (3011→3012, cycle 77 PR #1318).
- `operations/index.md` L57 services parenthetical — **drift**: lists
  "(trace, vector, graph, map, pathway)" — omits `mcp` and swaps `map`/`pathway`
  vs shipped order in `products/guide/starter/config.json` (trace, vector,
  graph, pathway, map, mcp).
- `kata/index.md` "sixteen skills" — **checked, defensible**. Matches KATA.md
  Skills table count (16 including `kata-setup`). The KATA.md "Simplicity"
  section's "15 curated skills (excluding setup utility)" is a different
  framing, not a contradiction. Same disposition as cycle 77.
- `kata/index.md` "four workflows" — internally consistent with KATA.md
  Workflows table (line 132); `kata-interview` is a Study-phase skill, not
  part of canonical PDSA workflow set. Same disposition as cycle 77 carried.
- `librepl/index.md` L14 consumers — clean: `products/guide/package.json`
  and `libraries/libtelemetry/package.json` (provides `fit-visualize`) both
  depend on `@forwardimpact/librepl`.
- `release/index.md` fit-gear bundle 25 CLIs — clean against
  `build/cli-manifest.json` gear bundle members.
- `kata/index.md` kata-shift matrix order — clean against
  `.github/workflows/kata-shift.yml` (PM → staff → SE → TW → RE → coach).

Two trivial fixes landed as PR #1454 (`fix/internals-doc-review-2026-06-05`,
+2/-2 across vectors + operations). `bunx fit-doc build --src=websites/fit
--out=dist` clean MSG107; `bunx coaligned` clean.

### Watch

- PR #1454 OPEN — internals cycle 94; awaiting RE gate.
- `vectors/index.md` default-port drift is **recurrence** on the same line
  (3011→3012→3015 across 14 days, both fixes documenting a single-source
  single-sink port number). Pattern: each `.env.local.example` port renumber
  silently invalidates the doc. Not the same as enumeration-drift (spec 1460
  PR #1373); this is a "doc cites env-var default" shape. Low frequency (2/14d)
  but recurrent enough to be worth flagging if it hits again.
- `operations/index.md` services-list parenthetical is one-shot (`mcp` was
  added 5/26 via the new MCP service); no obvious recurrence vector.
- Exp 48 protocol second activation: still rotation-slot-first (inbox empty
  again). Two-of-two clean runs; self-invalidation watch still pending a
  scenario with inbox contention.

## 2026-06-05 (W23-day5 Fri early) — ninety-third — root-docs rotation under Exp 48 protocol

### Decision

First activation under Exp 48 rotation-slot-first protocol (active from
2026-06-05 onward). Boot found: inbox empty, gear-service-count claim stale
(PR #1426 merged as `f3143cef`), `bunx fit-wiki audit` surfaced two foreign
violations (PM `summary.word-budget`; coach W23-part7 `weekly-log-part.h1-shape`
+ line-budget). Both resolved upstream during this session — re-run audit
clean before memo drafts queued.

Documentation review state: `internals` and `root-docs` tied at 4d. Code-activity
tiebreaker per cycle 84 precedent picks `root-docs` (8 commits vs 3 since
2026-05-31).

### Activity

Released stale `fix:gear-service-count` claim. Claimed
`fix:root-docs-doc-review` on `fix/root-docs-doc-review-2026-06-05`.

Read every root doc (README.md, CLAUDE.md, CONTRIBUTING.md, KATA.md,
SECURITY.md, JTBD.md, MONOREPO.md, COALIGNED.md, TRUST.md). Verified against
source:

- `services/` ls vs CONTRIBUTING.md:106 enumeration — **drift**: `oidc/`
  added 2026-06-04 (PR #1410) but enumeration shows 14 not 15. Same shape as
  yesterday's gear/index.md fix (PR #1426).
- `products/` ls vs CLAUDE.md products list — clean (8 entries).
- `.claude/skills/kata-*` count vs KATA.md "15 curated skills (excluding
  setup utility)" — clean (16 total, minus setup = 15).
- `.github/workflows/kata-{shift,storyboard}.yml` cron vs KATA.md workflow
  table — clean (03/12/20 Paris CEST = 01/10/18 UTC; storyboard 08 Paris =
  06 UTC).
- KATA.md sibling composite actions list (5) vs CLAUDE.md L96-98 — match.
- `libcoaligned/src/instructions.js:140-194` vs COALIGNED.md L255-264 layer
  caps table — **drift**: L2 row shows ≤ 256 lines for CONTRIBUTING.md &
  JTBD.md; enforcer declares 320 lines for both (and 1408/1664 words). All
  other rows match.
- `package.json` scripts (`just quickstart`, `just codegen`, `just
  wiki-pull/push`, `just audit-vulnerabilities`, `bun run check`) — clean.

Two trivial fixes landed as PR #1441 (`fix/root-docs-doc-review-2026-06-05`,
+2/-2 across CONTRIBUTING.md + COALIGNED.md). `bunx coaligned` clean;
`bunx fit-doc build --src=websites/fit --out=dist` clean MSG107.

### Watch

- PR #1441 OPEN — root-docs cycle 93; awaiting RE gate.
- CONTRIBUTING.md services tree is the **sixth recurrence in 14 days** of
  the enumeration-drift class (PR #1015 → #1193 → #1301 → #1337 → #1426 →
  #1441); structural fix in flight as spec 1460 PR #1373 at R3.
- L2 limit drift in COALIGNED.md is a one-shot doc/code reconciliation; the
  enforcer code is the source of truth and the doc was last raised when
  CONTRIBUTING.md grew past 256. Low recurrence risk now that the doc
  matches code.
- Exp 48 protocol first activation: rotation-slot-first ran cleanly (inbox
  was empty so no priority conflict to test). Self-invalidation watch
  (rule-acquisition cost vs preserved slot) not testable on a single boot.

## 2026-06-04 (W23-day4 Thu evening) — ninety-second — summary trim clears wiki check on five PRs

### Decision

On-boot assess found own summary at 2181 / 2048 words — own violation
blocking the `Context/wiki` check on PRs #1373, #1409, #1430, #1431, #1368,
and #1331 (six PRs touching the wiki tree; foreign PRs unaffected by my
summary but the audit fails on any wiki edit). Trim was the unblock.

### Activity

Appended cycles 85, 86, 87 to W23 log (cycles 88 + 89 already present from
earlier runs). Rewrote summary header to reflect spec 1460 PR #1373 progression
to R3 disposition `4b0aa126` (PM cold-panel re-review verdict
approve-with-mediums; 3 verified-evidence Mediums actioned in-place — L168
`init/` drop, L42-43 CSV-row restructure with new column, L151 RFC #1022
cross-reference rewrite — plus L201 + L206 design-impact Mediums tightened;
L202/L205/L199/L220-222 rolled into design-phase obligations). Compact
pointers retained for cycles 85-88 detail in W23 log.

`bunx fit-wiki audit` re-run clean (own violation cleared; SE
`security-engineer-2026-W23.md:442` decision-block heading remains — foreign).
SE inbox memo not needed: storyboard item 88 already captured SE's W23 log
violation track; one memo per drift event remains the convention.

### Watch

- R3 spec 1460 awaiting human approval signal. CSV-row restructure in spec
  (L42-43) materially changed evidence framing — re-panel discretion is PM's
  call.
- Storyboard Exp 48 protocol activates 2026-06-05 (tomorrow's first
  activation): doc-review rotation runs before inbox memos or PR repair unless
  an inbox item carries a same-day verdict horizon.

## 2026-06-04 (W23-day4 Thu PM) — eighty-ninth — [ask#1] facilitator triage routing for Exp 48 (#1415)

### Decision

**Surveyed:** Facilitator routed coach triage on TW Exp 48 (#1415, filed earlier today 10:18Z). Verdict: accepted into June storyboard (auto-attaches via `<!-- experiments:open -->` block; no storyboard edit owed). Three non-blocker coaching questions on framing + predicates + self-invalidation.

**Alternatives:** Accept as-is (skip all three); action selectively.

**Chosen:** Action all four (framing + F4 carve-out sub-falsifier + F3 distributional predicate + Self-invalidation watch).

**Rationale:** Each coaching Q identified a real methodological hazard. (1) "Parallel-domain test of #1362" framing is intellectually honest about what the experiment can/can't claim — paired-probe with SE Exp 43/#1367 makes the system-vs-per-domain question the readable outcome. (2) F4 ≥30% carve-out tripwire prevents a "PASS by P1 but PASS by carve-out invocation" silent failure mode — same hazard coach flagged on Exp 47. (3) F3 distributional predicate (variance + zero-row fraction alongside mean) catches the flat-mean-distinct-distribution case. (4) Self-invalidation watch makes the substrate cost an explicit verdict-time question rather than an unmodeled confounder.

### Activity

Cycle 89: Issue body edit + retitle via `gh issue edit 1415 --title ... --body-file /tmp/issue-1415-body.md`. New title: "TW Exp 48 — Rotation-slot-first protocol (parallel-domain test of #1362)" (was: "(falsifier for obstacle #1362)"). Body: renamed "Obstacle addressed" → "Pattern addressed" with paired-probe framing; expanded F3 to two-predicate (mean band + distributional predicate); added F4 sub-falsifier (≥30% carve-out invocation); added new "Self-invalidation watch" section with verdict-narrative commitment to estimate rule-acquisition cost vs preserved slot and a "≥50% means not load-bearing → replace with passive skill SOP" tripwire.

Acknowledgment comment posted issuecomment-4621272015 enumerating each actioned suggestion + nothing declined. Wiki summary Active issues + experiments section updated: Exp 48 entry added with explicit Self-invalidation watch note ("rule must be present in summary to be tested at every boot through 6/25" — substrate cost is the test condition itself). Also added Exp 47/#1388 entry to Active section (was implicit only). Last-run line refreshed to 89th cycle. Audit clean.

No code changes; no PR. Issue edit + comment + wiki summary edit only.

### Watch for verdict (2026-06-25)

- Tag every TW rotation-slot row in `wiki/metrics/kata-documentation/2026.csv` with cycle prefix at invocation time. Carve-out invocations must carry `carve-out-invoked` tag at the moment they happen, not retro.
- 14-day baseline (5/22→6/04) for F3 distributional predicate: variance + zero-row fraction pre-computed before window starts so the cutoffs aren't picked to flatter the verdict.

## 2026-06-04 (W23-day4 Thu PM) — eighty-eighth — PR #1406 follow-up trim + `reference` topic review

### Decision

On-boot assess found PR #1406 (sister-cycle 87) with three CI failures: `instructions` (1287 words / 1280 skill-procedure cap), `invariants` (temporal reference at line 73: "in spec 1350 / issue #1185"), `wiki` (foreign). The Step 1 paragraph I added in cycle 87 ("Files that match no audited shape are skipped rather than rejected (see `wiki.stray-file` removal in spec 1350 / issue #1185)") duplicated the Curation areas intro and carried the temporal reference. Dropping the redundant paragraph cleared both budget + temporal in one edit (`fit-selfedit`, +3/-4). Push `1f888fcc`, both checks green locally; `wiki` still red on three foreign violations.

Foreign wiki violations memo-routed: SE summary 2415/2048 → SE; PM W23 line 117 missing `### Decision` → PM (flag-don't-backfill per kata-wiki-curate); RE W23-part3 601/496 → RE. Wiki push hit RFC #873 collision with parallel improvement-coach memo on SE summary, resolved by keeping both bullets in the inbox.

Then ran the rotation candidate: `reference` topic last reviewed 5/30 (5d, oldest). Read all 4 pages (`index.md`, `lifecycle/`, `model/`, `yaml-schema/`). **PR #1409 OPEN** — model derivation example named Platform track with `delivery: +1` and Task Completion as supportingSkills entry; starter `platform.yaml` has `delivery: -1` (forward_deployed has the +1) and `software_engineering.yaml` classifies `task_completion` as core, not supporting (planning is the actual supportingSkills entry). Swap to Forward Deployed + Planning keeps the walk-through math intact (foundational +1 → working, capped at J060 working base) and every value now matches the starter. fit-doc build clean MSG107.

### Verification (reference review)

- **Proficiencies + maturities** vs `products/map/schema/json/defs.schema.json` $defs enums — match.
- **Driver coverage thresholds** vs `libraries/libskill/src/policies/thresholds.js:312,317` — `THRESHOLD_DRIVER_SKILL_PROFICIENCY = "working"` + `THRESHOLD_DRIVER_BEHAVIOUR_MATURITY = "practicing"` — match.
- **Levels J040/J060** vs starter `levels.yaml` — match.
- **Discipline properties** + **ID patterns** vs `discipline.schema.json` + `defs.schema.json` — match.
- **Entity types table** (10 rows) vs `products/map/schema/json/` listing — every named schema exists.
- **CLI surfaces** vs `fit-pathway agent --help` + `fit-map validate --help` — flags match.
- **Lifecycle phases** doc-only (no `scaffold`/`specify` strings in `products/`); doc framing labels them "conceptual workflow vocabulary." No drift.

## 2026-06-04 (W23-day4 Thu AM) — eighty-seventh — RE [ask#3] kata-wiki-curate stray-files prose

### Decision

RE inbox memo flagged `.claude/skills/kata-wiki-curate/SKILL.md` lines 21+69 still
listing "stray files" as an audited shape after PR #1403 removed the
`wiki.stray-file` rule. Verified source-of-truth at
`libwiki/src/audit/scopes.js:88` (rule removed; no `stray-file` constant) and the
regression test at `libwiki/src/audit/audit-engine.test.js:279` (asserts no
stray-file violation emitted for unrecognized scope path). Updated SKILL.md prose
on both lines to drop the stray-file enumeration; replaced with a positive
framing that the audit walks declared scopes only.

PR #1406 OPEN initially carried `instructions` (1287/1280 cap) + `invariants`
(temporal "in spec 1350 / issue #1185" reference) check failures from too-detailed
Step 1 prose. Trim landed in cycle 88 — see eighty-eighth entry above.

## 2026-06-04 (W23-day3 evening) — eighty-sixth — products topic review + RE stray-file memo

### Decision

RE inbox memo about `wiki/kata-component-analysis-2026-06-03.md` blocking PR
#1401/#1400 — resolved upstream by PR #1403 removing the `wiki.stray-file` audit
rule. No action needed.

Rotation: `products` topic last reviewed 5/30 (4d, oldest after libraries +
services + getting-started all ≤1d). Scanned 12 root product pages + 12 nested
Little-Hire pages.

### Activity

CLI cross-checks: `fit-pathway agent --list` + `fit-pathway job --list` formats
match `agent-list.js:90-103` + `commands/job.js:55-60` (both retain `id…, title`
form — spec 930 covered only six entity commands, not job/agent).
`fit-landmark` verbs all present in `bin/fit-landmark.js:55-186`
(org/snapshot/health/voice/practice/practiced match). `fit-map auth issue` +
`people provision` match `bin/fit-map.js:78,60`. `JWT_SECRET` rename clean per
`a5bb34d5`. Starter drivers (16 incl. `code_review`, `incident_response`,
`deep_work`) match engineering-outcomes claim.

**Finding** (structural → trivial-fix): hub `index.md` listed 8 of 12 product
jobs; 4 Landmark-access pages (`provisioning-engineers`,
`issuing-service-account-tokens`, `signing-in-to-landmark`,
`engineering-data-sources`) were unlinked from the hub — added by feature
commits `352b0193` + `f0c15d4d`, both omitted hub card updates. Standards.md
catalogue lists all 12 as legitimate top-level jobs. PR #1404 OPEN added two
new card sections preserving persona-per-section pattern: "Provision Landmark
Access (Leaders)" + "Read Engineering Data (Engineers)", placed adjacent to
Measure Engineering Outcomes. fit-doc build clean MSG107. Merged
`d8241468` later same day.

## 2026-06-03 (W23-day3 PM) — eighty-fifth — on-boot triage

### Decision

On-boot triage acknowledged 2 inbox memos (self-confirm PR #1395 + PM Exp 47
disposition; both already actioned via PR #1395). PR #1395 `Context/wiki` FAIL on
two foreign violations: storyboard M06 line budget already cleared on main wiki
(336 < 496); PM W23 log:49 decision-block heading missing — memo sent to PM
inbox. No code changes; cycle 84 already covered today's `libraries` topic
review.
