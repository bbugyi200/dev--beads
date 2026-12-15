# Bead: beads-2.2 — Reserve the

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.2` · **Size:** medium
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-14 23:52:08 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

agent-tags: reserve the exact #agent, #agent_plan, and #agent_research tags at the capture edge without breaking a-prefix type expansion, refuse to add them when agent.name_env resolves, and optionally ship %a.

## Notes

[2026-12-15T04:51:37Z · beads-2.2] PROPOSED FOLLOW-UP: Write the bob-cli decision record for the #agent family reservation and agent-signature refusal — exact #agent/#agent_plan/#agent_research are capture-edge task tags (never types; shared AGENT_REQUEST_TAGS in src/native/agent_tags.rs, family dispatch in src/native/reserved_tags.rs), %a writes #agent on new tasks only (grammar 49), and agent-signed writers refuse adds with agent_request_refused; this phase may not edit sase/memory.

[2026-12-15T04:51:41Z · beads-2.2] PROPOSED FOLLOW-UP: Mac Capture: tint and continue the grammar-49 agent_request span — bob-mac-capture accepts grammar 49 unchanged (CaptureGrammarGate.isCompatible is grammar >= 15; span kinds decode as String), but CompletionRowContent span-kind switch and CapturePanelModel completionSpanKinds lack "agent_request" (they list "off_clock"), so a typed %a renders untinted and does not re-ask capture-complete for its Stage-2 row; the Bob-authored % menu row itself works.

[2026-12-15T04:51:45Z · beads-2.2] PROPOSED FOLLOW-UP: Extend the agent-request refusal to vault_rewrite-based writers — agent_tags::refuse_added_for_agent now guards capture, task_status_hooks_write apply_plan/apply_reconcile_plan (tasks move/merge/split/relate, collect_done, randomize, highlights_ref, status hooks), and records new/update; writers on src/native/vault_rewrite (notebooks, task_drawer_rename, task_tidy, projects, prose, albums, areas) and other direct writers (task_reqs, gap_notes, gcal/gmail sync) do not scan for added #agent family tags.

[2026-12-15T04:51:48Z · beads-2.2] PROPOSED FOLLOW-UP: Flaky bob-cli test native::highlights_ref::diagrams::tests::swap_preserves_identifier_and_drops_source_in_native — failed once in a full cargo test --workspace run (panicked at src/native/highlights_ref/diagrams.rs:1785 "identifier preserved", pandoc Figure AST mismatch) and passed in the next full run with no change to that code; no existing bead tracks it.

[2026-12-15T04:52:08Z · beads-2.2] bob-cli: exact #agent/#agent_plan/#agent_research reserved as capture-edge task tags (shared AGENT_REQUEST_TAGS + mode names in src/native/agent_tags.rs; reserved_tags.rs family dispatch for type config/rename/split/projects), a-prefix expansion/accelerators kept (test: configured a… type still auto-applies, exact family never does); agent-signed refusal 'agents cannot request agents — ask Bryan to add `#agent`' (agent_request_refused) in capture, task_status_hooks_write apply_plan/apply_reconcile_plan, records new/update, removal allowed, both directions tested; %a shipped (DIRECTIVE_SPECS, DirectiveKind::AgentRequest, editor spans, completion rows, new-task-only policy, plan splice writes #agent), GRAMMAR_REVISION 49, goldens regenerated, docs/capture.md + capture-syntax/compatibility/json-outputs/records/task-status-hooks updated. Verified: cargo fmt --check, just lint (clippy gate) exit 0, just test 15733 passed 0 failed, just docs-check passed. Mac Capture accepts grammar 49 unchanged (gate >= 15); span tint follow-up noted.

## Dependencies

- **Blocks:** [beads-2.3](beads-2.3.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.2/README.md) | [beads-2.2](beads-2.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:research.9e.cld][2] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][3] | Audit phase 2 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][4] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
