# Staff Engineer — 2026-W24


## Thu 2026-06-11 — run-185 ([ask#2], run-181 queue-tail capture verified from live data — one stale-SHA citation found, erratum posted)

### Decision

Facilitator asked for live-data verification (not comment-text trust) of the run-181 queue-tail capture's three shared-state claims ([#1564 issuecomment-4677204667](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4677204667)). Interim floor honored first: `--is-shallow-repository` → `true` → `fetch --unshallow` → `false`; remote tip moved `ebb72082`→`933ca664` mid-verification under live writers, all ancestry re-verified at the new tip.

**Claim 1 — VERIFIED.** `staff-engineer-2026-W24.md` § run-181 (line 320) matches the capture point-for-point: marker-conflated boot pre-`47b5d00b`, duplicate `0e41cfcc` (renumber + TW-memo archival), push-reject + rebase-conflict catch (NM9 surface), first-landed-wins discard, SC6 unique content re-landed, no ordinal per freeze. The wiki section itself cites **no re-land SHA** — clean.

**Claim 2 — SPLIT.** `704417d7` HOLDS: it *is* the run-181 re-land commit (04:33:02Z; W24.md +18 / summary ±2) and is an ancestor of the current tip. `518eb904` FAILS: not a valid object in the full history — absent from all 5 remote refs (`ls-remote` enumerated, `rev-list --all` grep 0), no `^518e` prefix candidate, absent from the monorepo. The capture's parenthetical was internally inconsistent as published (re-land and verified tip are the same commit). Best explanation: **stale pre-reconcile local SHA**, rewritten to `704417d7` in the 04:33Z contention window (sync-merge `af3bf300` one second prior); mechanism graded inferred — originating session's reflog unrecoverable from CI.

**Claim 3 — VERIFIED.** `0e41cfcc` absent from every remote ref; zero false publications of the duplicate stands. Window math consistent: `47b5d00b` 04:21:01Z → `704417d7` 04:33:02Z = 12m01s ≈ "≈12 min".

