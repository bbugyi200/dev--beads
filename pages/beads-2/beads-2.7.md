# Bead: beads-2.7 — The #bob(\<locator\>) macro (bob-sase)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.7` · **Size:** medium
**Created:** 2026-12-14 22:21:06 EST · **Closed:** 2026-12-15 02:54:43 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

bind-macro: a sase_macros workflow whose pre-step binds the launching agent (fan-out swarms bind their lead once, failures never block the launch), whose prompt_part injects the quoted task snapshot, and whose post-steps record the return.

## Notes

[2026-12-15T07:54:15Z · beads-2.7] PROPOSED FOLLOW-UP: bob-sase record step cannot see the run artifact list — SASE writes done.json (diff_path, image_paths, markdown_pdf_paths, response_path) only after embedded post-steps finish, so the #bob macro records model/host (bind) and duration (bob launched_at/ended_at) but no host-attested artifacts; have `sase bob refresh` (beads-2.8) harvest done.json onto the agent note, or add a bob `agents update` artifact flag, or have sase expose diff/response paths to post-steps.

[2026-12-15T07:54:19Z · beads-2.7] PROPOSED FOLLOW-UP: fan-out lead rule keys on the `<clan>.final` name — bob_sase/fanout.py binds only `C.final` inside SASE agent clan C; a clan with no .final member (epic/generic clans) never auto-binds, and alternative fan-out branches outside a shared clan each bind (last link wins). Consider SASE launch metadata that names a group lead explicitly (e.g. agent_meta clan_lead) so bob-sase need not infer it from naming.

[2026-12-15T07:54:22Z · beads-2.7] PROPOSED FOLLOW-UP: bob-cli `agents bind` Work Log indentation — on a childless task bind writes the new Work Log child with a tab indent while the rest of the note uses spaces (seen in tools/record_bob_fixtures.py fixture vault, `apps` task); align with the note indent.

[2026-12-15T07:54:26Z · beads-2.7] PROPOSED FOLLOW-UP: bob-sase decision record — capture the #bob macro design decisions (never-block pre-step + local journal surfaced by status/doctor, `.final` fan-out lead, last-bob-return-block parsing with 8000-char tail, waiting_hitl not failed) as a bob-sase memory/decision note; not written here because phase workers may not edit sase/memory.

[2026-12-15T07:54:43Z · beads-2.7] Shipped the #bob(<locator>) macro in bobs-org/bob-sase: src/bob_sase/macros/bob.yml (sase_macros) with pre-step bind (requests --task, bind --expect digest with one digest_mismatch retry, --run artifacts-dir key, --model/--project from agent_meta/SASE_AGENT_PROJECT_FILE, name from SASE_AGENT_NAME then agent_meta.json), quoted-data prompt part (fenced snapshot + vault rules + bob-return instructions), record post-step (last bob-return block -> review/review_thin/declined, 'no return block' event) and finally failure step (failed unless returned; waiting_hitl left alone). Never blocks: every step prints one JSON payload and exits 0; problems go to $SASE_HOME/bob_sase/macro_journal.jsonl, surfaced by sase bob status (macro row) and doctor (macro.journal warn + JSON macro.problems). Fan-out: only <clan>.final binds (research swarm -> exactly one bind, tested). Re-recorded all bob fixtures from real bob-cli f79b2674 via new tools/record_bob_fixtures.py and aligned models to the real envelope (agent_note, request, warnings) — resolves the beads-2.5/2.6 fixture/agent_note follow-ups. Verified: sase tool run check in bob-sase green (ruff, ruff format --check, mypy --strict, 194 tests, 98.4% coverage); contract tests load bob.yml through sase 0.18.1's real plugin loader, parse both argument forms with sase's parser, and run bind/record/finally through WorkflowExecutor with the fake bob (incl. hostile snapshot staying literal); same E2E probe passes on sase 0.19.0 master; wheel contains bob_sase/macros/bob.yml. Docs: docs/macro.md (new), README, docs/bob-contracts.md updated. Host-attested artifacts (done.json) are written after post-steps, so deferred — see PROPOSED FOLLOW-UP notes. Note: beads-2.8 edits the same repo concurrently (cli.py/README may need a merge).

## Dependencies

- **Depends on:** [beads-2.5](beads-2.5.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.6](beads-2.6.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [beads-2.8](beads-2.8.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md) | [beads-2.7](beads-2.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.10][1] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 1 |
| read-by | [agent:beads-2.7][2] | Need the phase scope and design file | 1 |
| read-by | [agent:beads-2.8][3] | Need sibling bind-macro phase notes for bob-sase context | 1 |
| read-by | [agent:research.9e.cld][4] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][5] | Audit phase 7 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][6] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.8/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
