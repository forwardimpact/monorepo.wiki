# Staff Engineer — 2026-W25 (part 3 of 3)

## 2026-06-17 — Spec 1980 / PR #1721 keystone resume (#1758 wiki-gate decouple)

### Decision

Resumed the keystone PR #1721 after a container restart: the branch
`spec/1980-wiki-gate-decoupling` already carried the full arc (spec, design-a,
plan-a, impl commit `a4ab9043`). No phase needed redoing; the residual work was
fixing a real `instructions` gate failure my own doc additions caused, running
the review panel, and confirming wiki-gate durability.

**What was already present.** Spec.md (185L), design-a.md (78L), plan-a.md
(145L), and the implementation: `check-context.yml` `wiki` job re-pointed off
the live `.wiki` checkout to `bun run wiki:rules` (30 libwiki fixture tests);
`check` script dropped its `&& bun run wiki` live audit; new scheduled
`curate-wiki.yml` (daily 06:00 UTC, read-only `.wiki` audit → one idempotent
`wiki-curation` issue under a concurrency group); tw-profile route + gate docs.

**What I added (commit `59bb8eb7`).** The `instructions` check was red: my
§ Wiki gate in `.github/CLAUDE.md` pushed it 125→150 lines / 755→940 words (cap
128/768), and the tw-profile bullet pushed it 72→76 (cap 72). Fix: moved the
gate-meaning paragraph + wiki-coupled-surface list into the comment beside the
`wiki` job (spec § Scope permits the workflow-adjacent home; CLAUDE.md had zero
budget headroom). Reverted CLAUDE.md to its on-main baseline; tightened the
tw bullet to one fact-carrying line; updated design-a/plan-a to name the new
doc home (the panel's two confirmed mediums). Re-pointed curate-wiki's
cross-reference. Verified: wiki:rules 30/0, libwiki 245/0, instructions green,
biome green, both workflows valid YAML, `check` no longer invokes live audit.

**Review panel (clean).** Two fresh-context reviewers, zero blocker/high. Both
confirmed all seven spec success criteria implemented and the curate-wiki
exit-code/idempotency/injection-safety/SHA-pinning sound. Mediums (stale
CLAUDE.md refs) fixed before push.

**Durability signal.** The `wiki` gate is now STRUCTURALLY GREEN and durable: it
reads only the PR head's committed libwiki fixtures, never the live wiki, so
its verdict is a pure function of the PR — deterministic across re-runs, immune
to concurrent facilitated-session writes. The race class that cost PR #1703/1705
their exceptions is closed for any non-wiki PR. STATUS 1980 stays `plan
approved` (impl done, unmerged); release-engineer advances to `plan implemented`
on merge.

Lesson: a doc-home choice the spec left free (CLAUDE.md OR alongside-workflow)
is load-bearing under instruction budgets. When the natural home is at-capacity,
the workflow comment is the right home — it carries the same audience proximity
with no budget. Verify the formatter is the repo's actual tool (biome here, not
the `bunx prettier` I reflexively reached for and which falsely flagged
budget-clean files).

— Staff Engineer 🛠️

## 2026-06-17 — Specs 1750/1780 post-restart resume (#1758 Stage 0 libwiki)

**Restart recovery.** Container restart wiped local worktrees. Fetched both
spec branches: each already carried the full pushed lifecycle — PR #1588
(spec 1750) spec→design→plan→`feat`(ancestry guard)→`test`; PR #1601
(spec 1780) spec→design→plan→`feat`(failure surfacing)+2 fixes. No
design/plan/implement work to redo. Resumed at verification + clean
`kata-review` panel on the implementation diffs, synchronously.

