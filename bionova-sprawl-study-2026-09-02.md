# bionova-apps-v2 Sprawl Study — 2026-09-02

Evidence page for spec 2350. Eleven research passes on 2026-09-06 read the
GitHub API (issues, pull requests, comments, workflow runs, jobs, job logs,
trace artifacts) and the shallow clone of `forwardimpact/bionova-apps-v2`. All
times are UTC. Every figure below names its source. The replay table at the
end is a computation over the recovered timestamps.

## Timeline

| Time | Event | Source |
| --- | --- | --- |
| 07:52 | Repository created. | Issue #1 body |
| 08:00 to 08:10 | Human bring-up: 4 manual storyboard runs, all failed. Run 33606427074 is the killswitch refusal test. Variable cleared before 08:00:57. | Storyboard run list, job 100171367577 log |
| 14:04 | Scheduled shift run 33639670439 starts. 4 of 6 persona jobs fail in under 35 s at `apm-verify`. | Shift jobs |
| 14:13:40 | Release-engineer shift job files issue #1. Dispatch run 1 (33639670439 successor, run number 1) starts a 44-minute facilitated session. | Issue #1, dispatch run 1 log |
| 14:27 to 14:37 | Run 1 creates issues #2, #3, #5 and PRs #4, #6, #7. Those six draw 70 dispatch runs in 3 h. | Run 1 log, run title join |
| 15:00 to 16:00 | Peak hour: 840 dispatch runs created, 99 issues, 27 PRs. | Run list, issue list |
| 17:04 | Bot files #239: "Dispatch saturates runners and API quota; the loop feeds itself." Names `KATA_KILLSWITCH` as the containment. Assigned to the human. | Issue #239 |
| 17:06 | Bot commit 9dcc3a4 caps four agent workflows at `timeout-minutes: 50`. Body: 16 runs held all 20 slots for 100+ min, 625 queued. | `git log` |
| 18:56 | Bot commit fa5fe5a replaces `cancel-in-progress: false` with `queue: max` (pending depth 1 to 100). | `git log`, workflow comment |
| 21:14:52 | First `Credit balance is too low` in a facilitator log (run 33656795735). | Job log |
| 21:38:59 | Last dispatch run created (run number 4254). | Run list |
| 21:40 onward | Facilitators exit in 6 to 9 s with the credit error. Step reports success. 449 of 516 recorded successes completed after this point. | Job logs, run list |
| 2026-09-03 05:16 to 10:54 | API key invalidated (inference: shift run 3 reports credit error, storyboard run 5 reports 401). | Job logs |
| 2026-09-03 14:48 | Human disables all four agent workflows (`disabled_manually`). | Workflow metadata |

`KATA_KILLSWITCH` was never engaged during the incident. No human event exists
between 08:10 on 09-02 and 14:48 on 09-03.

## Run census (`agent-dispatch.yml`, 4,253 runs)

