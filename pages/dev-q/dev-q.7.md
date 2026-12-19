# Bead: dev-q.7 — Go live 2 · upgrade SASE onto snipstop and retire ace.snippets

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.7` · **Size:** medium
**Created:** 2026-12-18 09:48:43 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

rollout-sase: cumulative gate reconciling any post-seed sase.yml edits into snippets.yml, upgrading sase, sase-core, sase-macro-lsp, and sase-nvim across reachable hosts, verifying 261-spelling parity, and retiring ace.snippets plus the 5 promoted prose macros (or retaining fallback if Mac is asleep under mac_offline_policy).

## Notes

[2026-12-19T07:37:45Z · dev-q.3.1.6.land] Integration finding from dev-q.3.1.6.land. Reconciliation is required before retirement. Compared with SEED MANIFEST at chezmoi 33012325, e292fce4 changed exactly one of 124 legacy entries (0 added, 0 removed). At 4296e467 the sase.yml prefix is 1eccaf1254049289 vs ec0982206ff31b4c at seed. Compact sorted UTF-8 JSON of ace.snippets moved from 54ef5cc874cb01d5 to 1a19b898cb8a3d7d. All six snippet macro records are unchanged. The seeded snippets.yml still hashes to b088278a5711c487. Preserve that post-seed change at the cumulative gate and recompute parity after reconciliation. The pre-reconciliation map from the static seed and one retained macro including aliases is 261 spellings (sha256:5daf026daaa70453, compact sorted UTF-8 JSON of the trigger to composed template map). No live change made.

[2026-12-19T09:13:34Z · dev-q.3.1.6.land--code] For the rollout gate: include the additional verified snippet-save recovery tracked by plan:202612/snippet_save_recovery.md and bead dev-q.3.1.6 when resolving the deployed SASE revision. The SASE SHA recorded in dev-q.3's ROLLOUT MANIFEST · sase-cutover is the landed base; the repair is an additional change to carry into deployment.

## Dependencies

- **Depends on:** [dev-q.2](dev-q.2.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.3](dev-q.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.9](dev-q.9.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.7/README.md) | [dev-q.7](dev-q.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.land--code][1] | Verify rollout carries the completed snippet save repair | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
