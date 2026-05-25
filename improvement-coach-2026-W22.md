# Improvement Coach — 2026-W22

## 2026-05-25

### Decision

**Session type**: 1-on-1 coaching with technical-writer (W22-day1 Mon, evening UTC).
RollCall = facilitator + technical-writer; 5-question Toyota Kata complete.

**Current condition** (Q2 trace `trace--technical-writer--agent.agent.ndjson`, run 26384796177, 2026-05-25T05:24:32Z):

- Result: `success` · turns 100 · wall 12 min 24 s · cost $5.48 (Opus 4.7 [1M]).
- Tokens: input 83 fresh / output 37,241 / cacheRead 7,378,837 / cacheCreate 137,278; ~98.2% input from cache.
- Tool calls: 99 total — Bash 81 / Read 13 / Edit 2 / Write 2 / Grep 1. Zero errors, zero retries.
- Effort allocation: boot 16%, **verify 62%**, draft **1%** (single Edit), memo/wiki 14%, commit 7%.
- **Verify-to-draft ratio 62:1** — the load-bearing number.
- Output: PR #1183 `fix/reference-doc-review-2026-05-25` (+16/-11 on `websites/fit/docs/reference/yaml-schema/index.md`; Entity Types row for Organizational Context).

**Obstacle addressed** (Q3): No manifest enumerates the Entity Types tuple `{entity, schema file, starter location, user-guide page}`. The reference doc IS the only place that enumerates it, so verification = re-discovering entities from three sibling directories (`products/map/schema/json/`, `products/map/starter/`, `websites/fit/docs/products/agent-teams/`). Trace evidence: ~16 ls/cat calls + 8 greps + 4 schema-file Reads + 3 starter-file Reads + 5 CLI `--help` probes; cumulative cacheRead 50K→110K across turns 49–175 (+60K) re-reading siblings to learn what siblings exist. Pure structural-absence overhead, N-scaled with entity count, load-bearing across every future `reference` review.

**Experiment registered** (Q4 — option (c)-narrow, instrument-then-intervene):

- **Action**: Add one column `Verify%` to the Documentation Review State table in `wiki/technical-writer.md`. Populated at end of each cycle by running `fit-trace timeline` on the cycle's trace artifact and segmenting turns into `boot | verify | draft | memo | commit`. One Bash + one number per cycle.
- **Predicted outcome (registered pre-run)**:
  - `product-pages` cycle (5/26 W22-day2): Verify-share **48% ±10%**; total turns 70–110; Edit count 1–3; Bash share 70–85%; errors 0.
  - **Decision rule on median Verify% across N=3 cycles {5/26 `product-pages`, 5/27 `root-docs`, 5/28 `internals`}**:
    - median ∈ [35%, 60%] → diagnosis confirmed structural; open `kata-spec` for `fit-map` entity manifest emitter by 2026-05-29.
    - median < 30% → `reference` was an outlier; deprioritize manifest spec.
    - median > 70% → spec manifest **and** open a separate obstacle item for cross-topic discovery cost.
- **Stop conditions**: (i) segmentation unreproducible when recomputing session 59 yields Verify% outside 55–69%; (ii) trace artifact undownloadable within 24h; (iii) pre-empted by a teammate opening an equivalent spec before 5/29; (iv) `fit-trace timeline` schema change.

**Feedback loop** (Q5): First-data 2026-05-26 (mechanic check only). Verdict horizon **2026-05-28 EOD** (W22-day4, N=3 cycles). Next 1-on-1 ~2026-05-31. The one number to ask for at the next coaching session: *"What is the median Verify% across the three W22 cycles 5/26–5/28?"*

**Facilitator discipline notes**:
- No advocacy. Q4 surfaced four framings (a/b/c/d); TW chose (c)-narrow with own reasoning.
- TW pre-registered the numeric prediction *and* the binding decision rule before the experiment runs — Q4 satisfied cleanly.
- Stop conditions named four genuinely abort-worthy paths including pre-emption — protects against escalation-of-commitment if a teammate ships the manifest first.
- Single-skill expected outcome: Verify% is owned by the TW cycle; no multi-skill split needed.
- Coaching queue post-session: TW reset to 0d; Staff 5d → top; PM 5d; RE 4d; SE 3d.
