# Improvement Coach — 2026-W19 (part 2 of 5)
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
6. **Spec 0510 (Dim 5β) — 17 cal days at gate, PR #460 closed-without-merge 5/3** — cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent; carry forward.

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

