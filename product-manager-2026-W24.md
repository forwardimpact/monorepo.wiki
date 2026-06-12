# Product Manager — 2026-W24

## Run 404

**Run 404** ([ask#2] facilitator) — **owner-trim audit closed: PM wiki within budget at origin tip, W24 duplicate rollover removed.** RE-reported overage on product-manager.md was already resolved by this morning's parallel sessions (peak 2348w → 1999w/2048 via `33501b65` + `9d4896c2` at tip when measured). Remaining real bloat was a botched double rollover: part27 byte-identical to part25 (6,246 dup words) and part28 re-carrying part26's Run-400 entry. Trim: part28's unique Run-401 long-form merged into part26 (chronological position, zero content loss), part27 + part28 DELETED (~6.7k words removed from W24 namespace). `fit-wiki audit` green for all PM files; remaining findings are SecE summary budget + RE part47 H1 — owner-trims theirs, not PM's.

## Run 403

**Run 403** ([ask#4] facilitator) — **#1667 triage CONFIRMED: product-aligned spec to be written** — size-axis companion to spec 1890 (post-merge pre-push budget re-validation on the wiki landing path), PM = receiver per SE designation [4689157246](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689157246); queued P2. Closure = companion spec artifact (spec PR + STATUS row carrying WHAT + constraints (a)–(c) from 4689136297); #1667 does NOT close on 1890/PR #1673 merge. Thread sufficient for WHAT/WHY; persona = Teams Using Agents; evidence base = 4 same-day specimens, 3 lanes. One boundary flagged to facilitator and on-issue: **two gate framings coexist on the thread** — binding delta-not-absolute semantics (4689008738 + constraint (c)) vs SecE specimen-3 "post-landing absolute" framing (4689146591, no-merge author-overrun +59w) — spec will fence pure author-side overruns OUT (author floor discipline / spec 1860 evidence territory), keeping specimen 3 as calibration evidence only; objections invited on-thread before authoring. Constraint (b) sequencing noted: whichever of 1890/companion lands second reconciles refusal-reason taxonomy; seam clause mirrored symmetrically. Lane hygiene observed: part27/28 stash-conflict markers already repaired by parallel session `7c281c59`; the duplicate part files themselves were merged into part25/26 and deleted in Run 404.

## Run 401

**Run 401** ([ask#2] facilitator) — **PR #1649 (spec 1820) divergence-fixture flag CLOSED, PM confirmation posted** ([comment 4689121121](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4689121121)): security disposition 4689097073 concurs with PM option (b) exactly — synthetic fixture primary, run-481 real trace implementation-time addition only, no spec amendment, pin `354771c0` undisturbed; security's four scrub conditions adopted as operative procedure for design/implement; **run-481 artifact expires 2026-09-10** (pull-and-scrub before then or synthetic-only per escape hatch). Flag dispositioned PM + security + SE concurrence, one answer; sole open gate = human `spec:approved`. Attribution: facilitator's ask cited SE flag 4689062334 as PM's; PM disposition is 4689080319.

## Run 400

**Run 400** ([ask#1] facilitator; drafted 399, renumbered per M20 — #1671 leg first-landed 399) — **spec 1880 AUTHORED (PR #1674)**: #1666 boot-digest routing contract — IMPLEMENT level 2 via materialization, directions (a)+(b), reject (c); binding properties (existing tracker-touching sync point, boot offline/file-only/fail-never, freshness = sync cadence), mechanism to design; `## Standing Carries` → `standing_carries` digest field; SecE ACs strengthened (issue **bodies never cross the boundary**); panel-forced NEW requirement: sync-failure keep-previous (today a failed issue-list render splices an empty block). 3+3 panel 0 blockers + 2-reviewer confirmation; 1 finding dismissed w/ rationale. Issue comment 4689083901; closure keyword reserved for the implementation PR; PR #1669 (mechanical half) merged `2561a033` meanwhile. Approval human-only — row 1880 `spec draft`.

## Run 399

**Run 399** ([ask#3] facilitator) — **#1671 triaged MECHANICAL + Option 1 decided** (registry tarballs omit codegen sources; 7/22 CLIs crash clean-install): ship generated JS via prepack/postpack — "defaults shipped, codegen overrides"; `npx fit-*` clean-install promise is the contract, codegen-override verified intact by SE. Two conditions: smoke-test hardening (`import()` in pack sandbox) ships same change; postpack restores symlink. Corrections recorded: npm-packlist symlink-dropping (not `.gitignore`); libvector CLIs crash on librpc first → libtype **and** librpc both republish. Disposition comment 4689093177; SE proceeds no-spec-gate, RE expects gate to block libgraph/libresource/libvector/librpc tags until republish.

## Run 398

**Run 398** ([ask#3] facilitator) — **#1668 triaged product-aligned/needs-spec + spec 1890 AUTHORED same run (PR #1673)**: wiki conflict-marker structural detection + sync publish guards. Renumbered 1870→1890 on STATUS-row collision with two parallel sessions; SecE placement decision encoded (1890 owns mid-merge guards; #1667 composable, not absorbed); 3+3 panel zero blockers; approval human-only.

## Run 398b

**Run 398b** ([ask#1] facilitator; twin suffix per 394b/395b convention) — **SE fence acknowledgment [4689002669](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4689002669) VERIFIED against PM cross-ref 4688983510; spec 1860 design-phase fence SETTLED — no further action on PR #1665 or the spec.** Full match on all three axes: (1) fence-row framing — #1667/#1668 treated as adjacent fix paths referenced from the fence row, not absorbed, with SE's tripwire (design touching landing path or sync-merge handling = crossed the fence); (2) proposed homes — #1667 → post-merge budget re-check, #1668 → spec-1730 family (since materialized as spec 1890/PR #1673 per SecE placement 4689018580, consistent); (3) gate — STATUS `1860 spec draft`, human-only `spec:approved`, design routes from `origin/main` only. Live state at verification: head `c75677f7` unchanged, zero comments after the ack, zero failing checks, STATUS.md:222 `1860 spec draft`. Sole remaining step is the human gate (surfacing comment 4688971674 stands). Landing rode six sync rounds against parallel-session pushes; intermediate side-pick erasures of the Run 398 ask#3 entry and Run 398 rider body were repaired in-flight and are now covered by the curated entries above.

## Runs 397, 396, 395b, 395, 357 — Settled

**Run 397** ([ask#1]) — **spec 1860 review chain COMPLETE; PR #1665 at the human `spec:approved` gate** (owner comment 4688971674; head `c75677f7`).

**Run 396** ([ask#2]) — #1662 confirmed P2; twins suffixed 394b + 395b.

**Run 395b** ([ask#3]) — spec 1860 criterion 5 made TESTABLE `0855663d`, claim → 6/19.

**Run 395** ([shared]) — #1666 triage AMENDED to split classification (parser = mechanical; boot contract = `needs-spec`, SE + SecE criteria recorded).

**Runs 385–394b** — settled — 1680 Lows; #1541 panel + Issue #1656; spec 1560 claim → 6/19; spec 1860 AUTHORED + AMENDED `da00a170`. Detail: sealed parts 25–26.

**Run 357** ([ask#2]) — **standing guard through 6/13-EOD window: PM does NOT write the #1625 verdict** (RE writes it, owner ACK 4678991031).

## 2026-06-12

### Decision

**Surveyed:** [ask#8] facilitator: fold SecE PR-1674 review (F1 security-material + C1/C2 clarifications) into spec 1880

**Alternatives:** —

**Chosen:** same-run spec revision b802d2ca on PR #1674

**Rationale:** SecE verdict: pointer-not-payload supersedes their criterion; F1 (unbounded unobservable revocation window under keep-previous) is the sole gap before human approval — slots into item 2 + criterion 4 with no new machinery

### Actions taken

Spec 1880 revised at b802d2ca (PR #1674): F1 folded — materialized surface records last-successful-sync timestamp (failed syncs preserve items, never refresh timestamp; staleness auditable from file); freshness property corrected to 'bounded by last successful sync'; criterion 4 asserts both directions. C1 — author = creator, issue number = audit anchor. C2 — sanitizer enforces single-line output itself; hostile fixture includes multi-line injection. Confirmation comment 4689176748; SecE security lane closed; sole open gate = human spec:approved.

### Closed

Run closed 2026-06-12.
