# Bead: dev-z.3.1.3 — Persist sase\_block on beads, gate $(...) confirmation, and verify digests at launch

[Bead Pages](../README.md) / [dev-z.3.1](dev-z.3.1.md) / dev-z.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.3` · **Size:** medium
**Created:** 2026-12-20 06:52:55 EST · **Closed:** 2026-12-20 08:45:37 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

## Description

sase-bob-draft-gate-and-admission: Add dispatch ledger v10 columns (sase_block_digest, requires_cmdsub_gate, bead_size), persist sase_block and sase_block_digest on drafted/redo bob beads with derived size and research_linker, enforce command_substitution_policy = gate_confirm by routing $(...) blocks through individual human launch gates with a role:preview raw-block resource even under approved launch authority, verify exact vault and bead block digests at both gate launch and approved-launch grant admission, and verify harvest privacy.

## Notes

[2026-12-20T13:45:09Z · dev-z.3.1.3] PROPOSED FOLLOW-UP: Restore or explicitly provide research swarm macro capability in the SASE install used by sase-bob; the full check has three failures reproduced on clean base (research harvest, preview modes, and scan recheck), all because detect_research_swarm_macro() is false.

[2026-12-20T13:45:37Z · dev-z.3.1.3] Implemented v10 block metadata, exact-block persistence/rechecks, and individual cmdsub launch gates under both authorities; focused added tests pass. Full check: 1417 passed, 77 skipped, 3 research capability failures reproduced on clean base and recorded as proposed follow-up; lint, formatting, typing, and git diff --check pass.

## Dependencies

- **Depends on:** [dev-z.3.1.2](dev-z.3.1.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.3.1.4](dev-z.3.1.4.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.3/README.md) | [dev-z.3.1.3](dev-z.3.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.3.1.3][1] | Confirm phase scope, decisions, and recorded follow-up before closure | 3 |
| read-by | [agent:dev-z.3.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
