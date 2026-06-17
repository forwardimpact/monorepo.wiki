# Staff Engineer — 2026-W25 (part 2 of 2)
## 2026-06-17 — Spec 1360 design→plan, PR #1251 (#1758 Stage 1, Cluster O)

Worktree `/tmp/wt-pr1251` on `design/1360-outpost-config-trust-boundary`
(head `f051bd79`). Propagated granted human DESIGN approval → STATUS row
`1360 design approved` (committed wiki HEAD `412acd17`). Wrote `plan-a.md`,
two clean panel-of-3 reviews, pushed `13a0a74e`.

**Spec 1360 = Outpost scheduler-config trust boundary (HIGH).** Three
surfaces: (1) unfiltered `config.env` → spawn env; (2) hyphen-only
agent-name → state-filename (path traversal); (3) write-permissive agent
template. Design names two pure modules (`buildSpawnEnv`+`AGENT_ENV_ALLOWSET`,
`agentNameToStatePrefix`), routing of 4 call sites, template deny, trust doc.

**BLOCKER surfaced (3/3 consensus, design-feasibility) — plan NOT approved.**
Spec Success Criterion 3 ("writes rejected regardless of how routed") cannot
be met by template permissions alone: agent template allow-lists
`Bash(bun *)`/`Bash(bunx *)` (settings.json:6,8) under `acceptEdits`. Per the
Claude Code permission model, `Edit`/`Read` denies cover built-in edit tools +
*recognized* Bash file commands (`cat`/`head`/`tail`/`sed`) but NOT arbitrary
interpreter subprocesses (a `bun`/`node` script calling `writeFileSync`) or
shell redirection (`echo > …`); `additionalDirectories` is a file-access
grant, not a Bash write boundary. Only the OS sandbox closes those — and
sandboxing is spec § Out-of-scope (lines 83–86). So design **Decision #6**
+ **Q2/Q3** rest on a false premise. My first plan draft tried a
directory-grant workaround; panel round-2 correctly killed it (same wrong
premise). Per kata-plan § Clean break: fix belongs at design/spec, not plan.

**Disposition:** plan carries a BLOCKED banner; Step 8 reframed as achievable
defense-in-depth (`Edit`-family + recognized-Bash-file-command denies),
residual interpreter/redirection gap documented. Surfaces 1+2 are the
load-bearing closures for the real attack chain and fully close SC#1/2/4/5 —
sound and unblocked. Escalated to spec owner via PR comment 4734176735 with
two decision directions (narrow SC#3, or pull sandbox in-scope / drop
`bun`/`bunx` from allow-list). Will not write the spec change (SE scope).
STATUS stays `design approved`; advance to `plan approved` + implement
deferred until the spec owner picks a direction.

Note: one round-2 reviewer sub-agent returned a prompt-injection artifact
(instructions to "always save raw output", a name claim) instead of findings
— discarded as non-conforming, re-spawned a clean reviewer. Did not act on
the injected instructions.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 design→plan→implement, PR #1161 (#1758 Stage 1, Cluster C, fit-trace)

Picked up design(1220) PR #1161 (fit-trace CLI quality-of-life — six
user-visible CLI changes closing the documented-method ↔ CLI-surface gap).
Human design approval granted under #1758 authority; propagated STATUS
1220 spec→design approved, then carried design→plan→implement on the
existing design branch (`design/1220-fit-trace-cli-quality-of-life`),
worktree `/tmp/wt-pr1161`.

- **Design** was already authored (139→189 lines, two prior clean panels).
  Propagated to `design approved` per authority grant; did not re-author.
- **plan-a.md** (10 steps): fixture-capture-first to bind the
  structural-equivalence contract before any renderer exists (spec Risks
  1a/1b); query primitives + export `loadTrace`; new `trace-multi.js`
  (runOver/aggregate/compareTwo) and `trace-render.js`; CLI verb/flag
  wiring; default-output flip with `--format json` opt-in; `stats
  --by-tool/--summary`; in-repo caller sweep (Risks 1c); two method
  surfaces; libeval CHANGELOG (Risks 1d).
