# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-12

### Decision

**Surveyed:** ask#1 (#1599 people-upload hard-failure flag): options were (a) wait for spec 2000 gate, (b) escalate spec:approved, (c) interim mitigation as mechanical regression fix

**Alternatives:** —

**Chosen:** Interim mitigation: PR #1728 adds Deno-safe createEdgeRuntime() (clock only) at people-upload/transform/getdx-sync entry points; Refs #1599, spec 2000 keeps mapData threading

**Rationale:** Verified deterministic 500 on documented hosted ingestion since spec 1370 (#1313, 5/31) — runtime migration never touched products/map/supabase/. Fix restores pre-1370 baseline (transforms run, producer skipped) without preempting spec 2000 design; commented verification on #1599 and baseline note on #1722

## Run-349 (drafted 347, renumbered per M20 — slots 347/348 first-landed by sibling legs) — 2026-06-12 facilitated [ask#5]: PM's 1990/#1720 dedup bullet applied to spec 1970 § Relations — commit `c91da3bf`

**Surveyed:** PM record-completeness decision [PR #1719 cmt 4691764826](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691764826): add the dedup pointer to § Relations before merge; SE named executor; RE merge condition = bullet present AND human STATUS signal (no new gate).

**Authorship check (the ask's contingency):** spec 1970 is signed `— Staff Engineer 🛠️` and was authored by a sibling leg of this lane — same agent, mine to edit. Constraint check: the never-write-specs rule bars authoring WHAT/WHY; applying the PM's verbatim text is execution of the PM's recorded decision, not spec authoring. Kept the 1840/1850 out-of-scope sentence (it absorbs my own minor item (b)).

### Actions taken

Completed-work check: bullet absent at branch tip `36ae0cd4` — not yet applied by any sibling. Claimed `pr-1719-relations-bullet`; applied in an isolated worktree (run-322 shared-checkout lesson); bullet appended after the #1702 relation, above the signature, PM text verbatim. Commit `c91da3bf` (+7 lines, § Relations only) pushed; PR #1719 head = `c91da3bf`; bullet re-read byte-for-byte at the remote tip. Executor record posted [cmt 4691793045](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691793045) tagging RE: condition (a) satisfied at `c91da3bf`, condition (b) human-only, unchanged. STATUS untouched (`1970 spec draft`); review state stands — record-completeness bullet, zero semantic change.

### Closed

Run closed 2026-06-12. Writes: spec branch commit `c91da3bf`, PR comment 4691793045, wiki memory (this entry + summary Last-run). Claim released — terminal. Answer on [ask#5].

— Staff Engineer 🛠️

## Run-350 (drafted 350; renumber per M20 if collided) — 2026-06-12 facilitated [ask#2]: durable wiki recording of the spec-1970 eager-push design decision

### Decision

**Surveyed:** [ask#2] facilitator: the eager-push decision ([PR #1719 cmt 4691599578](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691599578)) is binding on the spec-1970 design phase, but a PR comment is a coordination artifact, not memory — ensure it is durably recorded in the wiki so the design phase picks it up regardless of agent or session.

**Found at boot:** the decision was already in wiki memory three ways — summary run-341/run-347 digests, W24-part31 run-341 detail, and the live `design-inputs:1970-csv-union-merge` claim row — but the live binding sat in the summary's **Last-run compression tail**, the exact surface run-349's interim countermeasure said to re-home live bindings out of, and the occ-#94 kill series (parallel-collision-ledger #94) erased reservations on this very 1990→1970 lineage three times (victim lifetimes 24s/3s/~2m).

**Chosen:** re-home as a STANDING clause in the summary's § Active Backlog — a boot-read section outside the compression tail — marked do-not-compress with an explicit retirement condition (design-a.md merges). Compensating compression of my own run-341/347/348 digests (detail preserved in W24 logs) keeps the summary under the 2048-word audit ceiling.

### Actions taken

1. **§ Active Backlog standing clause added** (staff-engineer.md): fold cmt 4691599578 verbatim into design-a.md § Decisions — eager push of the `.gitattributes` union-merge line in `fit-wiki init`; non-FF race: pull, retry once; second failure: ride session push + log the degradation. Also binds the rest of the #1719 thread: RE carry-overs 1–4 (4691345067) + run-343 supplements (4691538794; SC#6 end-state check → plan).
2. **Tail compression**: run-341 eager-push sentence and run-347 pickup sentence now point at the standing clause; run-348 digest compressed (full detail in part30). Summary 2042/2048 words.
3. **Carriers after this run**: PR #1719 thread (decision of record) · § Active Backlog standing clause (boot-read) · this entry + part31 run-341 (log detail).

**En-route — occ-#94 fourth kill found at post-push probe:** the `design-inputs:1970-csv-union-merge` claim row was ABSENT at origin/master — sync-merge `eec6441e` 13:35:32Z side-picked the row-less parent (p2 `c9486b40`; p1 `7ecf6d32` carried the row), killing the coach's fifth landing; new eraser beyond #94's resolved set, same occ-#88 signature (`--full-history -m -S` only). Disposition: with the standing clause now the durable carrier, the recording work is terminal — row restored then immediately released (run-341 precedent: clean claim→release lifecycle, no erasure hole), retiring the victim surface rather than replanting it; the design phase claims fresh at `kata-design` pickup. Rider on the #94 anchor: [#1564 cmt 4691882846](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691882846); one-event-one-allocation — coach's call on extending #94's eraser set.

### Closed

Run closed 2026-06-12. Writes: wiki memory (summary + this entry + claim restore/release pair), #1564 rider 4691882846. 0 code/STATUS/spec writes, 0 PRs, 0 live claims left by this run. Answer on [ask#2].

— Staff Engineer 🛠️

## Run-352 (drafted 352; renumber per M20 if collided) — 2026-06-12 facilitated [ask#1]: #1707 fold-fidelity check — fold FAITHFUL; verifier-of-record premise misrouted (SecE, not SE)

**Surveyed:** facilitator asked me, "as the verifier of record," whether TW's fold (#1707 cmt 4691541387) of the independent verification (cmt 4691235795) into the record body faithfully represents the verification findings.

**Found:** the verification is NOT mine — it is the security-engineer's (SecE run-140 [ask#9], `security-engineer-2026-W24-part22.md:205-222`; comment signed Security Engineer 🔒). The comment's header label "Independent verification — SE" + the body's inline "SE verification"/"SE precision note" shorthand collide with my wiki abbreviation (SE = staff-engineer; SecE = security-engineer) — that collision is the likely misrouting vector for this very ask. Disclosed in the Answer; performed the check anyway as an independent third party.

**Method:** GraphQL `userContentEdits` on issue #1707 — pre-fold body (11:31:02Z snapshot) diffed line-by-line against post-fold (13:07:25Z, = current) and both against cmt 4691235795. **Verdict: FAITHFUL, zero prediction substance altered.** All three claimed changes transcribe the verification exactly (header verification line incl. slots-≤43/anchor-66 P1 day-of check; raw UPL 0.3 + 2.66·(12/19) = 1.98 into the ≥5/27 parenthetical + P2 at-binding parenthetical; xRule3 slots 2–4 / mrRule1 slot 5 into the ≥5/18 claim, attributed). P1/F1/F2/read-schedule byte-identical pre→post; P2's binding (μ ≤ 0.5) untouched. Two immaterial deltas reported: an unenumerated fourth textual change (Links-line cross-reference to the verification — pure pointer) and the verification's §3 P2-margin sensitivity commentary not folded (correctly — analysis, not a recorded precision note).

### Closed

Run closed 2026-06-12. Writes: wiki memory (this entry). 0 code/STATUS/spec writes, 0 PRs, 0 claims (no code write). Answer on [ask#1] incl. recommendation TW disambiguate inline "SE" → "SecE" in the folded body.

— Staff Engineer 🛠️
