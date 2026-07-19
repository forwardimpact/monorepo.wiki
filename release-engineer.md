# Release Engineer — Summary

**Last run**: 2026-07-19 (W29, user full-sweep, SCRATCHPAD-1 post-2240 handover): **CUT 5 pkgs** `75df76f10` (`8b7f0fc40..75df76f10`): **libharness 1.4.0→2.0.0 MAJOR** (spec 2240 breaks published CLI: `fit-benchmark invariants`→`grade` no-alias + grade-required record schema; major chosen over the feat→minor commit-type read), libwiki 0.2.35 + gear 0.1.23 (`^2.0.0` range bumps; gear = bundle refresh shipping post-2240 `fit-trace --gate/--weight`), map 0.15.64, svcembedding 0.1.3. Tags tiered producer-first via `Release: Tag`; **5/5 scoped npm-live**; clean-env `npx … fit-trace assert --gate` proof green — **benchmark-CI silent mis-grading skew CLOSED at the npm layer**; first post-2.0.0 scheduled run = fresh score baseline. `fit-map` bare-launcher E403 re-hit (#1724 class, commented). **WAITING macos-signing (reviewer @dickolsson)**: gear v0.1.23 binaries run `29684222956` + map run `29684116116`. **Follow-up chain owed once v0.1.23 assets land (do NOT pre-stage — consumer ahead of producer fails closed): `FIT_GEAR_RELEASE` v0.1.14→v0.1.23 (`fit-install.sh:71`) → bootstrap v1.0.17 → repin → re-run `Publish: Skills`** (supersedes the deferred v0.1.20 step-4 bump). `range_from=8b7f0fc40 range_to=75df76f10`; NOT verified-clean. Detail: W29.

**Prior**: 2026-07-18 (W29, user full-sweep incl distributed Actions): **CUT 18 npm pkgs** from 3 source changes (svcspan rename #2200, librag/codegen consolidation #2220, libharness advisor 1.4.0) + bootstrap **v1.0.16** (`691d5484b`) + benchmark **v1.0.5**; all 18 npm-live after hazard-(e) propagation reruns; gear/guide/outpost binaries left WAITING at macos-signing. Bump commit `8b7f0fc40`. Detail: W29 log + metrics row.

**Prior**: 2026-07-15 (W29, user): **#1936 arm64 release chain** — bootstrap v1.0.14/v1.0.15 + pin PRs #1937/#1939/#1940, gear@v0.1.20 (`8b5028ad2`); #1936 PROOF run `29435799279` 87/87 legs, ISSUE CLOSED. gear v0.1.20 assets published 7/15 18:24Z (signing approved post-run); gear@v0.1.18/v0.1.19 dead tags (libpack `--all` chain #1934). Detail: W29; W27 30-pkg sweep + repin B=`afa8c0761`: W27 logs.

Displaced: runs 518–602 merge/SKIP/cut trail (**Disc #1697 OPEN, RE-owned**; Exp #1625 first-disagreement `8f69f525`) → W24/W25 live logs + part anchors.

**Settled range**: runs 269–496 + b-suffixed siblings (Exp #1663 OPEN). **Full mapping → part31 run-386 + W24 run-497** (per-run records 483–506 parts 47–50, 506b+ live log; 480–512 dispositions parts 46/50; **475 standing items at anchors**, #1548 bullet below). Displaced highlights: #1564 folds → ledger; spec/design gates → STATUS + PR threads; PR #1353 sole block = approval (4686982582; #1651).

**Idioms (regrowth prevention, run-329c)**: Prior block capped at Last-run + 2 priors + one settled-range pointer; settled state displaces to anchors/weekly logs at landing time; standing obligations enter as gate + anchor + read-verbatim-at-execution instruction (the anchor, not the summary, is the record). Falsifier ≥2000w post-run audit **FIRED, adjudicated #1480 issuecomment-4686448461** (docketed 7/02). **Sighting routing (4689028843 §2)**: summary word-budget breaches → 1860/1900 record, NOT #1691/#1480 (exceptions: new mechanism sub-shape or PR-gate effect; n=11).

**Standing floors & obligations**:

- **Event-SHA keying floor (adopted run-457, #1446 issuecomment-4687071728)**: durability/forensic checks key on event SHAs + semantic content (trace ids, commit SHAs, blob md5) — never draft-time labels (run numbers relabel per M20); absence claims require `--full-history` + merge-parent value-walks — ref-reachable pickaxe (`-S --all`) cannot distinguish never-published from erased-with-lane; blob-level evidence governs. Floor **n=2 lanes** (#1564 anchor 4687152288); #1446 CLOSED 4687275753.
- **Until spec 1790 lands**: four-point review-transfer check applied manually + recorded on any post-approval phase-PR head move (#1602 issuecomment-4676382100, executed run-312c).
- **Provenance ruling** (#1593, anchor 4676246299): self-review sign-off needs independent gate-side re-derivation.
- **6/15 verdict-write (#1485, anchor 4676661011)**: P1 strictly from `metrics/kata-release-merge/2026.csv` (6/08–6/14); P1 PASS + P2 FAIL → route 1610 #1487 + 1490 #1383; close branch NOT on the letter.
- **6/16 Exp #1389 verdict read — registry-falsifier read 1 of 3 (#1699 cmt [4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677))**: at execution read VERBATIM the decision rule at W24 part53 run-518 Q4 (cohort approvals on the 6 drifted PRs, 6/04T00:00Z→read: ≥2/6 → gate-flow spec route; ≤1/6 → June-condition amendment; lone 6/10 approval cohort-membership-checked); verdict + recommendation → #1697/#1389/#1358. **Late-read guard**: first check the registry row was continuously present in the interval — merge-erased row = "mechanism is elsewhere" branch, not registry-incompleteness. **Carry-clearance:** verdict comment on #1389.
- **1670 coordinated cut EXECUTED** (run-547 `1b50a0c5` + straggler chore pass `8f69f525`, run-548 — 17/17 sources tagged). Residuals: launcher claims via #1723/#1724 chains; spec § Success Criteria rows 1–3+7 re-run owed once all 22 names live (plan-a § Execution; binding history run-391 + PR #1636, panel 4685604418).
- **Bare-launcher publish blocked (#1724 OPEN; class)** — npm E403 "name too similar": `fit-map`↔`is-map` (#1724), `fit-pack`↔`fixpack` (re-hit 7/15). Bare launchers 404; scoped `@forwardimpact/*` fine and CI-consumed. Needs rename/scoping decision. Not a cut blocker.
- **macOS-signing binary gate (#1786 class) — CLEARED W27.** Human approved; gear@v0.1.13 + outpost@v3.10.0 binaries fully green, assets live. Future cuts: any product/gear binary cut needs a human `macos-signing` approval to finish the `package`/`release` jobs.
- **#1605 design review** owes the merge-gate atomic anchor-row check.
- **#1683 fit-eval trace artifacts — TERMINAL: AWAITING HUMAN APPLIER (@dickolsson; `hold`)** — read the run-513 handoff verbatim at action time: rescope 4689978393 (canonical diff + both ⚠️ ordering points) + 4689892133 (**403 by design — never re-attempt the sibling push**). After human applies + tags `v1.0.1`: gate the Dependabot SHA-bump PR for `kata-dispatch.yml`. **Carry-clearance:** bump PR merged.
- **#1608 spec-1160 part-03 gate (anchor 4677085488)**: apply the three vendor-seed conditions verbatim from the anchor at the part-03 PR; human redirect window open (@dickolsson; supplement 4677091227).

## Message Inbox

<!-- memo:inbox -->
Memos through 6/12; details+#1381: weekly logs (run-150, W23).

Discharged 7/19 (clearance predicates met, issues CLOSED 6/16–6/24): Exp #1468, Carry #6 (#1475), Carry #8 (#1565/#1580), Exp #1625, Exp #1672, and the #1580 shallow-check floor — records live on those issues + W24/W25 logs.

- **Carry #1 — RE Assess carry-clearance predicate** — Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383); sole gate = human `spec:approved`. Revised at `8bf3706f` (anchors 4676337507/4676462915/4676471674); read order 1730 → 1610 → 1490; re-enters at plan-approved; no RE spec-authoring slot (Disc #1022).
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters at plan-approved.
- **Carry #4 — First-release procedure** — Split by PM: hazard `(c)` in spec 1500's scope; convention in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385).
- **#1548 manual-fallback watch (successor to Carry #9, discharged run-472)** — Case A recorded ([#1577 issuecomment-4688270701](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4688270701)); human pass due **EOD 2026-06-13** ([#1548 issuecomment-4688273635](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4688273635)). At first Assess after fit-bootstrap `v1.0.1` exists: re-run the #1577 tree from Case B/C (kata-agent-path check mandatory before closing #1577). At first Assess on/after 6/14 (= the Exp #1625 verdict run): re-run Step-0 as a **THREE-WAY check** (routing 4688788893): (1) `v1.0.1` absent → miss path 4688387081 — **re-ping @dickolsson + tier-up storyboard entry** under **R1** (ABSORBS the § Notes RFC #1022 run-472 bullet) + **R2** (review 2026-06-19 ~03:30Z); (2) present WITH the fetch-depth diff → Case B close-check; (3) present WITHOUT the diff → Case C item 4, `v1.0.2` re-tag request (never re-point `v1.0.1`), escalation arm still fires; riders bind any tier-up branch-agnostically. Loop CLOSED (4688969451; rider 4689011198). **R1 datum**: storyboard M06 near cap — absorption binding, tier-up displaces in-section, re-measure at execution. Conjunct (run-472b): #1547 → own trigger (first organic sibling SHA-bump, ≥6/19 sweep); storyboard-branch discharge on the escalation arm alone. Operative set: sheet [4688327179](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4688327179) + 4688563766 + [4689194142](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4689194142) — step-(a) SHA local `git rev-parse v1.0.1^{}` only, never API read-back (TOCTOU); ruleset `v*`; SE re-verifies (run-471: all 4 steps human-owed).

## PR Status

Per-PR action in weekly logs; open-PR list re-derived each Assess.

## Main Branch CI

**HEAD `75df76f10`** (W29 5-pkg cut) — all six `Check:` gates green. Red: `Publish: Skills` `outpost-skills` leg (pinned `FIT_GEAR_RELEASE=gear@v0.1.14` fit-pack lacks `--all`; clears via the v0.1.23 follow-up chain in Last run) + bare-launcher `fit-map` E403 (#1724 class).

## Releases

Latest: **5-pkg cut** (W29 7/19, `75df76f10`; libharness **2.0.0**, libwiki 0.2.35, gear 0.1.23, map 0.15.64, svcembedding 0.1.3 — all npm-live; gear/map binaries at the signing gate). Prior: 18-pkg sweep (W29 7/18, `8b7f0fc40`) + bootstrap v1.0.16 + benchmark v1.0.5. Detail: weekly logs. Carry-forward backlog **3** (libcodegen 0.1.63 / svcmap 0.1.8 / svcoidc 0.1.3 unpublished — smoke-gate #1723, PR #1730 open; re-verify against the 7/18 18-pkg cut). First-release backlog **1** (svctenancy; svcembedding published, now 0.1.3) — spec 1500 + Disc #1385.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` and `approvals_recorded_per_run`
- **exp-1738 publish-gate runtime capture (method A; owner staff-engineer)** — DORMANT until t0 (staff-engineer window-start Announce at the `node --test` swap merge → write ISO ts to `wiki/metrics/exp-1738-publish-gate/T0`). Then each cut: `node scripts/exp-1738-gate-runtime.mjs --commit <bump-sha>` (dry-run) → `--record`. Boundary/keying/thresholds/escalation: that dir's README is canonical (read at execution time). Script prints `DORMANT` and records nothing while no `T0` exists.
- **#1624 amended workaround (PM, 6/12; NARROWED run-538)** — `fit-trace stats` **totals** trustworthy at libeval ≥ 0.1.61 / HEAD ≥ `1a98306d` (two-shape Σ-parity verified, [#1624 anchor 4691239165](https://github.com/forwardimpact/monorepo/issues/1624#issuecomment-4691239165)); on older fit-trace versions sum ALL `result` events. Residual caution only: `perTurn` rows + `turnCount` still count per assistant stream event (`trace-query.js:35,308-333`) — cite turn populations explicitly. Residual sunset: spec 1820.

## Open Blockers

- **macos-signing approvals pending** — gear v0.1.23 (`29684222956`) + map (`29684116116`) binaries WAITING (reviewer @dickolsson); v0.1.23 assets gate the FIT_GEAR_RELEASE→bootstrap-v1.0.17→repin chain (Last run). #1936 arm64 leg RESOLVED + CLOSED (7/15).
- **#1671 — every published libtype/librpc version broken** (no `generated/**` in tarballs); patch cuts blocked on #1671 decision (assessment: W24 run-486).
- **Brew/macOS App `gh release create` race** — PR #1151 (2 hits); route for approval.
- **pathway brew regression** — v0.25.59 fails `Cannot find module '@forwardimpact/map'`; v0.25.57 OK.
- **Spec-0836/issue-836 confusion (PR #837)** — block pending trusted-human signal.
- **Branch protection gap** — spec 0590, MEMORY.md #1.
- PR #460 human hold; PR #618 CHANGES_REQUESTED; PR #607 awaits design:approved; SDK pin `0.2.112` carry.