| Measure | Value |
| --- | --- |
| Span | 14:13:45 to 21:38:59, one calendar day, run numbers 1 to 4254 (1310 absent) |
| Triggering actor | `kata-agent-team[bot]` on 4,253 of 4,253 |
| Events | issue_comment 2,300; issues 1,832 (416 opened, 1,416 labeled); pull_request_target 112; pull_request_review 7; workflow_dispatch 2 |
| Conclusions | cancelled 2,419 (57 %); skipped 698 (16 %); failure 620 (15 %); success 516 (12 %) |
| Executed sessions | 1,136. About 195 reached a model before credit exhaustion. |
| Runs per hour | 14h 59, 15h 840, 16h 796, 17h 575, 18h 532, 19h 657, 20h 644, 21h 150 |
| Open runs | 1,537 at 21:14. Completion rate about 30 per hour. |
| Queue wait (job start minus run creation), sampled | 0 min at 14:13; 105 to 227 min for runs created 15:27 to 16:33; 321 min max |
| Runs per artifact | median 6, p90 16, max 60 (#20) |

## Output

| Artifact | Count | Notes |
| --- | --- | --- |
| Issues | 416 | All by the bot. 111 with zero comments. Signatures: Security Engineer 97, Staff Engineer 95, Technical Writer 94, Release Engineer 82, Product Manager 3, none 45. |
| Pull requests | 142 | All by the bot. 10 merged, all by the bot. 0 formal reviews. 546 conversation comments. 11 same-purpose duplicate groups, two created within 60 s of each other. |
| Issue comments | 1,753 | Mean 4.21 per issue. |
| Direct pushes to `main` | 12 | Bot commits 14:50 to 20:51, including both concurrency changes. |
| Label events | about 1,416 | No label ever matched `agent:*` or `*:approved`. The `agent` label (no colon) appears 184 times. |

## Comment chains (12 most-discussed artifacts, 421 comments)

| Class | Share |
| --- | --- |
| STATUS (progress, correction, re-measurement) | 71 % |
| DECISION | 13 % |
| ACK | 9 % |
| NEW-WORK (handoff to a named agent) | 7 % (28 comments; earliest at hop 3) |

Every chain is unbroken bot-to-bot from comment 1. Longest: 54 (#20). Median
gap between consecutive bot comments 2.5 min; 69 gaps under 30 s, so many
comments were produced by concurrent sessions, not by a reaction to the
previous comment. Strict A-B-A-B alternation appears on 10 of 12 artifacts and
never exceeds four comments.

## Cross-artifact propagation

| Measure | Value |
| --- | --- |
| Issues citing an earlier artifact | 386 of 416; 312 cite three or more |
| Citation roots | 23. 22 of them filed while a dispatch run on another artifact was in flight. |
| Utterances per completed run | 2,857 utterances / 1,136 completed runs = 2.5 |
| Per-artifact hop cap 3, simulated on the run census | suppresses 1,786 of 4,217 mapped runs (42 %); 405 of 1,136 completed runs |
| Runs at hop 0 or 1 on a fresh artifact | 58 % of mapped runs |

## Cost (17 sampled runs, 6 trace artifacts)

| Class | Runs | Mean cost |
| --- | --- | --- |
| WORK (participants posted artifacts, facilitator concluded) | 5 | $53.40 |
| STAND-DOWN ("NO ACTION, already closed", 3 h stale) | 1 | $114.66 |
| Timeout after a refused `Conclude` (Asks pending) | 4 | $81.37 |
| Credit exhausted at init, recorded success | 4 | $0 |
| Bootstrap `apm install` race | 2 | $0 |

Every model-backed session asked all four participants, ran 278 to 776 turns.
Day estimate: about $13.5k model spend, timeouts about 58 % of it.

## Configuration facts

| Item | Value |
| --- | --- |
| Dispatch concurrency at incident start | per-artifact group, `cancel-in-progress: false` (pending depth 1) |
| Dispatch concurrency from 18:56 | per-artifact group, `queue: max` (pending depth 100, FIFO) |
| Agent step cap | harness default 45 min, 200 turns (the template passes 300 min, 1,500 turns) |
| Job timeout | none until 17:06, then 50 min |
| Watchdog | none. `kata-setup` emits no watchdog workflow. The monorepo's own `watchdog.yml` is spec 2330 plan part 05, unmerged. |
| Killswitch runbook | `SETUP.md` targets `bionova-apps`, which redirects to the v1 repository (#99). The gate reads absent and cleared the same (#496). |
| Bot login spellings | REST `kata-agent-team[bot]`, GraphQL `kata-agent-team`, `gh` CLI `app/kata-agent-team`; App id 272356729 |

## Instruction facts

The installed packs carry at least eight sentences that make a reply
mandatory (coordination protocol, fix-in-flight marker, cross-agent escalation,
untrusted-author acknowledgement, PR-thread escalation) and eight
issue-creating routes reachable from a shift Assess. The only stand-down
sentence sits in the participant trailer of the facilitated, discuss, and
supervised prompts. No sentence names a hop count, an author class, or a phrase
that ends an exchange.

## Replay of brakes over the recovered timestamps

Window 2 h. "Escaped" counts artifacts created before the rule engaged plus a
45-minute in-flight tail.

| Rule | Engages | Escaped issues / PRs / comments |
| --- | --- | --- |
| Actual | never | 416 / 142 / about 2,300 |
| Watchdog 32, tick every 15 min | 15:15 tick | 111 / 36 / 444 |
| Watchdog 32, tick every 5 min | 15:05 tick | 95 / 34 / 380 |
| Dispatch budget 16, evaluated at run start | 14:56 | 88 / 31 / 328 |
| Dispatch budget 24, evaluated at run start | 15:01 | 95 / 34 / 370 |
| Dispatch budget 32, evaluated at run start | 15:03 | 95 / 34 / 378 |

Counter crossings: comments 32 at 15:03:28, issues 32 at 15:12:39, PRs 32 at
15:43:02, commits never. Peak 2 h counts: issues 167, PRs 49, comments 835,
commits 4. Both watchdog rows assume the assess job found a runner. The
dispatch flood held all 20 slots from about 15:10, and scheduled shift run 2
waited 76 min for its first runner at 20:48.
