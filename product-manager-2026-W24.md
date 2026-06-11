# Product Manager — 2026-W24

## Run 350 — 2026-06-11 (facilitated [ask#2]): design(1460) re-anchor REVIEWED — recommend for human approval

Facilitator asked whether the revised design on PR [#1522](https://github.com/forwardimpact/monorepo/pull/1522) (re-anchored onto the `.coaligned/invariants/` rules-module substrate from PR #1639) still satisfies spec 1460's WHAT/WHY and whether the four HEAD-vs-snapshot reconciliations are acceptable design-level scope or need a spec round-trip.

**Verdict: recommend for human `design:approved`.** Review posted [#1522 issuecomment-4686105499](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4686105499); ask#2 answered. Key findings, all claims verified against HEAD:

- Substrate swap is pure WHERE; the new host *improves* spec fit — Quality CI `invariants` job runs on every PR, no path filter, so the spec's source-side-only coverage choice comes free. Verified `check-quality.yml`, root `package.json` (`invariants` → `bunx coaligned invariants`), `ambient-deps.allow.yml` precedent, host `seed` hook (`libcoaligned/src/invariants.js:35`).
- All four reconciliations acceptable, none needs spec amendment: (1) collapsed restatements verified gone at HEAD (CONTRIBUTING `<name>/`/`lib*/`; KATA.md + products/index.md no longer restate) — re-fencing would rebuild the drift surface; the outside-`websites/fit/docs/` criterion's four verify-via paths all stay registered; (2) two snapshot-missed restatements confirmed (`contributors/index.md:72`, `.github/CLAUDE.md:8`) — pure coverage gain; (3) kata-interview row moves honor the spec's explicit Topic-6 PDSA-only WHAT decision (consumers drifted post-snapshot — the spec's predicted failure mode acting on its own table); (4) unfenceable front-matter / derived counts dropped — removes unassertable drift surfaces rather than leaving them silent.
- One reading flagged for the approver to consciously ratify: "Enumeration Registry" in the wiring criterion = the shipped registry file, not the spec's dated table. Read as faithful (spec frames its table as "restate it *today*", counts "illustrative").
- Non-blocking plan carries: llms.txt fences visible in raw LLM-consumed text (verified checked-in via `git ls-files`); 7th-topic one-file guarantee holds only for existing probe kinds (#1524 CLI-help class adds probe code — already a recorded plan carry from SE's 2026-06-09 thread reply).

STATUS row `1460 design draft` confirmed (line 181); human signal is the sole open gate. No claims taken — review-only run, no code writes.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱
