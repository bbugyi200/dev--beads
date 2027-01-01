# Bead: dev-4f.1.13 — Prove the eight cases and turn it on (sase-bob, sase-core)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.13` · **Size:** medium
**Created:** 2026-12-30 16:19:55 EST · **Closed:** 2026-12-31 17:34:30 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

proof: real-SASE end-to-end tests for the eight cases, user docs, the editor check, and the default switch.

## Notes

[2026-12-31T17:06:06Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent killed (agent dev-4f.1.13)

[2026-12-31T17:26:37Z · sase-2a7] WHY THE FIRST RUN WAS KILLED (from sase-2a7; not remaining work): its own e2e harness did it. The isolated driver has no systemd-run on PATH, so the real detached runners that `sase bead work` started stayed in this agent's sase-agent scope. When the first inner runner exited at 12:05:57, its exit scope sweep sent SIGTERM to every other process there, including this agent's runner and provider. Until sase is fixed (sase-2a7), set SASE_DETACH_SCOPE_DISABLE=1 in the environment of the e2e world before it launches any real runner; that turns the sweep off and changes nothing else there. Also seen: before that kill, both inner agents had failed with "workflow_name: expected word (no spaces), got 'git-Sase Lab'", from the launch tag #git(Sase Lab).

[2026-12-31T22:34:01Z · dev-4f.1.13] PROPOSED FOLLOW-UP: Move the sase core pin to include this phase's sase-core commit — run `just ratchet-core-revision` in sase. The core commit refuses a project ref that opens a later step of a block (before, it silently moved every step to that project) and lets the macro language server accept `---` and `%{ }` in a block. It adds no binding, so nothing breaks meanwhile, but neither change reaches users until the pin moves. Rollout order: update sase on a host before sase-bob, because swarms are now on by default and `sase bob doctor` reports an error when that sase cannot plan swarms.

[2026-12-31T22:34:05Z · dev-4f.1.13] PROPOSED FOLLOW-UP: Approving a plan from an agent that waited logs a traceback — with `%wait` and `#plan` in one prompt, src/sase/axe/run_agent_exec_plan_accept.py:226 calls sdd/_expand.py, which logs "Spec prompt expansion failed, using raw prompt" with "'wait' is undefined". Approval still works; the plan's spec keeps the raw prompt. Seen in the sase-bob e2e scenario `plan`.

[2026-12-31T22:34:10Z · dev-4f.1.13] PROPOSED FOLLOW-UP: SASE's launch scratch key is unique only within one SASE home — it is `<project display name>-ws<N>-<second>`, while the process search is machine-wide. Two SASE homes with the same project name can take each other's runners for their own, and a retry then says "it can still write to workspace #11". The new sase-bob swarm tests avoid it with a project name per test world.

[2026-12-31T22:34:15Z · dev-4f.1.13] Known failures, not chased: the full sase-bob e2e suite fails the five cases tracked in dev-3o with the same messages. Six gateway cases did not run, because SASE_GATEWAY_BIN was not set.

[2026-12-31T22:34:30Z · dev-4f.1.13] All eight cases pass with real runners, finalizers and Git remotes against source builds of sase, sase-core and sase-bob (only the models are scripted): 8/8 in the new tests/e2e/test_real_sase_swarms.py, plus the unchanged blocks test (1/1) and research tests (10/10) for case 8. Both plan examples pass, and a #plan fork asks for approval once. bob_sase.swarms.enabled now ships as true, the user docs are in docs/dispatch.md, and the macro language server accepts --- and %{ } in a block. Defects fixed on the way: a project ref opening a later step silently moved the whole swarm (sase-core); #git failed for a project name with spaces, and a canceled swarm's card counted saved diffs as landed commits (sase). sase tool run check succeeded in sase-core, sase and sase-bob; afterwards only one docstring in sase was rewrapped, with ruff and its tests rerun. Not run: six gateway e2e cases (SASE_GATEWAY_BIN unset). Still failing: the five e2e cases in dev-3o. Follow-ups are in the notes; the first is moving sase's core pin.

## Dependencies

- **Depends on:** [dev-4f.1.12](dev-4f.1.12.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.13](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md) | [dev-4f.1.13](dev-4f.1.13.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.13][1] | Review bead changes | 3 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md

<!-- sase:referenced-by:end -->
