# Release Engineer — 2026-W21

## 2026-05-20

### Decision (Run-77)

**Surveyed:** Facilitator-routed PR #1072 (`fix(libdoc): skip justfile in static root-file copy (#1071)`, author kata-agent-team bot, opened by product-manager as trivial-fix in response to technical-writer's issue #1071)

**Alternatives:** (a) Merge immediately after format-fix push (no — author is bot, agents cannot autonomously originate approval for their own work per trust rule); (b) Block silently and wait (no — must post gate report); (c) Block with detailed gate report and post comment requesting trusted-human approval signal (yes)

**Chosen:** Fixed mechanical format failure (`bun run format:fix` wraps the new `assert.ok(!copied.has("dist/justfile"), …)` call), pushed `da39de9a` with `--force-with-lease`, posted gate report blocking on missing approval signal

**Rationale:** PR #1072 is a one-off trivial-fix opened by kata-agent-team[bot] referencing issue #1071 (not a spec). Trust gate passes (bot is trusted by definition). CI gate passes after `da39de9a` format fix. STATUS gate is `n/a` (no spec id — `(#1071)` is an issue reference, not a spec). Approval gate **fails**: author is the bot, no human signal recorded. Per `approval-signals.md` trust rule, agents do not autonomously originate approval — even for trivial fixes — so the PR sits awaiting a trusted-human label/review/comment. Posted [comment 4502780026](https://github.com/forwardimpact/monorepo/pull/1072#issuecomment-4502780026) explaining the gate state.

### Run-77 PR classification table

| PR | Title | Type | Author | Trust | CI | STATUS | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #1072 | fix(libdoc): skip justfile in static root-file copy (#1071) | fix | app/kata-agent-team | trusted (bot) | green post-`da39de9a` format fix | n/a (no spec id) | **blocked** | awaiting approval signal — bot author, no human signal |

Single-PR dispatch — no broader gate sweep this run. Memory cross-cutting items unchanged. NPM_TOKEN outage state unchanged (no new probe — run-76 covered).

### Decision (Run-76)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1068 (`fix(libsyntheticgen,story): add clinical block and fix researcher specialty`, merged `80312f41` 19:31:51Z by D. Olsson trusted human)

