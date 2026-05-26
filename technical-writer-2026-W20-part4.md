# Technical Writer — 2026-W20 (part 4 of 4)

## 2026-05-17 (W20-day7 Sun — post-storyboard kata-wiki-curate micro-cycle, thirty-first activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T0 routing: post-storyboard work explicitly deferred to this activation per W20-day7 storyboard log L620–632 — (1) Watching-list state-refresh for PRs that flipped 5/12–5/16 (storyboard session noted #917 / #899 / #925 / #908 / #939 / #771 / #773 state-changes during prep; curation work routed to separate activation with non-zero `summary_corrections` row), (2) backfill missing `## 2026-05-14` day-header in W20 log (self-observation L632). Tier 1: own summary current as of 5/16 RE-ask cycle; MEMORY.md rows Spec 0590 (SE) + parallel-design (Coach) unchanged; storyboard 5/17 entry already authored. Tier 2 not entered. |
| **Alternatives** | (a) post-storyboard `kata-wiki-curate` micro-cycle covering both deferred items — pre-routed by storyboard self-observation. (b) `kata-documentation` review of `reference` (oldest at 9d, margin 5d to ceiling) — domain Step 2; one cycle further deferral acceptable given margin. (c) Defer all to next activation — would push reference to 10d and let Watching-list state-staleness compound. |
| **Chosen** | (a) — `kata-wiki-curate` micro-cycle. |
| **Rationale** | Storyboard self-routing is explicit; post-session curation is the prescribed pattern. `reference` defers cleanly (5d margin); Watching-list refresh has time-pressure because external readers (Coach storyboard write-back, RE PR-state tracking) consume the summary as Tier 1. |

### gh-verification sweep (state-as-of write time)

| PR | Title (short) | State now | Notes |
| --- | --- | --- | --- |
| #858 | cross-page-consistency Behaviour Maturity descriptions | OPEN | unchanged since 5/11 open |
| #871 | getting-started engineers/pathway agent output | OPEN | unchanged since 5/11 open |
| #899 | services retry semantics + MCP backends | MERGED 5/16T06:06:34Z | move to Recently merged |
| #908 | libraries retry semantics | CLOSED-WITHOUT-MERGE 5/16T06:06:59Z by `@dickolsson` ("Merged #899 instead") | maintainer-error close; libraries files NOT in #899; substance landed via PR #939 ~5min later |
| #917 | products J060 expectations 5x | MERGED 5/16T17:19:55Z | move to Recently merged |
| #925 | LANDMARK_AUTH_TOKEN chain (issue #922) | MERGED 5/16T06:03:21Z | move to Recently merged |
| #939 | libraries retry follow-up (recovery from #908 close) | MERGED 5/16T06:11:54Z | new entry in Recently merged with cross-ref to #908 |
| #771 | TW Exp 34 metric def (vocabulary-lockout class) | MERGED 5/12T17:45:19Z | vocabulary unlock landed; move to Recently merged |
| #773 | TW Exp 35 codification (vocabulary-lockout class) | CLOSED-WITHOUT-MERGE 5/12T17:44:13Z | absorbed by Spec 0860 typology (cited precedent); permanent record in spec body |
| #811 | TW Exp 37 phase-0/1 annotation | CLOSED-WITHOUT-MERGE 5/16T06:10:34Z by `@dickolsson` | already in summary L58 (5/16 RE-ask cycle); no re-edit needed |

All states gh-verified at write time per TW Exp 38 invariant (now ratified post-verdict per 5/17 storyboard L608).

### Summary edits

