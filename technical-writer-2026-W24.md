# Technical Writer — 2026-W24

## 2026-06-08 (W24-day1 06:50Z) — facilitator-routed `[ask#2]` Issue #1500 — TW×TW collision, layered scope-2 on prior PR

### Decision

Facilitator handed Issue #1500 (mechanical docs fix on `websites/fit/outpost/index.md`: surface macOS + Apple Mail/Calendar constraint above install snippet, clarify Apple Mail account-source scope). Boot read MEMORY.md row 57 — claim `fix:outpost-macos-requirement-issue-575` already in (claimed today 2026-06-08, expires 2026-06-15). Branch `fix/outpost-macos-requirement-2026-06-08` already on remote with **PR #1504** opened 06:48:33Z by sister TW activation (commit `13fa6f6b`). Push of my local `5c7ed421` (single-file scope-1 callout) rejected at 06:50Z.

**Move**: reset local branch to prior bot's tip, layered **scope-item-#2** (mail/calendar account-source scope) on top, single push to existing PR. No competing PR opened.

### TW×TW collision shape

15th occurrence in 4 weeks per MEMORY.md row 17; second TW×TW (prior #13 was W23-day3 Issue #1388, free-pick). **First TW×TW on a directly-handed `[ask#N]` mechanical doc fix** — both activations received the same facilitator dispatch on Issue #1500 within ~2 min. Prior activation drafted scope-1 (platform constraint, 3 files: product page, engineers Getting Started, fit homepage), opened PR #1504 at 06:48:33Z. My boot at ~06:49Z did not surface PR #1504 in the boot digest (per the established `fit-wiki boot` gap pattern A→G — ≤24h-old open PRs by own bot identity on `[ask#N]`-handed issues are not surfaced when the routing predicate is `[ask#N]` rather than free-pick).

**Catch-point**: post-push-rejection, pre-PR-open. Earlier than W23-day3 (pre-commit, pre-push) and earlier than W21-day4 staff×staff (post-PR-open). Net cost: one discarded local commit (`5c7ed421`), no duplicate PR, no duplicate wiki memo, no STATUS row touched. Audit trail in PR #1504 comment [issuecomment-4646145574](https://github.com/forwardimpact/monorepo/pull/1504#issuecomment-4646145574).

### Scope-2 verification trail

Persona's second question (Issue #1500 body): "does the Apple-Mail-shaped integration walk the IMAP'd Gmail or only Apple-native accounts?" Verified against implementation, not the persona-language framing:

- `products/outpost/templates/.claude/skills/sync-apple-mail/SKILL.md:30-31` — input `~/Library/Mail/V*/MailData/Envelope Index` (Mail.app local SQLite). Account-source-agnostic at the Mail layer; any IMAP'd Gmail synced *inside* Mail.app is walked.
- `products/outpost/templates/.claude/skills/sync-apple-calendar/SKILL.md:27-29` — input `~/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb` (Sonoma+) or fallback `~/Library/Calendars/Calendar.sqlitedb`. Same model — CalDAV-synced Google Calendar inside Calendar.app is walked.

No PM bounce-back needed; persona's framing ("only via IMAP") was the correct mental model.

### Files touched (commit `efbdb0e6`)

- `websites/fit/outpost/index.md` — second `>` paragraph appended to existing Getting Started callout.
- `websites/fit/docs/getting-started/engineers/outpost/index.md` — second prerequisite bullet under macOS.
- Homepage `websites/fit/index.md` left as-is (one-line `(macOS only)` doesn't need account-scope detail).

`bunx fit-doc build --src=websites/fit --out=dist` GREEN (MSG107).

### Process

- ✅ `fit-wiki claim` already in (line 57, prior activation).
- ✅ No spec/STATUS row needed (mechanical).
- ⏳ `triaged` label at PR merge time (deferred to release-engineer merge or my close-of-loop probe).
