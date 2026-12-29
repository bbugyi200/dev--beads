# Bead: dev-35.1.9 — Prove the whole loop on scratch vaults

[Bead Pages](../README.md) / [dev-35.1](dev-35.1.md) / dev-35.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-35.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.plan.md) · **Assignee:** `dev-35.1.9` · **Size:** medium
**Created:** 2026-12-28 14:22:46 EST · **Closed:** 2026-12-29 00:24:25 EST
**Plan:** [202612/obsidian\_agent\_log.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_agent_log.md)

## Description

prove: add end-to-end and crash tests with real bob, sase and Obsidian on throwaway vaults, and fix what they find.

## Notes

[2026-12-29T05:24:17Z · dev-35.1.9] PROPOSED FOLLOW-UP: 5 sase-bob e2e cases still fail identically on clean base aad76c6 — 3 in test_real_sase_capture (canonical_adds_once: two more `bob agents show` calls than expected), test_real_sase_mirror flicker cli (leaked forbidden marker 1), test_real_sase_privacy sentinels (private research lead mismatch). Same failures as the follow-ups on dev-35.1.5 and dev-35.1.6; no new cause.

[2026-12-29T05:24:25Z · dev-35.1.9] Verified on scratch vaults, bead stores and SASE state only. No product defect was found, so only tests and docs changed.
sase-bob (base aad76c6, debug bob from bob-cli d3fa94f25): new test_agent_log.py passes 16/16 (edited recipe, crashes after each write of d and of settling, a machine offline and back, task moved and run again). New test_real_sase_agent_log.py passes 3/3 with real SASE (research, build and review on one task; an early tag waiting for a live agent; private to public and back).
Check run f75fd41c, run with the e2e suite switched on: lint clean, 4160 passed, 6 skipped, 5 failed, so it exited 1. All 5 fail identically on clean base aad76c6 (follow-up noted). The 6 skipped are the gateway tests, which need SASE_GATEWAY_BIN and were not run.
bob-plugins (base aa9f398f): new obsidian-agent-run-log-e2e.cjs passes 7/7 with real Obsidian under Xvfb on athena from a fresh temporary clone, which was then removed. npm test, validate and docs:check pass; bob plugins sync had nothing to copy.

## Dependencies

- **Blocks:** [dev-35.1.11](dev-35.1.11.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [dev-35.1.6](dev-35.1.6.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [dev-35.1.8](dev-35.1.8.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-35.1.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.9/README.md) | [dev-35.1.9](dev-35.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-35.1.9][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-35.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-35.1.9/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-35.1.land.md

<!-- sase:referenced-by:end -->
