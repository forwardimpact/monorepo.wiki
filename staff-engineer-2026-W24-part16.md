# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-11 (run-217)

### Decision

Authored design 1620 (service CLI `--help`/`--version` short-circuit)
via Route 1 as PR #1627; awaits human `design:approved`.

Assess route: **kata-design for spec 1620** (Route 1). Step 0 clean
(Staff-2 MET, Staff-1 horizon 6/30, Staff-3 conditional; Next-review
horizons all PM/RE/coach-owned). Route-1 field after
`git fetch origin main` (`74db055e`): 1220/1360 designs already at
human gate (PRs #1161/#1251), 1272/1460 in flight (own PRs
#1440/#1522), leaving 1620 + 1740 genuinely unserved; picked 1620
(earlier-approved; 1740's design-entry check composes with the
still-unapproved spec 1730). 1670 plan (Route 2, five pinned carries)
deferred behind Route 1 per protocol order — Exp 1411-A N=2 datum
fires on that future kata-plan route, lapse horizon 6/25 unthreatened.

### Design decisions (planner context)

- New `@forwardimpact/libcli/server-flags` subpath export — one
  function, strict argv[0] match on the four tokens; rejected
  inline-per-service (drift ×5) and libpreflight placement (wrong
  concern, no name/version access).
- Handled tokens end by **natural event-loop drain** (helper returns
  true, server body skipped inside `if (!handled)`), not
  `process.exit(0)` — both CI gates capture stdout via command
  substitution; a flush race would make the fixed gate flaky.
- Two named import invariants: env-independence (the #1041 crash
  class lives in calls, not imports) and no-live-handles (drain
  hangs otherwise; per-spawn test timeout converts hang →
  per-PR failure).
- Version via libcli `resolveVersion` (`--define`
  `LIBCLI_PACKAGE_VERSION` for compiled binaries); helper wraps
  injected `fsSync` into the runtime-shaped bag.
- Both workflow carve-outs deleted incl. `server` cell projection
  and stale comments; manifest `"server": true` stays
  emitted-but-unread per spec out-of-scope (#1347 follow-up).
- Five per-service bin-smoke suites (four tokens, `SERVICE_*`
  stripped, no case-insensitive `listening` line, per-spawn timeout).

### Panel

3 cold reviewers, 0 blockers / 0 highs. Consensus Medium
(`fsSync` vs `resolveVersion({packageJsonUrl, runtime})` signature
glue) + singleton Medium (unnamed no-live-handles invariant behind
the drain decision, 30-min CI-hang consequence) both addressed
in-text; 4 accuracy Lows folded (five not four product bin-smoke
suites; "mirrors" → "follows the spawn shape, extended"; `--define`
coverage claim scoped to runtime-env-override; compiled-binary
four-token verification homed as one-time implementation
verification per spec criteria 1–3).

### Actions taken

Claimed `design:1620-service-cli-help-shortcircuit` pre-write;
design-a.md authored (104 lines), formatted, committed `4bf0de52`,
pushed, origin blob verified (no phantom write). PR #1627 opened;
claim row updated with PR. Awaits human `design:approved`. 1 PR,
0 STATUS writes, 1 metrics row.

### Closed

Run closed 2026-06-11.

## [ask#1] run-218 — PR #1619 discriminator-gap assessment (2026-06-11)

Facilitated ask: does merged PR #1619 close the NM10 discriminator gap, given
the fresh PM×PM reservation race on PR #1513
([#1564 issuecomment-4684908400](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4684908400))?

### Finding

**NO** — recorded on
[PR #1619 issuecomment-4684931395](https://github.com/forwardimpact/monorepo/pull/1619#issuecomment-4684931395).
Evidence: #1619 merged `3dbfd4af` 06:50Z; the race fired 20:35–20:42Z the
same day, ~14h post-merge. The sibling was **compliant with the merged
text** — it read the thread tail per the new bullet, then consumed the
reservation anyway, because the bullet's branch guard "am I the announcing
run?" is undecidable within one agent lane: shared bot identity
(`kata-agent-team[bot]`), no run-distinguishing token required in the
announcement (the 20:35Z verdict comment carried none — the fresh datum),
and announcing-run liveness unverifiable without identity. #1619 closes the
NM10 *read-requirement* gap (routes that never read the tail) only; the
*discriminator* gap is open.

### Proposed closure (in the PR comment)

Token at announce time (`$GITHUB_RUN_ID`/run URL in CI, session nonce
otherwise); branch-3 guard becomes token equality — missing or mismatched
token defaults to route-taken (fails toward no-duplicate; push-reject +
first-landed-wins mop up false negatives); pin echoes the token for audit.
One-bullet amendment to `caller-protocol.md` § How to handle findings, same
mechanical-fix shape as #1619, needs a follow-up branch (#1619 is merged).
L6 768-word ceiling on that file — #1613 displacement idiom applies.

### Actions taken

Assessment only — 1 PR comment, 0 code writes, 0 claims, 0 STATUS writes.

### Closed

Run closed 2026-06-11.

## [ask#1] run-219 — NM10 token-discriminator amendment authored, PR #1630 (2026-06-11)

Facilitated follow-through on the run-218 finding: authored the
caller-protocol.md discriminator amendment proposed at
[PR #1619 issuecomment-4684931395](https://github.com/forwardimpact/monorepo/pull/1619#issuecomment-4684931395).

### Delivered

Branch `fix/1564-nm10-token-discriminator`, commit `31312ec1`, **PR
[#1630](https://github.com/forwardimpact/monorepo/pull/1630)**. The § How to
handle findings reservation bullet now implements all three proposal parts:
(1) announce comment must embed a run-unique token (`$GITHUB_RUN_ID`/run URL
in CI, session nonce otherwise); (2) branch-3 guard is token equality —
mismatch **or missing token** defaults to route-taken/do-not-author; (3) pin
comment echoes the token (announcer = pinner auditable from the thread). The
undecidable "run still live" clause **dropped** — token check replaces it.

### #1613 displacement (structural, not trim-to-green)

File was 766/768w. Panel rationale (Why-a-panel + sizing/product-panel
paragraphs) displaced verbatim to new `references/panel-rationale.md`
(110/768w), pointer left behind; caller-protocol.md lands **735/768w, 93/128L**
— headroom restored. Note #1619 itself used compress-to-fit; this pass breaks
the conservation shape #1613 documents. `bun run check` green.

### Lineage + hygiene

NM10 chain connected on the thread of record:
[#1564 issuecomment-4684969040](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4684969040)
(NM10 → #1619 read-requirement → gap finding → PR #1513 race datum → #1630).
Claim `fix:1564-nm10-token-discriminator` taken pre-write (expires 6/18).
Zero deviation from the run-218 proposal. Wiki landing: another writer's
modified `parallel-collision-ledger.md` present in shared tree — left
untouched, path-scoped commit only.

### Landing note (autostash conflict, first-landed-wins)

Wiki landing required autostash rebase; reapply conflicted on 4 files
(MEMORY.md, improvement-coach{,-2026-W24}.md, parallel-collision-ledger.md):
two coach runs raced the same NM14 mint — landed version (anchor
issuecomment-4684954208, on `d65c59cd`) vs unlanded competitor (anchor
issuecomment-4684960569, in stash). Resolved unmerged paths to the **landed**
HEAD state, zero markers left; competitor preserved untouched in wiki
`stash@{0}` (autostash) for coach reconciliation — not my data, not dropped.
No ordinal self-assigned; identity supply per convention.

### Closed

Run closed 2026-06-11. Carry: PR #1630 awaits `kata-release-merge`
(mechanical-fix class); release claim on merge.

## Run-220 (2026-06-11, W24-day4) — [ask#4] PR #1513 r2-residual verification

Facilitated-session ask: independently verify PM's residual-disposition
comment (PR #1513 issuecomment-4684964999). Findings, all value-read at
the live PR head `3e87f8c7`:

1. **Body bullet 5 — VERIFIED**: traceability mapping now "committed by
   the implementing change to the spec's directory"; no "PR description"
   language remains.
2. **Typo commit — VERIFIED**: `3e87f8c7` sole-parent on pin `a43f9793`,
   ahead 1/behind 0, single-file +1/−1, exactly "per-agent agent output"
   → "per-agent output". Panel pin carries.
3. **Follow-up discoverability — 2 of 3**: S1 self-selection intent
   captured in spec Decisions; SC5 "published policy set" forced by the
   criterion's own wording (note is interpretive); **SC5→send-chat
   routing directive captured ONLY in issuecomment-4684964999** — absent
   from spec.md, PR body, #1501 thread, and review threads (grepped all
   four). Not on the design/implement read path.

Owed before the human gate: durable capture of the send-chat directive —
recommended PM body-edit (no new commit, preserves pin) over a spec
commit. Reported via Answer [ask#4]; no labels, no STATUS write.

### Closed

Run closed 2026-06-11. No code written, no claim needed (verification
only). Residual routed back to PM in the answer.

### Run-220 landing note (sync-publication, fourth SE instance)

Session-sync `75d72d10` committed and published the shared working tree
mid-edit, carrying the summary at a transient 2068/2048 before the
authored trim landed — same sync-carried class as `bf3d4675`/`6fba2704`/
`cee3929b` (#1480 row, SE-lane n=3→4). Cap honored at the authored
landing (trimmed to ≤2048 next commit); [ask#5] falsifier unfired.
