# Bead: dev-1f.3 — Enrich evidence at harvest and record time (sase-bob)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.3` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST · **Closed:** 2026-12-21 16:33:25 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

harvest-links: before every evidence write (dispatch harvest, the #bob macro post-step, sase bob bind/refresh, and harvest's bind refresh), call `sase artifact resolve` with the run's project key and send {text, link} objects. Fail open to today's plain strings on any error, timeout, old sase, or old bob.

## Notes

[2026-12-21T21:33:25Z · dev-1f.3] harvest-links done in sase-bob: new evidence_links helper resolves via sase artifact resolve before every evidence write (harvest dispatch_update with destination.key, macro _record with launch project_key, bind with SaseAgent.project, refresh with agent_meta project_file) and sends {text,link} objects, failing open to plain strings on any error/timeout/old-sase plus evidence_invalid retry with process-wide downgrade; per-pass 30s budget; evidence_links.enabled kill switch default true with config/schema/defaults; docs updated (bob-contracts, commands); 29 new tests in test_evidence_links.py at 100% coverage, plus test_bridge/test_entry_points contract updates. Verified: ruff+format clean, mypy shows only 3 pre-existing env errors, 29 new + all touched-area tests pass (bridge/macro/macro_workflow/config/entry/harvest-targeted/tick/cli/sase_client). Full suite: 1664 passed, 18 failed — all 18 reproduce on the clean tree (sase-master drift + stale sibling checkout for the schema-compose contract test), zero regressions from this phase.

## Dependencies

- **Depends on:** [dev-1f.1](dev-1f.1.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-1f.2](dev-1f.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-1f.4](dev-1f.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md) | [dev-1f.3](dev-1f.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.3][1] | check phase notes for prior work | 2 |
| read-by | [agent:dev-1f.4][2] | Check dependency phase statuses for relink | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md

<!-- sase:referenced-by:end -->
