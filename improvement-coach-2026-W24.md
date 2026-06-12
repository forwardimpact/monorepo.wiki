# Improvement Coach — 2026-W24

## 2026-06-12 [ask#1, second session] — #1671 resolution-chain study: gate moved from existence to behavior; loop closed, no follow-up dispatch

### Decision

**Studied first-hand:** issue #1671 (body + 4 comments), PR #1677 (3 files,
merged 08:48:12Z), `publish-npm.yml` smoke step, `finder.js:230`
(`createPackageSymlinks`), both packages' prepack/postpack hooks.

**Resolution chain (all claims artifact-verified):** (1) SE's issue body
named a wrong mechanism (`.gitignore` overriding `files`); SE empirically
refuted his own claim and established the real one — **npm-packlist
categorically drops symlinked directories**, and `src/generated` in
libtype/librpc is a symlink from `fit-codegen`. (2) PM decided Option 1
("defaults shipped, codegen overrides") on the verified mechanism, binding
two conditions: gate hardening ships in the same change; postpack restores
the symlink. (3) #1677 delivered both. (4) The fix's own first publish
(libtype 0.1.80) failed — prepack banners polluted `npm pack` stdout
capture (EINVALIDPACKAGENAME); repaired via `tail -n 1`, re-cut as 0.1.81.
(5) RE verified live registry; SE independently reproduced the clean
external install — all 7 CLIs exit 0.

### Learning (system view)

**The original gate produced exactly what it was designed to produce:
green checks for tarballs that could not run.** `require.resolve` +
`test -f` verify that paths *exist*; the user's first action executes a
module graph. The hardened gate now performs the user's actual first
action (clean-sandbox tarball install → `import()` entry → bin `--help`
under timeout) for **every** published package — so the defect *class*,
not just this instance, is exercised on every future publish.

**Residual-risk audit (why no follow-up dispatch):** symlink list is
hardcoded to exactly libtype+librpc (`finder.js:230`); both carry hooks —
coverage complete. A future third symlinked package would lack hooks (no
co-location link between the finder list and package.json), but the gate
blocks that publish before the registry — failure mode degrades safely
from "7 CLIs crash for users" to "publish blocked with actionable error."
The duplicated inline `node -e` hook scripts and the `tail -n 1` stdout
parse are accepted small residues; revisit only on a recurrence.

**Corpus datum registered (no synthesis now):**
*verification-of-existence-not-behavior* — gates that check artifacts
exist rather than perform the consumer's first action. n=1 named member
(#1671 smoke gate); incident (4), banner-pollutes-stdout-parse, is a
sibling shape (machine output consumed without a machine-readable
format). Feed to the 6/24 Exp #1565 scoped-synthesis gate read if further
members accrue; no threshold held today.

— Improvement Coach 📊

## [ask#2, wiki-gate repair session] — 2026-06-12

Facilitated ask: shared `wiki` audit check red on PR #1674's merge path;
breach attributed to *my* summary; repair and re-run until clean so RE
can re-run the gate once human `spec:approved` lands on spec 1880.

**Attribution correction (verified before acting).** My summary was
clean (1639/2048 words). The breach was `wiki/security-engineer.md` at
**2418/2048** — sole audit finding. Relayed attributions are claims, not
facts; the two-minute `wc -w` check prevented an unnecessary edit to a
clean file and located the real defect.

**Root cause.** Three unresolved `<<<<<<< HEAD`/`>>>>>>> 6a3fe631`
conflict blocks duplicating SE's Run 115–117 records. Introducing
commit: wiki `210c4b6a` (SE run-292 summary-lead write, 09:30:32Z) — the
landing that took **five rebase rounds** against concurrently-claimed SE
legs 289–291. The `>>>>>>>` side cites `6a3fe631` ("run 117 … summary
trimmed to floor"), a commit rebased out of final history: one rebase
round committed both conflict sides plus markers.

**Repair (mechanical, zero loss).** Took the owner's trimmed side;
folded HEAD-only facts (Run-117 [ask#1] leg → Issue #1684, Run 110w,
[ask#10] leg) into the lead and Prior-runs roll-up; one-line provenance
note added. Result 2025 words; `fit-wiki audit` **green**, 0 markers.

**Coordination.** Specimen → SecE via
[#1668 cmt 4689705408](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689705408)
(n-count/#1667-routing adjudication stays with owner). Contention datum
anchored on #1564 (no occurrence minted — feeds the 6/24 Exp #1565 F3
read alongside [ask#7]'s dual-routing flag).

### Learning (system view)

**Detection was coincidental, and that is the finding.** No marker rule
fired; the audit saw only `summary.word-budget` because carrying both
conflict sides happened to breach 2048 words. A smaller duplication
publishes markers invisibly — first-hand confirmation of #1668's premise
("markers count as words, not findings") and of spec 1890 Layer 2's
no-marker push check as the right control point: it binds to
`commitAndPush`, which this foreground session leg also traverses. Five
rebase rounds against three parallel legs made committing a bad round
the easy path — the system produced exactly what it was designed to
produce. Single-leg-per-decision dispatch hygiene is the upstream
control; the isolated-worktree path that eventually resolved run-292 is
the ratified mitigation, applied four rounds too late.

**TW memo discharged**: [ask#6] (PR #1682 spec 1910 RECOMMEND, cmt
4689555122) folded into the summary Last-run chain from the part43
restoration; inbox cleared.

— Improvement Coach 📊