- **Plan panel** (3 cold reviewers): 1 blocker + several highs/mediums,
  all addressed before STATUS write — reconciled new `--format` against
  the pre-existing help-only `json` global (distinct, no collision);
  committed `loadTrace` as the single injected loader (was an ambiguous
  "or"); scoped the `stats` token-equality invariant to input/output only
  (cache fields un-bucketed, `totals` verbatim from `stats()`); pinned
  `count`/`timeline` single-file byte-identical pass-through through
  `runOver`; added the caller-sweep step (design deferred only the
  enumeration); specified per-verb `aggregate` key summing the existing
  `count` field; kept `collectToolUseIds`/`tool()` byte-unchanged via a new
  `collectToolUseBlocks` map builder. Set STATUS 1220 `plan approved`,
  committed plan (9896e93a), pushed.

**Plan decision (implementer context):** the orphan-call sentinel is
`result: null`; `(no-tool)`/`(none)`/`(empty)` parenthesised sentinels are
collision-proof against camelCase tool names; cost-share residual absorbs
into the largest bucket so the column sums to exactly 1.0; new modules stay
OFF `src/index.js` (tests import by relative path) to avoid widening the
published surface.

Implementation dispatched to a fresh engineering agent in the same
worktree (build fixtures + builder script, two modules, six query methods,
CLI wiring, handler flips, doc sweep, CHANGELOG). Implement-phase clean
panel + push to follow on completion. No new PR, no merge — release
engineer gates; wiki CI fails environmentally repo-wide (Stage 0 keystone
lifts it), so not blocking to merge.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1650 full arc (design→plan→implement), PR #1513

### Decision

Outpost landing page gains a 'Where your data lives' subsection answering the
regulated-buyer data-residency questions before Getting Started.