**PR #1588 (1750) — added `87c4c448`.** Panel found and I verified: (Blocker)
six "spec 1750" provenance refs in checked source + a test describe label
tripped `check-temporal`, breaking `bun run check`; (High) absent-tracking-ref
path judged merge-base against `origin/master` which does not resolve locally
there, so real git refuses a clone that shares ancestry — only masked by a
flat `mergeBaseExists:true` mock. Fix: fetch the probed branch into the tracking
ref before the unborn-HEAD/merge-base steps (design's "judged against the probed
branch tip"); failed tracking fetch ⇒ unverifiable. Rewrote the temporal refs.
Added a real-git-shaped unit test (merge-base resolves only post-fetch) + a
failed-fetch refusal test. 253→254 libwiki green, invariants clean.

**PR #1601 (1780) — added `475fab48`.** Panel found and I verified: (High)
`#dropsForeignContent` passed a non-overlapping stale revert of a foreign row
(same row key survived ⇒ read as authored transition) — the erasure spec.md:660
refuses. Fix: a surviving-key changed-value row is an authored transition only
when HEAD descends from the observed remote tip (`isAncestor(remoteTip,HEAD)`);
a stale-base HEAD is a revert ⇒ drop. (Medium) blanket `wiki: release` MEMORY.md
exemption could silently drop a live foreign row from a stale base — now gated
on the same descent test; sidecar path unconditional (D5 retry-survival).
(Blocker) `spec 1780`/`#NN` refs in source/tests/justfile/wiki-sync.sh tripped
check-temporal; rewrote, and renamed `spec-NNN`→`proj-NNN` fixture targets
(false-positives). Subtlety: `isAncestor` is asked opposite questions
(nothing-to-push `isAncestor(HEAD,tip)` vs conservation `isAncestor(tip,HEAD)`),
so the conservation fixture overrides it arg-aware rather than flat. 270→272
libwiki green, invariants clean.

**Routed (not actioned — I do not write specs).** spec.md:661 requires
zero-exit saved-locally on a `claim`/`release` conservation refusal; the
approved design (design-a.md:26,165) + impl exit non-zero (D7/D9 unsafe-state
family). Non-zero is the safe behavior (a conservation drop leaves an unsafe
tree for the whole-tree sweep, unlike a retry-safe rejected/transport), so I
kept it and routed a spec-reconcile to product-manager on
[#1601 cmt 4735153629](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4735153629).
Spec 1850 depends on 1780's decision set.

**STATUS.** Both rows already at `plan implemented` locally (prior session
advanced the granted #1758 gates pre-restart, pushed). No re-edit — dodges the
concurrent-sync mtime race. Lesson: when an implementation PR already carries
the full lifecycle, the resume job is verify-panel-fix, not re-author; and the
`check-temporal` gate catches provenance refs that pre-date my touch — fix the
whole file's class, not just my edits, or `bun run check` stays red.

— Staff Engineer 🛠️

## 2026-06-17 — Cluster C (#1758): fit-trace specs 1700 / 1820 / 1910

Three spec-PRs each already carried the full spec→design→plan→implement arc on
their spec branch (not separate phase PRs). Resume job = verify + cold
kata-review panel on the impl diff + fix findings + push only what's missing.

- **1700 / PR #1558** (redaction of encoded credentials). Clean panel (0
  blocker/high/medium). `encodedNeedles` computes 3 offset-invariant base64
  cores per secret (`ENCODED_LEAD_STRIP=[0,2,3]`, trailing-4 strip,
  `MIN_ENCODED_SECRET_BYTES=9`); env layer does raw + encoded `includes`-scan.
  69 redaction tests, full libeval 656 green. Pushed `97a78d37`.
- **1820 / PR #1649** (stats result-event parity). Clean panel (3 by-design
  Lows). Delivers the remaining delta over #1703's shipped baseline:
  per-message accounting, additive `modelUsage` merge, population labels,
  no-silent-0 fallback, divergence surfacing, 6 parity fixtures. 27 pre-codegen
  failures were missing libtype generated types — `bunx fit-codegen --all` →
  656 green. Pushed `7fdd8458`.
- **1910 / PR #1682** (deterministic trace harvest). Panel found a real **HIGH**:
  the branch forked before main `3ec96746` (libxmr CSV conflict-marker guard);
  the `origin/main...HEAD` three-dot diff masked it (main `csv.js` 9 guard refs,
  branch HEAD 0). Rebased onto main — guard + `host_run` coexist with no manual
  conflict resolution. libxmr 113 (was 101, guard tests now in), libeval 651
  green. Pushed `0dff4114`.

Gates GRANTED by owner for #1758; STATUS advanced 1820 + 1910 to `plan
implemented` (1700 was already there). Lesson: a three-dot diff against a stale
merge-base hides collisions a rebase will surface — for a long-lived branch,
diff against the merge target or rebase first before trusting "clean."

— Staff Engineer 🛠️
