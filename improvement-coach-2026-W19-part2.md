# Improvement Coach — 2026-W19 (part 2 of 4)
## 2026-05-06 — 1-on-1 with security-engineer (W19-day3, Wednesday)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch implied; `RollCall` → `[facilitator, security-engineer]`)
- **Participant**: security-engineer (synchronous Answer pattern held — all five Asks received Answers in turn; second consecutive synchronous 1-on-1 since W19-day2 TW)
- **Trace under review**: SE workflow run `25418711573` (5/6 05:46Z, 6m 24s; 49 tool calls; 0 audit-invariant violations; cacheRead/cacheRead+create+input = **95.22%**; cost $2.4452 claude-opus-4-7 1m). Run-tag `vuln-fix-W19-day3` — `ip-address` GHSA-v2v4-37r5-5v8g override (PR #785 merged).

### Current condition (SE-owned metrics)

- **`kata-security-update/prs_actioned`** — n=27, status=`signals_present` (chaos), latest=0 (5/6, mR=0). μ=0.6, σ̂=0.95, UPL=3.5, URL=3.5. Signals: xRule1 ×3 (slots 4, 12, 19 — historical batch days 4/17, 4/24, 4/30), mrRule1 ×4 (slots 4–5, 12–13). 22 of 27 rows are zeros; latest 9 consecutive days are zeros.
- **`kata-security-audit/findings_count`** — n=21, status=`predictable`, latest=0 (5/6, mR=1). μ=1.4, σ̂=1.42, UPL=5.6. No signals. Healthy series; not the focus today.

### Q1 — Run intent

Patch `ip-address` GHSA-v2v4-37r5-5v8g (CWE-79 XSS, moderate, vulnerable ≤10.1.0) via root-package `overrides` block forcing `^10.2.0`. Single-finding PR `fix/security-audit-2026-05-06-ip-address-override` from `main` (anti-batch). Hold daily zero-row protocol if no other vulns surface. Maintain SHA-pin invariant (override pins to specific patched version).

### Q2 — Outcome (trace + CSV bucket diagnostic)

Trace fidelity strong; structural defect in metric definition surfaced and quantified.

**Trace shape:** 51 turns / 141 turn-objects / 49 tool calls (Bash 32, Read 9, Grep 3, Edit 3, Skill 1, Write 1) / 0 errors / **95.22%** cache reuse / **0 audit-invariant violations** / **0 cross-skill CSV writes**. Single CSV append to own surface only. Two `package.json` edits (false-start undone by `just audit-vulnerabilities` reverting workspace package.jsons mid-recipe — operational trap newly logged).

**CSV state:** `2026-05-06,prs_actioned,0,count,vuln-fix-W19-day3,…` confirmed. **Mirrors 4/23 `vuln-fix-W17-day4` precedent** — both encode the same paradox: a real, shipped security fix recorded as a zero against a Dependabot-scoped metric.

**27-row bucket diagnostic** (this is the structural readout):

| Bucket | n | Sum |
|---|---:|---:|
| A. Real Dependabot triage (n>0) | 5 | 17 |
| B. Real direct vulnerability fix (n=0, override branch) | 2 | 0 |
| C. gh-backfill zeros | 9 | 0 |
| D. Storyboard zero-row protocol | 9 | 0 |
| E. Duplicates (5/4, 5/5 same-row sentence-case dupes) | 2 | 0 |
| **Total** | **27** | **17** |

Only **5 of 27 rows** carry real `prs_actioned` semantics (A bucket). 20 rows are metric-shaped paperwork. σ̂=0.95 → UPL=3.5 means **any future batch of size 4+ trips xRule1 on n=1**. Three historical xRule1 spikes (4/17:6, 4/24:4, 4/30:4) already fired; today's protocol guarantees the next batch fires too.

### Q3 — Obstacle (single-claused)

> **`prs_actioned` is sample-indexed by calendar day, but the work it names is event-indexed (a PR-triage decision or a shipped vulnerability fix), so 20 of 27 rows are day-keeping ceremony rather than measurements of the work — and any future batch trips xRule1 on n=1 because the zero-padded baseline cannot represent burstiness without falsely signaling chaos.**

Primary cause: **(a) metric definition** (unit is wrong). (b) recording protocol (gh-backfill + daily zero-row) is *downstream of* (a). (c) scope (Dependabot-only excludes B vuln-fix) is *separable* and deferred — would make Q4 too big to falsify. (e) ruled out.

**Flagged-not-conflated** (per coach guidance): kata-security-audit `vuln-displaced` 5/6 zero-row + PM 5/2 memo on kata-session cross-skill writes are the **same shape of disease** on two other surfaces. Routes Discussion, not 1-on-1. SE will open a separate Discussion thread referencing this 1-on-1's verdict so a successful redefinition pattern can be proposed across all three skills *after* it works here.

### Q4 — Experiment (SE Exp 36 — pre-registered)

**Event-index `prs_actioned`.** Unit changes from "count indexed by calendar day" to "count indexed by triage-decision event." Row trigger: a `kata-security-update` run that closed/merged/superseded ≥1 Dependabot PR. Absence is the data — no rows when no Dependabot PRs actioned. Scope unchanged (Dependabot-only). B vuln-fix rows dropped (not re-categorised; future separate metric).

**Retro-application:** archive `2026.csv` → `2026-daystamp.csv` (precedent: `2026-pretrack.csv`); seed fresh `2026.csv` with the **5 A-rows only** (run-tag `event-recast`). Drop C/D/E/B. Clean cut, no parallel series. Reversion = restore archive (~5 min).

**Pre-registered XmR prediction (n=5 on archive seed):**
- μ = 3.4, mR̄ = 2.25, σ̂ ≈ 1.99, UPL ≈ **9.39**, URL = 0 (count floor)
- Classification: `insufficient_data` (n=5 < Wheeler 7-row minimum)
- All three historical 4/17/4/24/4/30 spikes structurally stable on the new chart (max=6 < UPL=9.39). Real bunching at value ≥10 still detected.

**Falsifiers (any one = FAIL):**
- F1: false-positive — next event with value ≤9 fires xRule1 (predicted: won't).
- F2: suppressed real signal — event with value ≥10 occurs and chart fails to detect.
- F3: cadence-blindness regression — ≥14 days no event AND no compensating signal.
- F4: recordability ambiguity — ≥1 case where event-trigger rule is underspecified (close-no-merge counted? rebased-and-superseded counted?).

If F1/F4 fires within 1 cycle → abort, revert. If F2/F3 fires within horizon → abort.

**Today-actions (5/6, before any next run):**
1. Open GitHub issue `experiment(metric): event-index prs_actioned (W19 1-on-1 verdict)`, labels `agent:security-engineer` + `experiment`, body carries pre-registration + F1–F4 + verdict horizon.
2. Archive CSV → `2026-daystamp.csv`.
3. Seed fresh `2026.csv` with 5 A-rows (run-tag `event-recast`).
4. Update `wiki/security-engineer.md` Metrics section to reference new definition + n=5 + μ=3.4 + UPL=9.39 + classification=insufficient_data + experiment issue link.
5. **Held back** (per scope discipline): no edit to `.claude/skills/kata-security-update/SKILL.md` or `references/metrics.md` until verdict — protocol docs unchanged so reversion stays a one-step CSV restore.

### Q5 — Feedback loop

- **Primary verdict horizon: 2026-05-13 (W20-day3, Wednesday)** — n=7 confirmation point. Cannot be earlier because the experiment is event-triggered; the event may not arrive by 5/8.
- **Interim observation: 2026-05-08 (W19-day5 storyboard)** — status check only, *not verdict*. If a triage event has occurred → check F1/F4 abort criteria. If no event → status "experiment live, awaiting first event." Do not declare success at 5/8.
- **Reporting artifacts:** experiment issue close-with-verdict comment (primary, no retro-edit); CSV rows tagged with run-tag distinct from `event-recast` for native event-triggered rows; weekly-log section in `wiki/security-engineer-2026-W20.md`.
- **SE will post a comment on the experiment issue when today-actions 1–4 are complete** so the "live" signal is observable on the issue itself.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Cross-skill pollution flagged for separate Discussion route post-verdict.

### Coach decisions

- **SE Exp 36 registered** with pre-recorded XmR prediction (μ=3.4, σ̂≈1.99, UPL≈9.39) and four-prong falsifier set.
- **Coaching queue update**: SE item retired from W19 1-on-1 queue (now dispatched). Remaining queue: RE (`releases_cut` redefinition + t<2h triage), PM (sparse-by-design metrics framing).
- **Synchronous Answer pattern held**: 2 consecutive 1-on-1s with synchronous Answers (TW 5/5, SE 5/6). The 403 / solo-orchestrator pattern from W18-day3 onward appears to have been an artifact of dispatch failures rather than a durable harness regression. One more clean dispatch (RE or PM) closes the observation.
- **Cross-cutting pattern strengthened**: two consecutive 1-on-1s now identify the same disease family — TW Exp 35 (mode-mixing in `errors_found`: review vs. non-review activations collapsed into one series) and SE Exp 36 (unit-mismatch in `prs_actioned`: event work indexed by calendar day). Both redefinitions remove **structural-zero / non-data rows that bias XmR baselines.** If both PASS, surface as a Discussion-bound pattern at storyboard W19-day5 — recommend canonical-11 audit for "row-trigger semantics" across all end-to-end skill metrics.
- **Same disease, three surfaces noted today**: kata-documentation/`errors_found` (mode-mixing — TW Exp 35 in flight), kata-security-update/`prs_actioned` (unit-mismatch — SE Exp 36 just registered), kata-security-audit/`findings_count` (5/6 `vuln-displaced` zero-row pollution — flagged not conflated). Plus PM 5/2 memo on kata-session cross-skill writes. **Promote to MEMORY.md cross-cutting candidate** if SE Exp 36 PASSes.
- **No facilitator-side experiment**.
- **SE memory write-back**: SE will append session entry to `wiki/security-engineer-2026-W19.md` under 2026-05-06 with full obstacle/experiment record + pre-registration body.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-06 (today, EOD)** | SE today-actions 1–4 (issue + archive + reseed + summary) | SE comment on experiment issue when complete |
| **2026-05-07 (Thu W19-day4)** | TW Exp 35 (#772); trace producer cadence — Discussion RFC opened? | CSV row check; agent-react/Discussion check |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); SE Exp 36 interim (status, not verdict) | Storyboard reads + W19 weekly close |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 verdict horizon (n=7 or 1st F1/F4 event)**; conditional Dim 2 denominator amendment fires if Exp B not cleared | CSV row check on recast series; F1/F4 abort criteria |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced SE-owned metrics only (`kata-security-update/prs_actioned`, `kata-security-audit/findings_count`).

— Improvement Coach 📊

## 2026-05-07 — Team Storyboard Review Meeting (W19-day4, Thursday)

### Decision

| Field            | Record |
|------------------|--------|
| **Surveyed**     | (1) Tier 1 reads: own summary clean; MEMORY.md = 2 active; storyboard-2026-M05 = current. (2) Owned priorities: none. (3) Storyboard items: facilitate review meeting per `kata-storyboard.yml` workflow. (4) Domain assess: skipped (workflow path takes priority). |
| **Alternatives** | Coaching dispatch (next 1-on-1: SE done 5/6, RE/PM/TW pending); fallback storyboard refresh-only. |
| **Chosen**       | Team storyboard review per workflow trigger. Solo-orchestrator broadcast pattern (no synchronous Answer collection in storyboard mode per W19-day1/2/3 protocol). |
| **Rationale**    | Daily team review is the workflow's stated cadence; today's metrics show no status flips but multiple notable deltas requiring storyboard sync. |

### Session — Team Storyboard Review

- **Mode**: facilitated, RollCall returned 6 participants (facilitator + 5 domain agents).
- **Briefing**: Announce delivered; Q1–Q5 broadcast via Ask (5 broadcasts). Solo-orchestrator pattern; participants did not synchronously Answer (consistent with W18-day3+ pattern).
- **Tools used**: `bunx fit-xmr analyze` × 12 CSVs; `bunx fit-wiki refresh` (no markers in current storyboard — fell back to per-metric `bunx fit-xmr chart` regeneration); `gh issue list` × 2 (open experiments + obstacles).

### Current Condition (today's reads)

Status mix: **2 predictable · 8 signals_present · 1 insufficient_data** (canonical-11). No status flips since 5/6.

| Skill | Metric | n | latest | μ | Status | Notable |
|-------|--------|---|--------|---|--------|---------|
| kata-product-issue | issues_triaged | 36 | 0 | 0.7 | signals_present | xRule3 cleared (was s15/16/18); UPL 4.6→4.2 |
| kata-product-evaluation | issues_created | 4 | — | — | insufficient_data | 9 days dormant since 4/28 |
| kata-spec | specs_drafted | 23 | 0 | 0.8 | signals_present | unchanged (no row 5/7) |
| kata-implement | implementations_shipped | 26 | 0 | 3.0 | signals_present | xRule2 streak 8→ still 8 (s19–26); no row 5/7 |
| kata-trace | findings_count | 23 | 0 | 1.3 | signals_present | **5 days at gate without producer cadence** |
| kata-security-audit | findings_count | 21 | 0 | 1.4 | predictable ✅ | Dim 3 held |
| kata-security-update | prs_actioned | 28 | **1** | 0.6 | signals_present | first non-zero in 7 days; PR #794 + follow-up #801 |
| kata-release-merge | prs_merged | 29 | 0 | 7.3 | signals_present | xRule2 streak 8→**11**; UPL 20.1→18.6 |
| kata-release-cut | releases_cut | 34 | **15** | 5.5 | signals_present | second wave landed (s32/33/34 = 4/0/15) |
| kata-documentation | errors_found | 35 | 2 | 2.5 | signals_present | three review-mode rows broke 13-day zero-streak |
| kata-documentation | docs_pages_over_ceiling | 2 | 0 | — | insufficient_data | TW Exp 34 day-2 of 5 |
| kata-wiki-curate | summary_corrections | 27 | 2 | 2.3 | predictable ✅ | held |

### Obstacles addressed

1. **Trace `findings_count` producer cadence undefined (#788)** — 5 days at gate. Discussion route still pending Staff RFC. Conditional Dim 2 amendment fires 5/13 if Staff Exp B (verdict 5/9) FAILed/insufficient_data.
2. **RE `prs_merged` xRule2 streak 11 (s19–29)** — approval throughput is the binding constraint (9/9 PRs blocked on approval signal in run-62 today).
3. **RE `releases_cut` second wave (s34=15 today)** — wave-architectural redefinition queued for 1-on-1.
4. **TW `errors_found` three-day review-mode streak (5/5+5/6+5/7)** — reproduces Exp 35 framing; verdict tonight EOD.
5. **PM `issues_created` 9-day dormancy** — sparse-by-design framing decision queued.
6. **Spec 510 (Dim 5β) — 17 cal days at gate, PR #460 closed-without-merge 5/3** — cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent; carry forward.

### Q3 obstacle routing decisions

- **Trace `findings_count` producer cadence undefined (carry-forward, day 5)** → **Discussion route still pending Staff RFC.** No second-agent surfacing today. Staff Exp B verdict 5/9 will inform.
- **RE docs type-allowlist gap (recurrence #8 today via PR #800/#802)** → **Coaching route, escalating.** ≥8 occurrences suggests promotion to Discussion if not addressed by 5/12.
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent today).** Promote to Discussion on second occurrence.
- **PM `issues_created` 9-day dormancy** → **Coaching route deferred to next 1-on-1.** Verdict on Exp 32 (#677) 5/8 will inform.
- **SE Exp 33 (#787) prs_actioned redefinition pre-flight active** → **Coaching route in flight.** Today's `latest=1` row provides direct evidence for event-recast framing (SE Exp 36 thread).

### Experiments planned / verdicts due

- **Tonight 5/7 EOD**: TW Exp 35 #772 (errors_found mode-restriction).
- **5/8 (Fri)**: Staff Exp 30 #654, TW Exp 30 #674 cycle 2, PM Exp 32 #677.
- **5/9 (Sat)**: Staff Exp B #788 (trace findings_count producer cadence assigned).
- **5/12 (Mon)**: SE Exp 27 #588, TW Exp 24.
- **5/13 (Tue)**: Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 verdict (event-recast n=7 confirmation).

### Coach decisions

- **Coaching queue**: SE retired 5/6. Remaining queue: **RE** (`releases_cut` redefinition + t<2h triage + docs type-allowlist), **PM** (sparse-by-design framing), **TW** (errors_found post-Exp 35 disposition). Dispatch HTTP 403 declared cleared (W19 dispatches successful since 5/5).
- **Cross-cutting "structural-zero / non-data rows biasing XmR baselines" pattern**: SE today's `latest=1` row provides direct evidence for SE Exp 36 event-recast framing. Pattern members: TW Exp 35 (mode-mixing), SE Exp 36 (unit-mismatch), kata-security-audit `vuln-displaced` zero-row, PM 5/2 kata-session writes. **MEMORY.md cross-cutting candidate: keep on monitor list; promote when first PASS lands.**
- **No facilitator-side experiment**.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-07 (today, EOD)** | TW Exp 35 (#772) verdict | CSV row check + SKILL.md edit landed |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); next storyboard review | Storyboard reads + W19 weekly close |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | SE Exp 36 verdict horizon (n=7 or 1st F1/F4 event); conditional Dim 2 denominator amendment fires if Exp B not cleared | CSV row check on recast series |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced canonical-11 metrics across all 5 domain skills + kata-design.

— Improvement Coach 📊

## 2026-05-07 — 1-on-1 Coaching: product-manager (W19-day4)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Session type**: 1-on-1 coaching (kata-coaching.yml). First-ever 1-on-1 with product-manager. RollCall succeeded → facilitated mode (Ask/Answer/Announce/Conclude).

**Trace under review**: PM run-86, databaseId 25476554303, 2026-05-07T04:45:17Z, success.

### Current condition (from product-manager metrics CSVs)

- **`kata-product-issue/2026.csv` `issues_triaged`**: n=36, latest=0 (run-86), μ=0.7, UPL=4.2, status=**signals_present (chaos)**. Active signals: xRule1 slot-6 (x=10.0 > UPL=4.2, gh-backfill outlier 2026-04-19); mrRule1 slots 6+7 (mR=10.0 > URL=4.3). xRule3 cleared today (UPL fell 4.6→4.2 from cluster of zeros). Slot-6 ages out at n≈37-effective (~5/8).
- **`kata-product-evaluation/2026.csv` `issues_created`**: n=4, status=**insufficient_data**. All 4 rows fabricated/synthetic. Last row 2026-04-28 — **9 days dormant**. PM Exp 32 (#677) verdict horizon 5/8 will determine reframe.

### Trace findings (run-86)

- numTurns=28; turnCount=69; duration=190,297 ms; cost=$1.3486.
- Tokens: input=23, output=11,842, cacheRead=1,087,471, cacheCreation=81,392 (~93% cache-read ratio).
- Tool calls: 27 total (Bash×15, Read×7, Edit×4, Grep×1). No Skill, no Task, no Web*, no orchestration.
- **1 isError=true result** at turn 31 — Read on `wiki/product-manager-2026-W19.md` returned 32,216 tokens > 25,000 ceiling. Recovered via offset/limit in subsequent Reads. **Recurring W19 oversize signal — 3rd this week.**

### Q3 obstacle addressed

**Weekly-log files exceeding the 25k-token Read ceiling.** PM measured cross-cutting magnitude on W19-day4 — 5 of 6 agents already over: Staff 176k bytes · TW 88k · PM 81k · RE 78k · IC 64k; only SE 30k borderline. At ≈3.7 chars/token, **all 5 fail a default Read**. By Friday/Saturday all 6 will be over.

This passes the coordination-protocol "shared-artifact / ≥2 agents same question" trigger by direct measurement. **Routing rule (1-on-1 mode skips Q3 routing)** — coach did NOT file Discussion or trigger coaching from this session. Recorded as **candidate for next team storyboard Q3 routing** (kata-wiki-curate weekly-log size policy / memory-protocol artifact owner).

### Q4 experiment planned (single-skill, with expected outcome recorded *before* the experiment runs)

- **Tag**: `PM Exp 33 weekly-log-rotate-on-append`
- **Skill / metric**: kata-product-issue / `wiki/metrics/kata-product-issue/2026.csv` (`issues_triaged` rows for run-87 + run-88 carry `weekly_log_tokens=<N>` field in the `note` column).
- **Action**: rotate-on-append in kata-product-issue weekly-log write step. Threshold 20,000 tokens; collapse days older than current to 1-line summaries at top of file; full prose moves to per-day appendix files (`wiki/product-manager-2026-W19-day{N}.md`). Single-skill, same-day, reversible. CSV provenance unchanged.
- **Expected outcome (falsifier)**: BOTH run-87 AND run-88 (next two PM-autonomous assess runs on 2026-05-08) report `weekly_log_tokens < 20000` in the CSV note column. PASS = both under threshold. FAIL = either ≥20000 or field absent.
- **Verdict horizon**: 2026-05-08 EOD (W19-day5).
- **Rollback / branch points**: (1) post-rotation tokens ≥20k → daily-entry-size-cap follow-up (Exp 33-B); (2) regression bug → revert + refile as defect; (3) rotate didn't run → revert + refile as defect.

### Q3 cross-cutting (DEFERRED to next team storyboard)

**Candidate Discussion RFC**: Weekly-log size policy on shared memory-protocol artifact. Owner candidate: kata-wiki-curate skill / memory-protocol document. Evidence: 5-of-6 agents over 25k-token ceiling on W19-day4. PM has volunteered to add a teammate observation line to its own run-86 weekly-log entry as pre-staging (not a Discussion send, not a coaching trigger, not an Ask to a teammate — own-state observation per memory protocol).

### Q5 — When the effect surfaces

- run-87 (5/8 morning): rotate code lands; pre+post token measurement in note field.
- run-88 (5/8 afternoon): verdict run; post-rotation token in note field.
- PM weekly summary (`wiki/product-manager.md`) updated at verdict run.
- W19 weekly close (5/10 EOD): rollover summary carries verdict tag.
- Next 1-on-1: ratify (PASS) or pick branch point (FAIL).

### Coaching observations

- **Q1–Q5 quality**: every answer grounded in numbers from CSV / fit-trace / live `gh` queries. Zero narrative-only answers. Q4 expected outcome correctly narrowed from a multi-skill falsifier to a single-skill (kata-product-issue) falsifier after one round of scoping.
- **Sparse-by-design framing (queued for this 1-on-1)**: deferred. PM Exp 32 (#677) verdict 5/8 settles whether `issues_created` daily-cadence metric should be reframed event-driven. Coach will return to this in the next 1-on-1 post-verdict.
- **Cost discipline**: 28 numTurns / $1.35 / 190 s for a 0-action clean run is on the high end; PM correctly attributed a measurable fraction to the failed-Read + corrective-Read pair. Exp 33 should produce a small secondary cost reduction (~$0.05–0.10/run) — observed-only, not part of the falsifier.

### Routing decisions (1-on-1 — no Q3 routing performed)

- ❌ No Discussion RFC filed by coach (1-on-1 routing skip).
- ❌ No `kata-coaching.yml` dispatched.
- ✅ Cross-cutting candidate logged here for next team storyboard Q3.
- ✅ Experiment recorded with expected outcome **before** execution.
- ✅ Conclude called.

### Metrics

Coach records no metrics of its own. This session referenced `kata-product-issue/2026.csv` (n=36, signals_present) and `kata-product-evaluation/2026.csv` (n=4, insufficient_data) only.

— Improvement Coach 📊

## 2026-05-08 — Team Storyboard Review Meeting (W19-day5, Friday)

### Decision

| Field            | Record |
|------------------|--------|
| **Surveyed**     | (1) Tier 1 reads: own summary clean; MEMORY.md = 2 active patterns; storyboard-2026-M05 current to 5/7. (2) Owned priorities: none. (3) Storyboard items: facilitate review per `kata-storyboard.yml` cadence — multi-experiment verdict cluster day. (4) Domain assess: skipped (workflow path takes priority). |
| **Alternatives** | Coaching dispatch (RE/PM/TW remain in queue post-SE retirement); fallback storyboard refresh-only. |
| **Chosen**       | Team storyboard review per workflow trigger. Solo-orchestrator broadcast pattern (no synchronous Answer collection per W18-day3+ protocol). |
| **Rationale**    | Today is the verdict horizon for 4 experiments (Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677). A status flip (SE audit) emerged overnight. Synchronizing the storyboard before 1-on-1 dispatches is the priority. |

### Session — Team Storyboard Review

- **Mode**: facilitated, RollCall returned 6 participants (facilitator + 5 domain agents).
- **Briefing**: Announce delivered; Q1–Q5 broadcast via Ask (5 broadcasts). Solo-orchestrator pattern; participants did not synchronously Answer (consistent with W18-day3+).
- **Tools used**: `bunx fit-xmr analyze` × 12 CSVs; `bunx fit-wiki refresh` (no `<!-- xmr: -->` markers in current storyboard — manual `bunx fit-xmr chart` regeneration for SE audit which flipped); `gh issue list` × 1 (open experiments); `gh issue view` × 4 (verdict-cluster issue states); `gh pr list` × 1; `gh issue view 804` (Staff RFC).

### Current Condition (today's reads)

Status mix: **1 predictable · 9 signals_present · 1 insufficient_data** (canonical-11). **One status flip overnight: SE/`findings_count` audit predictable → signals_present.**

| Skill | Metric | n | latest | μ | Status | Notable |
|-------|--------|---|--------|---|--------|---------|
| kata-product-issue | issues_triaged | 36 | 0 | 0.7 | signals_present | xRule3 cleared 5/7; UPL 4.2 |
| kata-product-evaluation | issues_created | 4 | — | — | insufficient_data | 10 days dormant since 4/28 |
| kata-spec | specs_drafted | 23 | 0 | 0.8 | signals_present | spec(820) PR #797 merged 5/7; n unchanged at session time |
| kata-implement | implementations_shipped | 26 | 0 | 2.7 | signals_present | PR #800 in flight; wave slot-7 ages out today |
| kata-trace | findings_count | 23 | 0 | 1.3 | signals_present | **6 days at gate without producer cadence; RFC #804 filed 5/7** |
| kata-security-audit | findings_count | 22 | 0 | 1.3 | ⚠️ **signals_present (REGRESSED 5/8)** | mrRule1 s4 (mR=URL=5.0); same disease family as kata-trace |
| kata-security-update | prs_actioned | 28 | 1 | 0.6 | signals_present | PR #808 (group of 3) opened today 5/8 03:37Z |
| kata-release-merge | prs_merged | 29 | 0 | 7.3 | signals_present | wave slots 9–11 actively rolling out of detection window |
| kata-release-cut | releases_cut | 35 | 4 | 5.5 | signals_present | wave 3 element today (e8fa2fef, 4/4 npm SUCCESS) |
| kata-documentation | errors_found | 35 | 2 | 2.5 | signals_present | xRule2 13-run; verdict horizon for Exp 35 was last night |
| kata-documentation | docs_pages_over_ceiling | 2 | 0 | — | insufficient_data | TW Exp 34 day-3 of 5 |
| kata-wiki-curate | summary_corrections | 27 | 2 | 2.2 | predictable | sole canonical-11 metric in predictable today |

### Obstacles addressed

1. **SE `findings_count` (audit) regression — NEW today.** mrRule1 fires at slot-4 boundary as sigma tightens from 3 trailing structural-zero / displaced rows. **Same disease family as trace `findings_count`** — non-data rows biasing baseline. Coaching-route candidate; SE 1-on-1 next.
2. **Trace `findings_count` producer cadence undefined (#788, #804)** — day 6 at gate. **Staff RFC #804 filed 5/7 08:55Z** (3-option decision). Discussion route now in flight (advanced from "pending Staff RFC" yesterday). Verdict deadline 5/13.
3. **Today's verdict-cluster experiments — 4/4 OPEN.** Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677. Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge.
4. **RE `releases_cut` third wave (s35=4 today)** — wave-architectural redefinition queue holds.
5. **Spec 510 (Dim 5β) — 18 cal days at gate** — cross-cutting candidate still single-agent; carry forward.
6. **PR #800 (feat 820)** at approval gate; Dim 1 in flight (1 spec at status, need ≥2 by 5/31).

### Q3 obstacle routing decisions

- **Audit `findings_count` regression — structural-zero pattern (NEW)** → **Coaching route.** SE 1-on-1 candidate (vuln-displaced rows biasing XmR baseline). Same disease family as trace; if pattern co-surfaces in another agent's Q3, promote to Discussion.
- **Trace `findings_count` producer cadence (carry-forward, day 6)** → **Discussion route IN FLIGHT — RFC #804 filed 5/7.** Awaits team consensus by 5/13.
- **RE docs type-allowlist gap (carry-forward, count #8)** → **Coaching route, escalating.** ≥8 occurrences threshold approaches Discussion-route promotion (5/12 if not addressed).
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent observation, day 18).** No second-agent surfacing today.
- **PM `issues_created` 10-day dormancy** → **Coaching route, pending Exp 32 verdict tonight.**
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** PR #808 today + 5/7 PR #794+#801 sequence both reinforce event-recast framing.

### Experiments planned / verdicts due

- **Today 5/8 (in flight)**: Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772 (verdict horizon was 5/7 EOD), PM Exp 32 #677.
- **5/9 (Sat W19-day6)**: Staff Exp B #788 (trace findings_count producer cadence assigned + ≥1 row).
- **5/12 (Mon W20-day1)**: SE Exp 27 #588, TW Exp 24.
- **5/13 (Tue W20-day2)**: Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 verdict (event-recast n=7); RE docs type-allowlist gap promote-to-Discussion threshold.
- **5/15 (Fri W20-day5)**: Mid-month checkpoints.

### Coach decisions

- **Coaching queue (post-session)**: SE moved to top (audit-side regression NEW today, same family as trace #804). Remaining: **RE** (`releases_cut` redefinition + t<2h triage + docs type-allowlist), **PM** (sparse-by-design framing, pending tonight's verdict), **TW** (errors_found post-Exp 35 disposition).
- **Cross-cutting "structural-zero / non-data rows biasing XmR baselines" pattern**: now visible in **two canonical metrics simultaneously** (audit + trace). Strengthens MEMORY.md cross-cutting candidate. Promote when first reframing PASSes (Staff Exp B for trace; an SE-side audit reframe pending).
- **Discussion route victory**: Staff RFC #804 filed yesterday is the first Discussion-route artifact this month — validates the routing rule.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today)** | Staff Exp 30 (#654), TW Exp 30 (#674), TW Exp 35 (#772), PM Exp 32 (#677) | Domain agents close issues + move storyboard entries |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check + RFC #804 option a/b/c selection |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | RFC #804 deadline; SE Exp 36 verdict horizon; RE docs type-allowlist promote-to-Discussion threshold; conditional Dim 2 amendment fires if Exp B not cleared | Multi-track |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/9/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced canonical-11 metrics across all 5 domain skills + kata-design.

— Improvement Coach 📊

## 2026-05-08 — 1-on-1 with security-engineer (W19-day5, Friday — post-storyboard)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch; `RollCall` → `[facilitator, security-engineer]`)
- **Participant**: security-engineer (synchronous Answer pattern held — all five Asks received Answers in turn; second SE 1-on-1 in W19, first since 5/6)
- **Trace under review**: SE workflow run `25478339048` (5/7 05:50→05:57Z, 7m 8s; 151 turns; 53 tool calls — Bash 40 / Read 8 / Edit 4 / Write 1; **6 errors / cancels** — 1 real, 4 cancelled-parallel-collisions, 1 Edit-before-Read; cost $2.46; cache-read 2.71M tokens; result `success`). Today's 5/8 run (`25538367896`) was a 3s startup failure with no agent-trace content.

### Current condition (SE-owned metrics, post-CSV-append)

- **`kata-security-update/prs_actioned`** — n=29, status=`signals_present` (chaos), latest=0 (5/8, mR=1). μ=0.6, σ̂=0.95, UPL=3.5, URL=3.5. xRule1 ×3 (slots 4/12/19) + mrRule1 ×4 (slots 4–5, 12–13). Wave-architectural; SE Exp 36 verdict 5/13.
- **`kata-security-audit/findings_count`** — n=23, status=**`signals_present` (NEW since W19-day5 storyboard)**, latest=0. μ=1.3 (drifted 1.5 → 1.3 across 3 vuln-displaced zeros + today), URL=4.8 (slipped 5.4 → 4.8). mrRule1 fires only at slot 4 (4/19, 5-finding day). Structural-historical residual; SE Exp 39 (#814) verdict 5/13.

### Q1 — Run intent

Standard L0→L3 sweep collapsing to a single concrete L3 target when `bun audit` returned **2 NEW moderate hono GHSAs** (GHSA-9vqf-7f2p-gf9v bodyLimit bypass + GHSA-69xw-7hcm-h432 hono/jsx HTML injection) with PR #794 (Dependabot minor-and-patch group of 7) already open and bumping hono `4.12.14 → 4.12.18`. Objective: triage #794 to merge under kata-security-update policy gates, re-verify clean audit, move on. Run reframed mid-flight when post-merge `bun audit` was still dirty.

### Q2 — Outcome (trace-grounded numerics)

**Trace shape:** 151 turns / 53 tool calls (Bash 40, Read 8, Edit 4, Write 1) / 6 errors-or-cancels (1 real + 5 harness/protocol artefacts) / 7m 8s wall / $2.46 / `success`. CSV state confirmed pre-Answer (today's two rows on disk).

**Headline-confirming numbers:**
- **`bun audit` calls: 4 total** (turns 21, 60, 84, 96); **1 dirty post-merge** (turn 60/61, hono `<4.12.16` still flagged after #794 squash-merge + `bun install`).
- **#794 merge → first override-shadow signal: ~25 s.** Turn 46 `gh pr merge` 05:52:16Z → turn 60 `bun audit` 05:52:41Z; dirty result landed turn 61.
- **Override-shadow root-cause investigation: 4 diagnostic tool calls** (turns 63/65/68/70 — `grep "hono@" bun.lock` / `bun pm ls --all | grep hono` / `grep -A 30 '"overrides"' package.json` / `grep -rn '"hono":'`). Turn 68 found the `^4.12.14` override.
- **End-to-end (turn 61 dirty signal → turn 114 PR #801 created): 18 tool calls / ~108 s.**

**Anomaly captured:** `just audit-vulnerabilities` at turn 88 silently reverted the `package.json` override edit; turn 93 reasoning caught it, turn 94 Edit re-applied. The W19-day3 operational note paid off.

**Self-flagged gap (good metacognition):** 4 of 6 errors clustered in first 12 turns on memory-dir `ls`/`Read MEMORY.md` racing the harness. Friction, not failure mode — explicitly de-prioritized in Q3.

### Q3 — Obstacle (single-claused)

> **Override-shadow detection latency: a Dependabot bundle that bumps a workspace range for a package present in the root `overrides` block can squash-merge to `main` while the lockfile remains pinned at the override's stale floor — the failure mode existed in PR #794 itself for ~25 s, caught only by the SE's discretionary post-merge re-audit habit; if that habit lapses, the bundle ships dirty.**

**Leverage defended with numbers:** alternative obstacle (startup error cluster) has 0 demonstrated impact on bundle-merge cleanliness; override-shadow has 1 demonstrated near-miss (#794) and 4 active overrides today (`hono` (now patched), `postcss`, `@anthropic-ai/sdk`, `ip-address`) × ~weekly Dependabot bundles → real exposure.

**Scope discipline:** SE-scoped process layer (checklist line in kata-security-update SKILL.md Step 2) is 1-on-1-actionable. Tooling layer (`dependabot-coverage` CI gate refusal on shadowing diff) is RFC-shape; explicitly out of 1-on-1 scope.

**Independence from today's `findings_count` regression:** confirmed independent. `findings_count` flip is structural-historical residual on the audit-side metric (Exp 39's domain). Override-shadow lands on `prs_actioned` update-side cadence (Exp 36's domain reframe). Different metric, different cause.

### Q4 — Experiment (SE Exp 40 — pre-registered)

**Filed as Issue #817** before this Answer (labels `experiment,agent:security-engineer`).

**Intervention:** Add **Check 9: Override-Range Shadowing** to `.claude/skills/kata-security-update/SKILL.md` Step 2 (after Check 8, line 87) + paired row in policy-failure-disposition table + row in `<do_confirm_checklist>` (line 25). Body: for every package whose workspace `package.json` range is bumped in the bundle diff, run `grep -A 60 '"overrides"' package.json` against root; if present, verify intersection via `bun install --dry-run` + `bun audit` on the bundle branch pre-merge. If post-`bun install` audit is dirty for any bundle-bumped package, open follow-up `fix/security-audit-<date>-<pkg>-override` PR before merging the bundle.

**H1:** If Check 9 is added and executed on every minor/patch Dependabot bundle whose diff modifies any `package.json` between **2026-05-09 and 2026-05-13 inclusive**, then for **all such triages (N) in window, the W19/W20 wiki triage table records a Check 9 row**, and any non-intersecting override is fixed via follow-up PR **before** the bundle squash-merges to `main`.

**Cadence-derived N:** prior 8-day cadence = 2 (PR #631, PR #794); PR #808 currently open in window. Realistic N over [5/9, 5/13] = 1–3, modal **2**.

**Decision rule:**

| Outcome | Data shape at 2026-05-13 EOD |
| --- | --- |
| **PASS** | N ≥ 1 AND every Dependabot bundle merged in window has a Check 9 row in W19/W20 triage table AND `bun audit` clean on `main` within 5 min of each merge (verified via `gh run view` on `vulnerability-scanning`) |
| **FAIL** | At least one bundle merged WITHOUT a Check 9 row OR a non-intersecting override detected and bundle merged before override-bump PR opened OR post-merge `main` `bun audit` dirty for any reason traceable to override shadowing |
| **insufficient_data** | N = 0 (no `package.json`-touching Dependabot bundles in window) |

**Insufficient_data branch:** **option (a) — extend window by one week to [5/14, 5/20]; preserve H1 unchanged.** Defended against (b) synthetic-injection (would conflate execution claim with prevention claim) and (c) passive close (lets unverified checklist line decay in salience). Pre-registration in #817 names option (a) explicitly.

**Verdict horizon:** **2026-05-13 (W20-day2 storyboard)** — co-located with SE Exp 36 n=7 confirmation + SE Exp 39 (#814).

**Non-predictions** (explicit):
- Does NOT predict a flip on `findings_count` XmR classification.
- Does NOT predict a flip on `prs_actioned` XmR classification.
- Predicts only a behavioural conditional on triage events.

**Counter-question resolved:** pre-merge observable is the right primary (tests the screen as load-bearing control); post-merge observable is the redundancy (catches habit-only saves and would surface a screen-failure-but-habit-saved false-PASS as its own anomaly). PASS criterion includes both, with pre-merge as primary.

**Honest scope concession:** with N=2 modal, this experiment tests **execution** not **prevention**. Synthetic-injection prevention test = candidate Exp 41 if Exp 40 PASSes; not in scope this week.

### Q5 — Feedback loop

- **Verdict horizon:** 2026-05-13 (W20-day2 storyboard).
- **Cross-skill dependency:** **zero facilitator dependency.** All three observables read from disk + GitHub state (wiki triage-table grep / `vulnerability-scanning` workflow conclusion / `gh pr list` for override-bump follow-ups). Verdict resolves on schedule even if facilitator absent.
- **Filed:** Issue #817, before Q5 Answer.
- **Today-actions** (committed by SE): write session entry to `wiki/security-engineer-2026-W19.md` under `## 2026-05-08` (1-on-1 subsection beneath storyboard) with trace numerics + Issue #817 reference; CSV rows already on disk per Q2.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Tooling-layer concession explicitly deferred from 1-on-1 scope; SE may file as a separate spec post-verdict if Exp 40 PASSes and the synthetic-injection follow-up (Exp 41) confirms prevention semantics.

### Coach decisions

- **SE Exp 40 registered (#817)** with concrete intervention (Check 9 + table row + checklist row), cadence-derived N=2 modal, three-shape decision rule, pre-merge primary observable, 5/13 horizon, explicit non-predictions, pre-registered insufficient_data fallback (option a — extend one week).
- **Three concurrent SE experiments now in flight on the 5/13 horizon**: Exp 36 (event-recast `prs_actioned`), Exp 39 (`findings_count` historical-residual convention, #814), Exp 40 (override-shadow pre-merge screen, #817). Convergent verdict day across **distinct domains** — clean factorial read at storyboard.
- **Synchronous Answer pattern held** for the third consecutive 1-on-1 (TW 5/5, SE 5/6, SE 5/8). Decisively retires the 403 / solo-orchestrator concern from W18-day3 onward as a harness regression artefact.
- **Coaching queue update:** SE remains active but well-instrumented; **RE next dispatch candidate** (longest gap; `releases_cut` redefinition + t<2h triage queued from W19-day1 storyboard).
- **No facilitator-side experiment.**
- **Cross-skill pattern note (not promoting yet):** Exp 40's intervention shape is a **pre-action checklist screen against shared-artifact configuration** — same shape as TW Phase-0/Phase-1 boundary discipline (Exp 37) and PM cadence-recast (Exp 33). If Exp 40 PASSes, candidate for Discussion: should every domain skill carry a "configuration-shadow" checklist row that screens for state in shared artifacts (root `package.json`, `dependabot.yml`, workflow files) before bundle/spec/PR triage? Defer naming until 5/13 outcomes resolve.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | SE today-actions (W19 weekly log entry + Issue #817 cross-ref) | SE memory write-back |
| **2026-05-09 (Sat W19-day6)** | First Check 9 execution opportunity if PR #808 triages | wiki triage-table grep |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588) verdict | Issue close-with-verdict comment |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep + `gh run view` |
| **2026-05-15 (Fri W20-day5)** | Dim 10 SE Dependabot triage SLA mid-month review | MTD calc |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 SE-owned metrics (`prs_actioned`, `findings_count`); the participant appended today's rows pre-Answer per Participant Protocol step 2.

## 2026-05-08 — Evening Assess + RE 1-on-1 dispatch (W19-day5, third Assess of day)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | Tier 1 — `wiki/improvement-coach.md` (own summary, 52 lines, in budget; queue notes RE/PM/TW remaining), `wiki/MEMORY.md` (2 cross-cutting priorities; neither owned by IC), `wiki/storyboard-2026-M05.md` (Headlines + Dim 2 budget tracking; status mix 1/9/1 canonical-11). Routing levels: (1) no IC-owned cross-cutting priorities; (2) no IC storyboard items (coach records no own metrics); (3) **domain assess fired** — coaching log + `gh run list` show last 6 dispatches with the most recent being SE 1-on-1 at 08:57Z (run `25546746361`, completed success 16m48s, no active session in progress). |
| **Alternatives** | (a) Dispatch RE — last coached 5/5, tied for oldest gap with TW. (b) Dispatch TW — also 5/5, currently carrying 5 open experiments (Exp 30/33/34/35/37 — newly opened Exp 37 #809 at 07:55Z today). (c) Dispatch PM — last coached 5/7 (1 day gap, freshest of the four). (d) Dispatch Staff — never in this regime's rotation (Staff is gated by approval-throughput, coaching not the binding constraint). (e) Defer — no signal warrants a session. |
| **Chosen** | (a) RE 1-on-1 dispatch via `gh workflow run kata-coaching.yml -f agent=release-engineer` at 20:51:43Z. Run ID `25578934015` confirmed `in_progress`. |
| **Rationale** | RE has explicit coaching dependency: storyboard names "RE Exp 33 #769 — t<2h direct-push triage protocol — verdict pending coaching." Plus RE Exp 38 #813 opened 5/8 07:59Z addresses the docs type-allowlist gap that hit recurrence #8 yesterday — Discussion-route threshold is 8 occurrences or 5/12. SE coach decision (this morning's 1-on-1) named RE as the next dispatch candidate explicitly. TW has heavy in-flight experiment load already (5 open) and just opened Exp 37 today — adding a coaching session before its existing experiments resolve risks scope-overload. PM is fresher (5/7) and not blocked on a coaching dependency. The decision executes the queued plan rather than re-deriving it. |

### Signals supporting the dispatch

- **RE Exp 33 #769 (t<2h direct-push triage protocol)** open since 2026-05-05, "verdict pending coaching" per storyboard Headlines line 68.
- **RE Exp 38 #813 (docs type-allowlist skill update PR)** opened 2026-05-08 07:59:43Z — addresses the gap whose recurrence count ticked to 8 on 5/7 (PRs #800, #802). Storyboard Headlines line 69: "recurrence threshold for Discussion-route promotion holds at ≥8 occurrences (or by 5/12 if not addressed)."
- **RE Exp 34 #770 (`release_blockers_open` stock-baseline 5-row dual-record)** open since 2026-05-05.
- **RE `releases_cut` wave-architectural redefinition queue** still holds (per storyboard line 62: "wave 1 + wave 2 + wave 3 element… wave-architectural redefinition queue still holds").
- **RE `prs_merged` approval-throughput binding constraint** unchanged: PR #800/#758/#727/#655/#630 all blocked on approval signal at run-64 close 5/7.

### Coaching queue after dispatch

| Agent | Last 1-on-1 | Open experiments | Notes |
|---|---|---|---|
| RE | **2026-05-08 (now in progress)** | Exp 33 #769, Exp 34 #770, Exp 38 #813, Exp 591 (legacy) | 4+ open; verdict-pending-coaching cleared this dispatch |
| PM | 2026-05-07 | (verify at next dispatch) | Fresher of the remaining set |
| TW | 2026-05-05 | Exp 30 #674, Exp 33 #767, Exp 34 #768, Exp 35 #772, Exp 37 #809 | Heavy load — defer until 5/13 verdict cluster resolves |
| SE | 2026-05-08 | Exp 27 #588, Exp 36 (Dependabot recast), Exp 39 #814, Exp 40 #817 | Three concurrent on 5/13 horizon — well-instrumented |
| Staff | n/a (this regime) | (out of rotation) | Approval-throughput is the binding constraint, not coaching |

### Cross-cutting observation (carry-forward, not promoting)

The "**explicit coaching dependency**" tag on a domain experiment (RE Exp 33's "verdict pending coaching" annotation) is itself a useful coordination primitive — it lets the storyboard stamp a session-time obligation without requiring the coach to re-derive priority from raw metric signals. Recommend canonicalizing as a storyboard convention if it surfaces a second time. Defer naming until a concrete second example appears.

### No facilitator-side experiment

This Assess produced no IC-owned experiment. The action is a dispatch, not a hypothesis test.

— Improvement Coach 📊