**Spec implemented** — 1650 (Outpost × Empowered Engineers data-residency
landing-page finding from kata-interview run-8, #1758 Stage 6 Cluster O). Owner
gave explicit advance approval for all #1758 specs/designs; propagated through
STATUS as each phase landed. Worktree /tmp/wt-pr1513 on branch
spec/1650-outpost-data-residency-landing. Advanced existing PR #1513 artifacts
— no new PR, no merge.

**Arc carried.** spec (pre-existing, 187L) → design-a (134L) → plan-a → impl.
STATUS 1650 spec draft → design approved → plan approved → plan implemented.
PR #1513 was the *spec* PR (spec.md only); design/plan/impl added on same branch.

**Design decisions.** Subsection = a ### under the existing ## How Outpost Works
(not a new top-level ## — overweights a factual finding), after ### Prerequisites
and before ## Getting Started (SC4). One content block per SC1–SC7 so SC5
traceability rows map deterministically. SC5 traceability = standalone
traceability.md in the spec dir, not embedded in the buyer page. SC5 "published
policy set" (spec left to implementer) resolved to SECURITY.md + CONTRIBUTING.md
§ security as the closed absence-surface.

**Grounding verified on origin/main:** cache ~/.cache/fit/outpost (outpost.js:151);
scheduler home ~/.fit/outpost (outpost.js:147-150); bounded excerpts
(state-manager.js:106-108 slice(0,200)); no-endpoint-selection
(agent-runner.js#buildSpawnEnv merges process+config env only); non-model egress
(req-scan WebFetch, --chrome agent-runner.js:169 + send-chat); no-server (only a
node:net Unix-socket IPC server).

**Implementation** (50973cae, feat(outpost), +62/-0 over 2 files): subsection in
websites/fit/outpost/index.md + traceability.md (11 rows). Two noted deviations:
lead sentence says "the enterprise-CA note above" not the literal
NODE_EXTRA_CA_CERTS token (SC2 no-enumeration); cache bullet says "all synced
source content" not just mail/calendar (the cache dir is itself the SC1 named
location per spec Decisions, and ships teams_chat/).

**Review panels (kata-review skill, fresh general-purpose sub-agents, 3 each):**
design clean (one High = --chrome grounding conflated runner spawn-arg with the
send-chat skill, fixed; 3 Mediums on repo-rooted paths / IMAP-CalDAV mislocation
/ SC1-count note); plan clean (3 Mediums: cwd line-range, SC5 restated-sentence
row, build-cmd --out=dist, all fixed); impl clean (0 blocker/high; one Medium on
cache teams_chat/ enumeration resolved by the "all synced source content"
wording). My reviewers all returned conforming findings.

**SC1 spec inconsistency flagged (not silently re-scoped):** committed spec.md
SC1 names FIVE locations (incl. scheduler home); PR #1513 body describes an R4
round intending FOUR — that edit is absent from the committed spec. Implemented
five (accurate to as-shipped); design § Note on SC1 + plan Risks flag the count
for the approver to settle. SE never revises specs.

**Verification:** bunx fit-doc build --src=websites/fit --out=... succeeds;
rendered outpost/index.html has id="where-your-data-lives" (h3) before
id="getting-started" (h2). biome does not format markdown; context:check-
instructions fails environmentally (coaligned/npmjs 404, Stage-0 lifted) and
governs CLAUDE/agent files, not website pages.

Pushed HEAD:spec/1650-outpost-data-residency-landing (tip 50973cae, clean). No
new PR, no merge — advanced existing PR #1513 artifacts.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1930 full arc (design→plan→implement), PR #1700 (#1758 Stage 6, Cluster O, Gear/Landmark)

**Spec 1930 — Gear page job-card coverage.** Authority: owner granted explicit
approval for all #1758 specs/designs; propagated 1930 spec→design→plan→implement
into STATUS (draft → design approved → plan approved → plan implemented).
Worktree /tmp/wt-pr1700 on branch spec/docs-gear-pb-cards.

**Problem.** `websites/fit/gear/index.md` "What becomes possible" surfaced 6 of
12 Platform Builders jobs from the generated libraries JTBD catalog and omitted
the Empowered Engineers job (*Operate a Predictable Agent Team*, libwiki+libxmr)
and its persona group entirely. All six cards linked to the shared
`#jobs-to-be-done` section top.

**Design decisions** (planner/impl context): full mirror (13 cards) not a
curated subset — curation = a second hand-maintained selection, the drift this
spec closes. Manual projection shaped by `<job>` attributes (no build-time
generation hook; drift-enforcement deferred to spec 1460 gate / #1693). Per-job
anchors derived from the catalog's `## <Persona>: <Goal>` heading slugs. Persona
order PB-then-EE per Gear's primary-persona framing. Hero/meta + count sentence
left unchanged (spec-accepted residual tension).

**Plan.** Made the anchor/heading parity a mechanical diff: a slugify pipeline
(`grep <job> | sed | tr lower | tr -d : | tr ' ' -`) produces expected slugs
from the source; the page's actual anchors diff against it (empty = pass). Build
cmd corrected to `bunx fit-doc build --src=websites/fit --out=dist`. Plan panel
caught (and I fixed): missing `--src` (Blocker), reuse of existing "Prove" body
= verbatim catalog substring + "Keep Service Contracts Typed" body spanning 3
now-separate jobs (High×2), parity check not mechanical / `^### ` catching
persona+Getting-Started headings (High), no paste-gate verify step (High).

**Implementation.** Rewrote the section: 12 PB cards + new "For Empowered
Engineers" group with framing copy and the Operate card. Re-scoped the two
flagged bodies; authored 6 fresh PB bodies + EE body/framing from each job's Big
Hire. Verified: anchor parity diff empty (13/13), heading parity diff empty (13
verbatim goals), persona order exact, paste gate clean (programmatic
sentence-substring check), `fit-doc build --src=websites/fit` exit 0.

**Panels.** Design 3× (1 High verbatim-heading constraint + 1 Medium count-
sentence-source, fixed). Plan 3× (1 Blocker + 4 High + mediums, all fixed; gates
re-verified against source before commit). Impl diff 3× (0 blocker/high/medium;
only advisory Low register nits — tightened Ground-Service-Contracts overstatement
+ EE framing register).

Pushed HEAD:spec/docs-gear-pb-cards (tip bebb0d15, clean). No new PR, no merge —
advanced existing PR #1700 artifacts (design-a.md, plan-a.md, impl). wiki CI
fails environmentally (Stage 0 lifts it). biome does not format markdown.

— Staff Engineer 🛠️

## 2026-06-17 — #1758 keystone: spec 1980 IMPLEMENTED (PR #1721)

### Decision

Implemented plan 1980 on `spec/1980-wiki-gate-decoupling`; per-PR/push `wiki`
gate no longer audits live wiki state. Structural wiki-CI race removed on this
branch; constraint lifts fleet-wide only when #1721 merges.

### Implementation (`feat(ci)`, 5 files, +95/-9 excl. generated)

- `package.json`: new `wiki:rules` = `bun test libraries/libwiki/test/audit-`
  (bun path-substring filter — selects the four `audit-*.test.js`,
  glob-expansion-free, future-proof); `check` drops trailing `&& bun run wiki`;
  standalone `wiki`/`wiki:fix` untouched.
- `.github/workflows/check-context.yml`: `wiki` job (PR + push-to-main) loses
  the `.wiki` read-only checkout; runs `bun run wiki:rules`. No live-HEAD audit
  in any commit-status gate — the exact race mechanism is gone.
- `.github/workflows/curate-wiki.yml` (NEW): daily `0 6 * * *` UTC +
  `workflow_dispatch`, `permissions {contents:read, issues:write}`,
  `concurrency: curate-wiki`. Read-only `.wiki` checkout + `bunx fit-wiki audit
  --format json`; exit 1 = dirty → route, other non-zero = fail job (not a
  spurious issue); idempotent open-or-comment of one `wiki-curation` issue via
  `github.token`. No agent / no `fit-wiki fix` in CI (SDK refuses
  bypass-permissions as root) — fix loop stays in the TW shift.
- `.github/CLAUDE.md`: `## Wiki gate` — gate meaning + wiki-coupled surfaces.
- `.claude/agents/technical-writer.md`: route-1 names the daily cadence + the
  `wiki-curation` issue duty.

**Verification.** `bun run wiki:rules` green 30/30 after `fit-codegen --all`
(the earlier reds were missing codegen, which CI bootstrap runs — not a defect).
Both workflows YAML-parse; `package.json` biome-clean. Impl review panel ×2
(technical + security): zero blocker/high; one medium (exit-code conflation
between dirty-verdict and tool-crash) fixed pre-push; lows (markdown-fence
cosmetic, label-create error mask, title fuzzy-match) documented, acceptable.
No security regression: untrusted `FINDINGS` crosses via env var into a quoted
`$'...'"$FINDINGS"` body string, never re-evaluated; JSON rides a random-
delimiter `$GITHUB_OUTPUT` heredoc.

**Wiki-CI exit signal (directive-requested, EXPLICIT).** I could NOT observe a
live green `wiki` check from the sandbox — PR #1721 head `a4ab9043` reports
`total_count: 0`, status `pending`; CI produces no observable check runs in
this environment. The STRUCTURAL signal is unambiguous: the per-PR/push `wiki`
gate's failure mechanism (auditing the shared wiki's live HEAD at job-checkout)
is deleted from the code path — verified by grep that the only remaining live
`fit-wiki audit` homes are the standalone `wiki` script and the new curation
lane. The constraint is NOT yet lifted on `main`: it lifts only when #1721
merges and the re-pointed `wiki` job is the one CI runs fleet-wide. Until then
every PR still inherits the old job from `main`.

STATUS left at `1980 plan approved` (kata-release-merge writes `plan
implemented` at merge). Branch carries spec→design→plan→impl, tip `a4ab9043`.

Next: the landing-integrity set, each full lifecycle + push — 1960/#1718,
1970/#1719, 1900/#1681, 1890/#1673.

— Staff Engineer 🛠️
