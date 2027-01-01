# Bead: dev-4f.1.2 — Make a bare %wait cover the whole previous step (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.2` · **Size:** small
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 17:46:14 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

waits: after a fork, a bare %wait waits for every variant instead of the last one.

## Notes

[2026-12-30T21:46:12Z · dev-4f.1.2] PROPOSED FOLLOW-UP: sase-core typed_units strips %model and project refs inside %{...} branches — in multi-segment typed prompts (e.g. `%{%m:opus | %m:sonnet} Build --- %wait %proc(...)` or `%proc(...) --- %wait %{+bob-cli | +sase} do x`), crates/sase_core/src/agent_launch/typed_units.rs extracts directives and project refs from inside %{...} instead of skipping alternation bodies, leaving `%{ | } ...` on the planned AgentUnitWire.

[2026-12-30T22:45:58Z · dev-4f.1.2] PROPOSED FOLLOW-UP: sase git rebase --continue fails when ambient GIT_EDITOR=false (breaks bead store publication and 22 sase check tests under Antigravity) — src/sase/sdd/_repository_integration_repair.py:173 (plus publication_diverged_replay.py:151, _git_sync_ops.py:51, _git_commit_sync.py:186) passes `-c core.editor=true` to `git rebase --continue`, but git gives `GIT_EDITOR` precedence over `core.editor`. Under Antigravity (`GIT_EDITOR=false`), bead conflict-resolution rebases fail with `error: there was a problem with the editor 'false'`; in `sase tool run check` (7b743a532edb4d178259d68d7af52251: 21108 passed, 23 failed — 14 KNOWN + 5 NEW + 4 others; 22 from this error + 1 KNOWN timeout), all 5 NEW failures plus 2 sampled bead-sync failures passed when re-run with `GIT_EDITOR=true`. Fix: set `GIT_EDITOR=true` in the subprocess env for non-interactive `git rebase --continue` calls.

[2026-12-30T22:46:14Z · dev-4f.1.2] Implemented phase waits in sase: bare %wait after a fork, project cluster, or project-split macro swarm now waits for every agent of the previous step (rewriting to planned names via %wait(a, b) when all are known, or passing all predecessor identities via SASE_AGENT_PREDECESSOR_CONTEXT when any name is unknown or wait is macro-introduced); typed launches rewrite bare %wait across multi-unit steps to %wait(unit=...) and settle fan-out agent units only after every spawned agent settles; bare #fork still targets the last agent and explicit waits stay unchanged. Audited 202 loaded macros, 26 plugin macro files, and 22 workflows (0 bare %wait after a fork). Updated all 4 reference docs. Verified: sase tool run check (run 7b743a532edb4d178259d68d7af52251) passed all 18 fmt/lint/symvision/validation/docs stages and 21108/21131 scoped tests; all 22 non-timeout failures were pre-existing GIT_EDITOR=false bead-rebase errors (plus 1 KNOWN timeout), and all 5 NEW failures plus sampled bead-sync failures passed when re-run with GIT_EDITOR=true (recorded as PROPOSED FOLLOW-UP).

## Dependencies

- **Blocks:** [dev-4f.1.8](dev-4f.1.8.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.2/README.md) | [dev-4f.1.2](dev-4f.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.13][1] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4f.1.4][3] | Sibling phase context for the plan phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.2/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.4/README.md

<!-- sase:referenced-by:end -->