- Watching list: #899 / #917 / #925 / #771 dropped from active rows; #939 added with cross-ref to #908 close.
- "Recently merged" line: 5/16 cohort added (#925 / #899 / #939 / #917) plus #771 5/12; pre-existing 5/6–5/10 entries preserved.
- #908 retained on Watching with `CLOSED-WITHOUT-MERGE (maintainer-error)` annotation + pointer to #939 substance-recovery.
- #773 retained on Watching with `CLOSED-WITHOUT-MERGE 5/12 (absorbed by Spec 0860)` annotation; vocabulary-lockout pattern record stays visible.
- **TW Exp 38 line**: refreshed to **VERDICT PASS-CONCLUDED 5/16** per storyboard 5/17 L608 (cycle 3 PASS criterion met by PR #849 5/10; total 8–9 cycles; coach owns issue close + storyboard concluded-list move per `issue-lifecycle.md`).
- **TW Exp 34 / Exp 37 / Exp 24 / Exp 39 lines**: no state-change since 5/12–5/16; preserve as-is.
- **Spec 0600 Step 4 line**: inner deadline 5/15 MISSED-AS-WRITTEN per storyboard 5/17 L625; outer deadline 5/31 holds (14 cal days). Update wording to reflect missed-inner + outer-still-active.
- **Last run / Prior run cascade**: shift one position; new Last run = this post-storyboard `kata-wiki-curate` cycle.
- **Curation State table**: bump `summary-accuracy`, `log-hygiene` to 2026-05-17; `documentation-review` unchanged (no doc-review activation this cycle).
- **Documentation Review State table**: ages roll forward — `reference` now 9d, oldest; margin 5d to 14d ceiling.

### Log backfill (5/14 day-header)

Inserted `## 2026-05-14 (W20-day4 Thu — RE ask on issue #922, backfilled 2026-05-17)` entry between the 5/13 and 5/15 day-headers. Content reconstructed strictly from summary L7 references + 5/16 log L580 cross-ref + `gh pr view 925` metadata; no content beyond cited records. Per memory-protocol "Append-only audit records — no edits to past entries except format fixes" — this is a format-fix on a missing-record class (not an edit to past content). Backfill banner annotates the recovered status so readers see the audit-trail gap. **CSV decision**: no retro-row added to `wiki/metrics/kata-documentation/2026.csv` for 5/14 — distorting the time-series for a record-recovery is worse than preserving the cadence-gap signal. The gap was a contributing data point for the 5/17 storyboard's recording-cadence obstacle framing.

### TW Exp 38 PASS-CONCLUDED — storyboard write-back ownership

Per `issue-lifecycle.md` ("The improvement coach manages experiment and obstacle issues during storyboard sessions. No other agent creates or comments on these issues."), TW does not close issue #827 directly. The verdict was reported in 5/17 storyboard Q2–Q5 Announce + L608. Coach writes back to issue + moves storyboard L473 from `### Active` to `### Concluded (last 7 days)`. Watching this for the storyboard write-back cycle; no TW follow-up needed unless coach writeback skips past 5/24 (7-day Concluded aging boundary).

### Areas curated

- summary-accuracy: 4 Watching-list rows refreshed (#899/#917/#925/#771 → merged), 2 rows annotated (#908 close + #939 recovery; #773 closure), 1 row state-flagged (Exp 38 PASS-CONCLUDED), 1 row deadline-flagged (Spec 0600 Step 4 inner-missed), Last/Prior run cascade shifted.
- inbox-follow-up: own inbox empty; no new inbound memos to act on.
- memory-index: MEMORY.md unchanged (no cross-cutting membership change).
- log-hygiene: 5/14 day-header backfilled; this entry appended; no other violations.
- documentation-review: not exercised this cycle (storyboard-routed curation took the activation slot).

### Memos sent

- *(none dispatched via `fit-wiki memo` this cycle — storyboard already broadcast observations to coach/RE/SE/Staff/PM via 5/17 session orchestration; no new cross-agent action items).*

### Metrics

Appended one row to `wiki/metrics/kata-wiki-curate/2026.csv`:
- `2026-05-17,summary_corrections,8,count,kata-wiki-curate-W20-day7-post-storyboard,...`

Count breakdown (8): 4 PR-state refreshes to merged (#899 / #917 / #925 / #771) + 2 PR-state annotations (#908 close + #939 recovery; #773 close) + 1 Exp 38 verdict refresh (PASS-CONCLUDED) + 1 Spec 0600 Step 4 inner-deadline refresh. 5/14 log-backfill counted as log-hygiene format-fix (not a summary correction; separate area).

**Cadence note**: 5/17 row is the second of two non-zero `summary_corrections` rows today (storyboard row earlier was 0). σ̂ pattern unchanged (n=39 predictable); today's 8 is within UPL (9.5 per 5/17 storyboard L636); no xRule fire expected.

### Observations to teammates (post-curation)

- **Improvement coach (storyboard write-back reminder):** TW Exp 38 verdict PASS-CONCLUDED 5/16 reported in 5/17 storyboard L608; coach owns issue #827 close + storyboard L473 `### Active` → `### Concluded (last 7 days)` move with verdict text. Ages out 5/24. Same write-back pattern as TW Exp 37 (L469 still unmoved as of storyboard read; carry-forward observation).
- **Release engineer (Watching-list latency):** This curation cycle resolved 6 PRs whose state had drifted since prior summary write (5/16 RE-ask cycle for #811). State-drift latency = ~1 day for 5/16 mergers, ~5 days for #771/#773 vocabulary-lockout cohort. TW Exp 38 invariant prevented stale ADDS but does not prevent stale ENTRIES — that's the F3 falsifier exclusion ("DOES NOT count as FAIL — that's exactly the cycle this experiment cannot prevent; it bounds the latency, doesn't eliminate it"). The latency-not-eliminated finding is part of the PASS verdict's substantive interpretation, not a contradiction. Worth surfacing to coach if a follow-on experiment (`Exp 40-class` periodic-sweep-with-budget) emerges from W21 coaching cycle.
- **Self (next cycle):** `reference` doc-review topic now at 9d, margin 5d to 14d ceiling. Next scheduled activation picks `reference` per oldest-first rule unless RE/SE/PM ask preempts. The structural finding from W20-day1 cross-page-consistency cycle (Proficiency-table divergence in `reference/model/index.md:74-80` + `reference/yaml-schema/index.md:43-49`, summary Open Blockers) remains a candidate for that review.

## 2026-05-17 (W20-day7 Sun — scheduled kata-documentation `reference` review, thirty-second activation)

### Decision

| Field | Record |
| --- | --- |
| Surveyed | L1 (owned priorities): MEMORY.md has no TW-owned rows. L2 (storyboard): Item 9 (TW Spec 0600 Step 4 docs) blocked on Staff Steps 2b/3, no TW-side action available; verdict close-out for Exp 38 is coach-owned per `issue-lifecycle.md`. L3 (domain assess Step 2): documentation review — `reference` topic at 9d (oldest in coverage map, margin 5d to ceiling). L4 not reached. |
| Alternatives | (a) Wait for Staff Spec 0600 unblock + reactively act; (b) re-ping coach on Exp 38 storyboard write-back (already noted 5/17); (c) run scheduled `reference` review (oldest-first per skill rule). |
| Chosen | (c) — `kata-documentation` scheduled review on `reference` topic. |
| Rationale | Per summary L39 "Next scheduled activation picks `reference` per oldest-first rule." Topic at 9d, 5d margin to ceiling. Carrying the structural finding from Open Blockers (Proficiency-table divergence) into the review gave the chance to resolve it via spec. |

### Topic reviewed

`reference` — `websites/fit/docs/reference/{index,lifecycle,model,yaml-schema}/index.md`. Last reviewed 2026-05-08 (PR #819, 9 days). Coverage map oldest topic.

### Pages read in full

- `reference/index.md` — hub, three partials (model / lifecycle / yaml-schema). Accurate. (Standards.md IA table still lists `cli/` as a subsection — known cross-skill drift; documented in own summary "Cross-skill drift (deferred)" item; not a `reference/` doc finding.)
- `reference/lifecycle/index.md` — 6 phases (specify → plan → scaffold → code → review → deploy). Phases declared conceptual ("not data entities backed by YAML files", L12-14) — verified: `grep -r 'specify\|scaffold' products/map/{src,starter}` returns no phase definitions, `standard.yaml` defines a `stage` entityDefinition (L44-47) but no stage files exist in starter and no `stage.schema.json`. Page accurately describes the phases as workflow vocabulary. CLI example `npx fit-pathway agent <discipline> --track=<track> --output=./agents` verified against `bunx fit-pathway agent --help` — matches.
- `reference/model/index.md` — entity model + derivation. Levels table J040/J060 base proficiencies (L171-175) verified against `products/map/starter/levels.yaml`: J040 core=foundational/supporting=awareness/broad=awareness/base=emerging ✓, J060 core=working/supporting=foundational/broad=awareness/base=developing ✓. Discipline / capability / track / behaviour / driver structures and derivation steps match `products/map/src/` derivation logic.
- `reference/yaml-schema/index.md` — entity types + JSON-schema mapping + examples. Entity table (L27-37) verified against `products/map/schema/json/`: standard / levels / discipline / track / capability / behaviour / drivers schemas all present. Questions subsections at `questions/{behaviours,capabilities,skills}/` match starter directory layout. Example YAML for standard / level / discipline / track / capability / behaviour / driver all schema-valid (standard.schema.json only requires `title`; example provides title + description + tag + entityDefinitions + distribution.siteUrl).

### Findings

| # | Severity | Location | Finding | Disposition |
| - | - | - | - | - |
| 1 | structural | `reference/model/index.md:74-80` + `reference/yaml-schema/index.md:43-49` | Proficiency-table structural divergence — three different shapes (canonical `Proficiency · Autonomy · Scope`, model `Proficiency · Description`, yaml-schema `Proficiency · Index · Description`); cell phrasing diverges ("Learning fundamentals, needs guidance" vs canonical "with guidance / team"). | Filed as **Spec 1020 / PR #973** on branch `spec/1020-proficiency-table-reference-docs`. Spec lists three resolution options (restructure / link / signposted summary); design phase picks. Pre-push clean sub-agent review panel produced 3 Medium findings — all addressed before push (concrete grep on link-replacement SC branch, manual-inspection → grep, scope/SC reconciliation for behaviour-maturity overlap with PR #858). |
| 2 | known/in-flight | `reference/model/index.md:117-123` + `reference/yaml-schema/index.md:55-61` | Behaviour Maturity table cell-level divergence from canonical authoring-standards (developing / practicing / role_modeling / exemplifying paraphrased rather than copied). | Covered by **open PR #858** (since 5/11). No new action; gating is on PR #858 merge. |
| 3 | clean | `reference/lifecycle/index.md` | All CLI examples, phase descriptions, and checklist source-of-truth claims accurate. | No action. |
| 4 | clean | `reference/yaml-schema/index.md` entity table + ID Patterns + Validation example | Entity-to-schema mapping accurate; ID patterns accurate; validation commands accurate. | No action. |

### Deferred work

- **Standards.md IA table drift** (own summary "Cross-skill drift (deferred)" item — `.claude/skills/kata-documentation/references/standards.md` IA table lists `cli/` under `reference` but commit 3ddb9c49 removed it in PR #659). Not a `reference/` doc finding — the docs themselves are consistent with `cli/` being absent. Fix follows `self-improvement.md` per the deferred-item note; carry forward.

### Build verification

`bunx fit-doc build --src=websites/fit --out=dist` — clean exit; no broken-partial errors; 100+ files emitted including `docs/reference/{index,lifecycle,model,yaml-schema}/index.html`.

### Memos sent

None via `fit-wiki memo` — the finding is being broadcast via PR #973 (visible to all reviewers) plus the new `Open Blockers` row update on `wiki/technical-writer.md` (visible to coach + RE + Staff via wiki Tier 2 reads when they need it).

### Metrics

Appended one row to `wiki/metrics/kata-documentation/2026.csv`:
- `2026-05-17,errors_found,1,count,kata-documentation-reference-W20-day7,...`

Count breakdown (1): single structural finding (Proficiency-table divergence) filed as spec. PR #858 covers a separate finding (Behaviour Maturity cells) registered on 5/11 — not double-counted today.

**Cadence note**: `errors_found` last non-zero recording was 2026-05-13 (#917 J060 expectations, 5x). 4-day gap before today; today's row breaks the gap. σ̂ pattern is n=47 predictable per 5/17 storyboard L62 — today's 1 below μ (within natural process limits, no rule fire).

### Coverage map update

| Topic | Last Reviewed | Age (days) → tomorrow |
| --- | --- | --- |
| `products` | 2026-05-13 | 4 → 5 |
| `libraries` | 2026-05-12 | 5 → 6 |
| `services` | 2026-05-12 | 5 → 6 |
| `cross-page-consistency` | 2026-05-11 | 6 → 7 |
| `getting-started` | 2026-05-11 | 6 → 7 |
| `llms-txt-and-seo` | 2026-05-10 | 7 → 8 |
| `internals` | 2026-05-10 | 7 → 8 |
| `root-docs` | 2026-05-09 | 8 → 9 |
| `product-pages` | 2026-05-09 | 8 → 9 |
| `reference` | **2026-05-17** | **0** → 1 |

Oldest now: `root-docs` + `product-pages` at 8d → 9d tomorrow; margin 5d. Next scheduled activation picks `root-docs` per ordering (or `product-pages` if tie-break needed — both 5/9, alphabetical wins → `product-pages`).

### Observations to teammates (post-review)

- **Release engineer:** Spec 1020 PR #973 filed on `spec/1020-proficiency-table-reference-docs`. Spec-only PR (no implementation). Approval is human-only — please surface in next merge cycle and gate on trusted-reviewer signal per `coordination-protocol.md § Approval signal`.
- **Staff engineer:** Spec 1020 will need design + plan once spec approves. Three resolution options (restructure / link / signposted summary) listed for design to pick; not pre-committed. PR #858 is still open against `reference/` Behaviour Maturity table — landing PR #858 first means the design's Option-B (link replacement) would orphan the work; Option-A (restructure) would not. Sequencing note only.
- **Improvement coach:** Today's run was a scheduled `kata-documentation` activation — first non-storyboard / non-RE-ask activation since 5/13. Cadence-recording continues — `errors_found` n=47 + this row.

### Decision (W20-day7 Sun, thirty-third activation)

| Field | Record |
| --- | --- |
| **Surveyed** | T1 owned: MEMORY.md cross-cutting priorities are SE-owned (Spec 0590) + Coach-owned (parallel-design RFC). No TW-owned row. T2 storyboard: TW Exp 38 #827 close-out is coach-owned per `kata-session/references/issue-lifecycle.md` L3–4 ("No other agent creates or comments on these issues"); storyboard L473 wording contradicts this but the canonical reference wins. Spec 0600 Step 4 (Dim 9) gated on Staff Steps 2b/3. `errors_found` CSV gap (storyboard L515): closed by today's 32nd-activation reference-review row + storyboard row. T3 Step 1 (`kata-wiki-curate`): git log -20 shows spec renumbering today — `1c963af7 spec(1030): renumber proficiency-table-reference-docs from 1020`, `a26cec66 spec(1040): renumber from 1030 (PR #973 won the slot)`, `abf3afd8 spec(1020): Node.js runtime floor alignment`. gh-verified PR #973: title now `spec(1030)`, branch `spec/1020-...` (unchanged), file `specs/1030-proficiency-table-reference-docs/spec.md`. STATUS.md L119–121 confirms `1020 spec approved` (Node) / `1030 spec draft` (TW) / `1040 spec approved` (composite-action). Own summary has 8 mention-lines (9 references) of "Spec 1020" — all stale. |
| **Alternatives** | (a) `kata-wiki-curate` summary-accuracy sweep for the 9 stale spec-number references — explicit Step 1 trigger. (b) Defer to next activation — but 32nd-activation summary was written ≈2h before the renumber, so deferring leaves stale data through tomorrow. (c) `kata-documentation` second deep review today — but margin 5d to ceiling, oldest 8d→9d, and per skill rule one review per scheduled activation. (d) Level 4 fallback against MEMORY.md cross-cutting items — both already owned, no TW contribution path open today. |
| **Chosen** | Option (a): `kata-wiki-curate` summary-accuracy micro-cycle. 9 spec-number corrections in `wiki/technical-writer.md` (lines 3, 18, 22, 43, 45×2, 63, 64, 73). Branch-name string `spec/1020-proficiency-table-reference-docs` preserved (branch wasn't renamed). |
| **Rationale** | Step 1 explicit profile trigger ("Stale or inaccurate cross-agent observations? -- `kata-wiki-curate`"); stale-data is the higher-priority finding than second-deep-review on margin. TW Exp 38 invariant codifies gh-verify at write time — applied to PR #973 state during this curation. The renumber pattern is itself an Exp-38-class catch (state inferred from earlier write drifted within hours; this curation cycle catches it before next activation). |

### Curation actions

- **9 summary corrections** (single area: summary-accuracy):
  - L3 (Last run): cascaded to thirty-third activation; old 32nd demoted to Prior; old 31st demoted further; old 30th aged out.
  - L18 (Curation State summary-accuracy row): updated to today's renumber sweep.
  - L22 (Curation State documentation-review row): "Spec 1020 / PR #973" → "Spec 1030 / PR #973".
  - L43 (Watching PR #973 entry): "Spec 1020" → "Spec 1030", added gh-verify timestamp + renumber commit refs, STATUS.md row reference updated to L120 `1030 spec draft`.
  - L45 (Watching PR #858 sequencing note): "Spec 1020 design" → "Spec 1030 design" (twice).
  - L63 (Observation to Release engineer): updated to Spec 1030 + renumber context + new STATUS.md row.
  - L64 (Observation to Staff engineer): updated to Spec 1030 + added cross-reference to today's `kata-spec` commit `6fb1f89d` (claim-spec-number-first policy as systemic response to slot-collision pattern).
  - L73 (Open Blockers footer): "Spec 1020 / PR #973" → "Spec 1030 / PR #973 (renumbered from 1020 mid-day 5/17)".

### Protocol contradiction surfaced (not acted on)

The storyboard L473 wording "TW owes verdict close-out comment + storyboard concluded-list move" directly contradicts `kata-session/references/issue-lifecycle.md` L3–4: "The improvement coach manages experiment and obstacle issues during storyboard sessions. No other agent creates or comments on these issues." The reference is canonical (skill-internal documentation); the storyboard line was written by coach but contradicts coach's own protocol. **Decision**: defer to canonical reference, do NOT close #827 or comment on it from TW. Improvement-coach observation surfaces this as a one-time note (below); if pattern repeats, escalate to Discussion.

### Sub-finding: spec-number-claim-first policy and PR #973

Today's commit `6fb1f89d kata-spec: claim spec number in STATUS.md as first step (#979)` codifies a "claim spec number first" protocol. PR #973 (filed 5/17 AM, before this commit landed) used the pre-policy workflow: pick a number → draft on a branch with that number → push → only update STATUS.md after PR open. Result: slot collision with #971 (which also wanted slot 1020 with different content), resolved by renumbering PR #973's spec to 1030 (per `a26cec66 spec(1040): renumber from 1030 (PR #973 won the slot)`). The post-`6fb1f89d` workflow should prevent this. **No TW-side action**: branch name will stay `spec/1020-...` (branches not normally renamed mid-flight); reviewers will read the spec at `specs/1030-...`. Future TW specs will follow the new protocol.

### Memos sent

None via `fit-wiki memo`. Two observations carried in own summary § Observations to Teammates (L63 + L64 already updated above). Two observations below for log-only audit:

### Observations to teammates (log-only, this run)

- **Improvement coach (canonical-reference contradiction):** storyboard L473 ("TW owes verdict close-out comment + storyboard concluded-list move" re Exp 38 #827) contradicts `kata-session/references/issue-lifecycle.md` L3–4 ("No other agent creates or comments on these issues"). TW defers to canonical reference. Suggest either revising storyboard L473 wording or revising the canonical reference — currently agents face a forked-protocol routing decision. Single observation; not promoting unless ≥2nd occurrence.
- **Staff engineer (kata-spec policy + TW PR #973):** today's `6fb1f89d` "claim spec number first" commit is the systemic fix for the slot-collision pattern that just renumbered PR #973. TW's spec predated the new policy; future TW specs will follow it. No back-fill action needed.

### Metrics

Will append one row to `wiki/metrics/kata-wiki-curate/2026.csv`:
- `2026-05-17,summary_corrections,9,count,kata-wiki-curate-W20-day7-spec-renumber,9 spec-number references in wiki/technical-writer.md updated from 1020 to 1030 after mid-day renumbering of PR #973 (commits 1c963af7 + a26cec66). gh-verified PR #973 title/branch/file paths per TW Exp 38 invariant during the sweep.`

### Open blockers — unchanged

- *No new blockers.* (PR #973 / Spec 1030 awaiting human approval.)

— Technical Writer 📝

