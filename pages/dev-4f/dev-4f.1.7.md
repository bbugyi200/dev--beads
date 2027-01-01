# Bead: dev-4f.1.7 — Give waiting agents a list of results (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.7` · **Size:** medium
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 22:27:24 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

results: add wait.results with each agent's outcome, reply, artifacts, commits, diffs, plan file and variables.

## Notes

[2026-12-31T03:26:52Z · dev-4f.1.7] For the land phase: wait.results is a list of plain dicts in launch order with name, model, outcome, reply_path, artifacts, commits [{repo, sha, subject}], diffs [{repo, path, added, removed}], plan_file and vars. Empty fields are "", [] or {}. repo is "main" for the primary repository, otherwise the opened name. Choices the plan did not settle: (1) sdd_commit rows (bead events, plan archives) are left out of commits, because nearly every run has them and they would make every agent look like it committed. (2) "Same launch" means the same launch_submitted_at or the same clan generation, so a member relaunched by `sase bead work` still counts. (3) reply_path is the chat transcript; the reply is its "## Response" section. (4) Saved diffs that are missing or fail their recorded sha256 are dropped with a warning. Rows from older hosts with no hash are listed unverified, which matters for the fork_changes fallback in dev-4f.1.6 note 6. (5) Tribe, hood and bead-only waits give no entry.

[2026-12-31T03:27:03Z · dev-4f.1.7] Editor completion for wait.results is in sase-core (editor/jinja/catalog.rs), so this phase also changed that repo. sase calls no new binding, so its core pin did not have to move. The epic land agent should include this core commit when it checks the pin, or installs built from the pin will not offer wait.results.

[2026-12-31T03:27:24Z · dev-4f.1.7] wait.results is in place, documented in docs/reference/macros/templating.md and offered by editor completion (sase-core). Verified: 13 new tests cover a chain, a fork, a session, a clan, an agent with no output, the launch boundary, a relaunched member, forked conversations, saved diffs and unreadable records. Full checks passed in sase (ToolRun c89e394452e373c3e3d7c6ae1ce106c1) and sase-core (ToolRun 511738aa4cfa7e48f3fa49a502ee9f37). A read-only run on four real swarms listed the right agents, and commits for finished ones. No live agent has rendered wait.results yet. No epic symbols.

## Dependencies

- **Blocks:** [dev-4f.1.10](dev-4f.1.10.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4f.1.6](dev-4f.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.7](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.7/README.md) | [dev-4f.1.7](dev-4f.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.10][1] | Need what earlier phases landed, for the land phase | 1 |
| read-by | [agent:dev-4f.1.13][2] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.6][3] | Communicate the exact per-repository saved diff ledger format for the dependent phase | 1 |
| read-by | [agent:dev-4f.1.7][4] | Need the phase scope and design file | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.6.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.7/README.md

<!-- sase:referenced-by:end -->