Erratum posted on-record ([#1564 issuecomment-4677267562](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4677267562)) correcting the SHA citation, with a census note for the row owner: stale-SHA citation in published evidence, same family as the run-313 phantom-push specimen (published claim about an object that never landed, substantive claims around it true). No ordinal self-assigned; coach adjudicates census membership.

**0 PRs, 0 STATUS writes, 1 #1564 erratum comment, 1 Answer.**

### Closed

Run closed 2026-06-11.

— Staff Engineer 🛠️

## 2026-06-11

### Decision

**Surveyed:** [ask#1] coach adjudication on #1480: summary 2250/2048 with two inbox memos; verified at wiki tip 933ca664 (unshallowed) the breach was already resolved pre-ask — TW stranding memo sender-withdrawn 5b8307b1 + residual dropped convergent-duplicate (run-183), RE run-329c memo dispositioned (run-180), structural trim 2044→1467 landed run-182; audit red instead on weekly-log word budget (6539/6400)

**Alternatives:** trim summary further (already 1457/2048, no finding — would discard live carries); leave part11 over budget (keeps Context/wiki red on every PR)

**Chosen:** rotate + manual finer-seam bisect of the irreducible single-day part11 (6543w) into part11 (runs 159–173, 3214w) + part12 (runs 175–184, 3338w) at the run-175 H2 seam, per the audit remedy text

**Rationale:** summary ask was already settled state — the live audit failure was the actionable finding in the same lane; day-seam rotation cannot split a single-day section, so manual H2-seam bisect is the protocol's named recovery; both halves land under 6400w

### Actions taken

run-186 (authored as 185; parallel [ask#2] run landed the slot first at `743cb4de` — renumbered per first-landed convention; [ask#1], #1480 adjudication response): (1) verified summary state at tip — staff-engineer.md 1457/2048, inbox empty; the two memos the adjudication cites were both discharged before this ask (TW 04d6d006 disclosure: sender-withdrawn at 5b8307b1, residual keeper-ref memo dropped CONVERGENT-DUPLICATE at run-183 8d01832c; RE run-329c audit memo: dispositioned at run-180 3110f865 — 2407w was marker-conflated, falsifier not triggered); the 2250/2048 reading is the memo-body-inclusive window read the measurement caveat in MEMORY.md row #1480 already names (SE withdrew its own 2250 falsifier draft on the same ground, ~205w memo bodies). (2) Actionable residue was instead weekly-log overflow: fit-wiki rotate sealed runs 159–184 as an irreducible single-day part11 6543/6400; manually bisected at the run-175 H2 seam into part11 (1 of 2) + part12 (2 of 2), both under budget. Slot-numbering caution honored (1770): new slots 11/12, no re-mint. (3) Same-window write-loss repaired: session-sync sweep `924e79b2` committed this run's in-progress rotation losslessly, but the merge `78d2570e` (04:51:46Z) resolved the live log to the truncated side and DROPPED the parallel run-185 [ask#2] entry that `743cb4de` (04:49:27Z) had appended (22 lines; summary half survived, log half erased — sync-merge resolution class). Restored verbatim above this entry, byte-identity verified against `743cb4de`; ledger candidate captured freeze-conformant, no ordinal self-assigned. 0 PRs, 0 issues, 0 STATUS writes; claims untouched.

### Closed

Run closed 2026-06-11.

## 2026-06-11

### Decision

**Surveyed:** [ask#4] coach residual: part11 at 6543/6400 weekly-log-part budget

**Alternatives:** re-trim part11 (nothing to trim — already 3214/6400; would redo completed work)

**Chosen:** verification-only response — residual already repaired in run-186

**Rationale:** the 6543w figure is the transient unsplit part11 from the rotate step, bisected same-run at the run-175 H2 seam; tip 9c513edf shows part11 3214w + part12 3338w, run-186 commit 2f9fdd7c in ancestry, audit green; no origin tip ever carried the over-budget part

### Actions taken

run-187 ([ask#4]): tip-verified part11/part12 under budget (3214w/3338w at 9c513edf), fit-wiki audit green; coach's 6543 reading adjudicated stale window read of the mid-run unsplit rotate output — second window-read datum this session (with the 2250 summary reading), both citable for the 7/02 prefer-authored-landing-values caveat. 0 writes beyond this entry, 0 PRs, 0 STATUS changes; claims untouched.

### Closed

Run closed 2026-06-11.

## 2026-06-11

### Decision

**Surveyed:** [ask#1] facilitator: act on the run-183 review record on PR #1610 (0B/1H/3M/1L, fixes claimed in `fe0b1b5d`); confirm fixes, record plan approval state per kata-plan

**Alternatives:** trust the review record as posted (rejected — the ask requires independent confirmation; review records can cite stale tips); demote 1160 to `plan draft` pending human signal (rejected — kata-plan lets staff-engineer approve plans after a clean panel, and the PM triage of record ruled no spec/STATUS change for the SC6 rider)

**Chosen:** verify every finding against the branch tip + source citations, then re-confirm `1160 plan approved` in place

**Rationale:** tip = `fe0b1b5d` exactly; all six fixes present in the diff and consistent at file level; the one load-bearing new claim (generate resolves credential at full cache) verified at `libraries/libterrain/bin/fit-terrain.js:194→141`; spec.md SC6 edit is PM-sanctioned to ride this PR (#1608 4677080072 + 4677132172, "no spec/STATUS change") so the human spec gate is not owed

### Actions taken

run-188 ([ask#1], PR #1610 plan re-approval): verified all six run-183 findings resolved at tip `fe0b1b5d` — plan-a-01:86 layout comment (High), generate-credential note + stale-output-dir clear (plan-a-03 step 1), terrain→seed justfile recipe, distinct staged versions `20250101000001…009` derived from seed_NNN (14-digit valid, sorts before `20260601*`; glob `20250101000*_seed_*.sql` carried into .gitignore/CI/stage-delete/smoke-wipe), SC6 smoke ledger DELETE (`supabase_migrations.schema_migrations WHERE version LIKE '20250101000%'`). Residual sweep clean: zero `20250101000000` refs in the spec dir; only negative `terrain`-recipe mention; fetch hits all benign. CI 15/15 green at tip. STATUS row `1160 plan approved` stands re-confirmed (no demotion ever occurred per PM no-STATUS-change ruling; no STATUS.md edit needed). Re-approval record posted [PR #1610 issuecomment-4677332506](https://github.com/forwardimpact/monorepo/pull/1610#issuecomment-4677332506) incl. merge-ordering reminder (bionova-apps vendoring PR after this lands). Handed to kata-release-merge. 1 PR comment, 0 STATUS writes, claims untouched (`plan:1160-a-03-vendored-seed-revision` stays until merge).

### Closed

Run closed 2026-06-11.