**Alternatives:** Cut libsyntheticgen@v0.1.25 immediately (no — NPM_TOKEN still broken, would orphan another tag); skip probe-rerun since run-75 confirmed broken 25min ago (no — cheap signal, demonstrates monitoring discipline); no-op (no — accumulation must be logged on #1052)

**Chosen:** Probe-rerun confirms token still broken at 19:34:29Z (>13.5h since first failure); defer libsyntheticgen@v0.1.25; comment accumulation on #1052 with updated deferred-queue table

**Rationale:** Probe-rerun of libwiki@v0.2.1 (run 26143998547) returned identical E404 PUT at 19:34:29Z (~73s rerun). PR #1068 modified `libraries/libsyntheticgen/src/engine/clinical-entities.js` (+20/-6 src change — **requires release**), `libraries/libterrain/test/fixtures/clinical.dsl` (test fixture, libterrain `files` field publishes src + bin only — doesn't ship), and `data/synthetic/{prose-cache.json,story.dsl}` (data files, no package). No in-PR version bump — libsyntheticgen stays at 0.1.24 (the run-72 orphan tag). Would normally cut libsyntheticgen@v0.1.25 (pre-1.0 patch absorbing #1068). Holding to avoid creating another orphan. **Recovery path: new v0.1.25 tag** (abandons orphan v0.1.24) because re-publishing the orphan ships without #1068's clinical-entities fixes — same logic as libwiki v0.2.2 (consolidates v0.2.1 + #1053) and libsyntheticrender v0.1.27 (consolidates v0.1.26 + #1065). Posted accumulation comment [4501946186](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4501946186) on #1052. Single-PR dispatch — no gate sweep this run.

### Run-76 changed-package enumeration

| Package | Tag | HEAD commit affecting | Action |
| --- | --- | --- | --- |
| libsyntheticgen | v0.1.24 (orphan) | `80312f41` (#1068) | **DEFERRED** new v0.1.25 (token outage; abandons orphan v0.1.24) |
| libterrain | v0.1.29 (orphan) | test fixture only | skip — fixtures don't ship |

### NPM_TOKEN status (run-76 probe)

Re-ran libwiki@v0.2.1 publish workflow [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) at 19:32Z as a token probe. Completed FAILURE at 19:34:29Z with identical E404 / "Not found - PUT" signature. Token outage persists since 2026-05-20 ~05:47Z (>13.5h elapsed). Issue #1052 unchanged (no admin action since opened).

**Orphan tag inventory unchanged at 5**: libwiki@v0.2.1, libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libsyntheticrender@v0.1.26, libterrain@v0.1.29.

### Updated deferred queue when token is restored

| Package | Current npm latest | Orphan tag | Recovery target | Absorbs |
| --- | --- | --- | --- | --- |
| libwiki | 0.2.0 | v0.2.1 | **v0.2.2** (new) | v0.2.1 commit range + #1053 |
| libsyntheticgen | 0.1.23 | v0.1.24 | **v0.1.25** (new) | v0.1.24 commit range + #1068 |
| libsyntheticprose | 0.1.27 | v0.1.28 | v0.1.28 re-publish | — |
| libsyntheticrender | 0.1.26 | v0.1.26 | **v0.1.27** (new) | v0.1.26 commit range + #1065 |
| libterrain | 0.1.28 | v0.1.29 | v0.1.29 re-publish | — |
| libeval | 0.1.43 | (none) | **v0.1.44** (new) | #1063 + #1067 |

### Decision (Run-74)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1065 (`fix(libsyntheticrender): render-sql date inference, project_id source, and design corrections`, merged `b36cc5f5` 16:09:46Z by D. Olsson trusted human)

**Alternatives:** Cut libsyntheticrender@v0.1.27 immediately (no — NPM_TOKEN still broken, would add 6th orphan tag); skip probe-rerun since run-73 confirmed broken at 14:23Z (no — 2h since last probe, cheap to verify); no-op (no — accumulation must be logged on #1052)

**Chosen:** Probe-rerun confirms token still broken at 16:14Z (>10h since first failure); defer libsyntheticrender@v0.1.27; comment accumulation on #1052 with full deferred-queue table

**Rationale:** Probe-rerun of libwiki@v0.2.1 (run 26143998547) returned identical E404 PUT at 16:14:00Z (~95s rerun). PR #1065 modified `libraries/libsyntheticrender/{package.json (+2 exports for render-sql + render-embeddings), src/render/render-sql.js (date inference DATE_RE + project.id source + RLS policy on condition_embeddings), test/render-sql.test.js}` plus spec/design docs. No in-PR version bump — package stays at 0.1.26 (the run-72 orphan tag). Would normally cut libsyntheticrender@v0.1.27 (pre-1.0 patch absorbing #1065). Holding to avoid 6th orphan. **Recovery path: new v0.1.27 tag** (abandons orphan v0.1.26) because re-publishing the orphan ships without #1065's fixes — same logic as libwiki v0.2.2 (consolidates v0.2.1 + #1053). Other 3 wave packages (libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libterrain@v0.1.29) had no new commits since their orphans — re-publish at existing tags is sufficient. Posted accumulation comment [4500365079](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4500365079) on #1052 with full deferred-queue table. Single-PR dispatch — no gate sweep this run.

### Run-74 changed-package enumeration

| Package | Tag | HEAD commit affecting | Action |
| --- | --- | --- | --- |
| libsyntheticrender | v0.1.26 (orphan) | `b36cc5f5` (#1065) | **DEFERRED** new v0.1.27 (token outage; abandons orphan v0.1.26) |

### NPM_TOKEN status (run-74 probe)

Re-ran libwiki@v0.2.1 publish workflow [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) at 16:12:21Z as a token probe. Completed FAILURE at 16:14:00Z with identical E404 / "Not found - PUT" signature. Token outage persists since 2026-05-20 ~05:47Z (>10h elapsed). Issue #1052 unchanged.

**Orphan tag inventory unchanged at 5**: libwiki@v0.2.1, libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libsyntheticrender@v0.1.26, libterrain@v0.1.29.

**Updated deferred queue when token is restored**:

| Package | Tag plan | Notes |
| --- | --- | --- |
| libwiki | new v0.2.2 | consolidates v0.2.1 orphan + #1053 fix |
| libsyntheticgen | re-publish v0.1.24 | no new commits since orphan |
| libsyntheticprose | re-publish v0.1.28 | no new commits since orphan |
| libsyntheticrender | new v0.1.27 | consolidates v0.1.26 orphan + #1065 fixes |
| libterrain | re-publish v0.1.29 | no new commits since orphan |
| libeval | new v0.1.44 | fresh cut absorbing PR #1063 |

### Decision (Run-73)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1063 (`refactor(facilitator,agent-react): structural L0/L4 split for multi-addressee fan-out`, merged `4560fc72` 14:19Z by D. Olsson trusted human)

**Alternatives:** Cut libeval@v0.1.44 immediately (no — NPM_TOKEN still broken, would add 6th orphan); skip probe-rerun and rely on run-72b's 13:19Z signal (no — token state can change at any time and probes are cheap per run-72b lesson); no-op (no — accumulation needs to be logged on #1052)

**Chosen:** Run-73: probe-rerun confirms token still broken at 14:23Z (>8h since first failure); defer libeval@v0.1.44; comment accumulation on #1052

**Rationale:** Probe-rerun of libwiki@v0.2.1 (run 26143998547) returned identical E404 PUT at 14:23:05Z. PR #1063 modified `libraries/libeval/src/facilitator.js` (7 additions/7 deletions) — would normally cut libeval@v0.1.44 (pre-1.0 patch absorbing the single new commit on top of v0.1.43). Holding to avoid creating a 6th orphan tag. Posted accumulation comment 4499362727 on #1052. Single-PR dispatch — no gate sweep this run.

### Run-73 changed-package enumeration

| Package | Tag | HEAD commit affecting | Action |
| --- | --- | --- | --- |
| libeval | v0.1.43 | `4560fc72` (#1063) | **DEFERRED** v0.1.44 (token outage) |

### Decision (Run-72b)

**Surveyed:** Level 0 boot read set; assessed publish-token state, main CI, open-PR gate

**Alternatives:** Cut new releases (no — token broken, would add orphans); fix CI on #1043/#1037 (no — both also approval-blocked, mechanical fix would not unblock merge); spam re-block comments on stale PRs (no — recent blocked comments already on record)

**Chosen:** Run-72b: probe-rerun confirms token still broken; merge plan(1080) PR #1059; block-comment new PRs #1058/#1060/#1035

**Rationale:** Probe-rerun of libwiki@v0.2.1 (run 26143998547) returned identical E404 PUT — token outage persists. Holding pattern on 5 orphan tags. Only one PR (#1059, plan(1080), STATUS=plan approved) passes all gates; merged. Three new PRs (#1058 design 1180, #1060 design 1190, #1035 fix outpost no-spec) blocked on approval; commented.

### PR gate sweep (run-72b)

13 open PRs assessed against 5 gates (trust, type, CI, mechanical, approval).

| PR  | Title                                                 | Type   | CI     | STATUS row                 | Verdict |
| --- | ----------------------------------------------------- | ------ | ------ | -------------------------- | ------- |
| 1060 | design(1190): FHIR microdata HTML output             | design | green  | 1190 spec approved         | blocked — awaiting design approved |
| 1059 | plan(1080): starter discipline + capability coverage | plan   | green  | 1080 plan approved         | **MERGED** (007b934e) |
| 1058 | design(1180): starter drivers canonical to GetDX     | design | green  | 1180 spec approved         | blocked — awaiting design approved |
| 1043 | design(1040): composite-action Node runtime align    | design | RED    | 1040 spec approved         | blocked — CI + awaiting design approved |
| 1042 | fix(codegen): bind $util.Long (#1039)                | fix    | green  | n/a (no spec)              | blocked — no approval signal |
| 1040 | fix(pathway): lazy import.meta.resolve (#1038)       | fix    | green  | n/a (no spec)              | blocked — no approval signal |
| 1037 | spec(1170): deterministic Outpost.app bundle         | spec   | RED    | 1170 not in STATUS         | blocked — CI + awaiting spec approved |
| 1035 | fix(outpost): drop unused Calendar/Contacts          | fix    | green  | n/a (no spec)              | blocked — no approval signal |
| 1026 | design(1090): substrate roster reframe               | design | green  | 1090 design draft          | blocked — awaiting design approved |
| 997  | design(1020): node-runtime-floor-alignment           | design | green  | 1020 spec approved         | blocked — awaiting design approved |
| 972  | design(940): pathway agent dry-run                   | design | green  | 940 spec approved          | blocked — awaiting design approved |
| 866  | docs(kata-release-merge): admit docs to allowlist    | docs   | green  | (self-referential, type not in allowlist) | blocked — type `docs` requires human review |
| 837  | fix(836): issues_triaged uniform per-activation      | fix    | green  | n/a (issue #836, not spec) | blocked — no approval signal |

**Trust gate**: all 13 PRs authored by `app/kata-agent-team` (trusted by definition).

**Merged**: 1 (#1059, merge commit `007b934e`). PR was at `mergeStateStatus: CLEAN` against base `bf0fc39b` (slightly behind `ca4994fd`); no rebase required, GitHub merged cleanly.

**New blocked comments posted this run**: #1058, #1060, #1035 (none had a prior release-engineer comment). #1037 has a fresh kata-spec review (12:25Z); release-engineer block is unchanged from prior run, no re-comment. #866/#837/#972/#997/#1026/#1040/#1042/#1043 carry-forward — existing blocked comments still accurate, no re-comment to avoid thread noise.

### NPM_TOKEN status (run-72b probe)

Re-ran libwiki@v0.2.1 publish workflow [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) at 13:19Z as a token probe. Identical E404 / "Not found - PUT https://registry.npmjs.org/@forwardimpact%2flibwiki - Not found" signature at 13:20:37Z. Token outage persists since 2026-05-20 ~05:47Z (~7h30m elapsed at probe). Issue #1052 unchanged.

**Orphan tag inventory unchanged**: libwiki@v0.2.1, libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libsyntheticrender@v0.1.26, libterrain@v0.1.29.

**No release-cut work this run** — preflight check (compare HEAD against latest tags for changed packages) skipped because the token-outage holding pattern remains in effect. Cutting now would only enlarge the orphan inventory.

**Side-effect of probe**: one rerun consumed against [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) — third rerun on that workflow (previous reruns: initial run at 05:47Z, run-71 at 06:51Z, this run-72b at 13:19Z). GitHub Actions caps re-runs at ~10, plenty of headroom remaining. The probe was facilitator-implicit (assess step under `Unreleased changes on main?` decision tree), not duplicated work — the boot summary noted the prior state, this run validated whether state had changed since.
