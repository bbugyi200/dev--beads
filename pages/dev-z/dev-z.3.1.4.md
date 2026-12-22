# Bead: dev-z.3.1.4 — Add real-binary E2E and privacy proofs for sase\_block dispatch and update docs

[Bead Pages](../README.md) / [dev-z.3.1](dev-z.3.1.md) / dev-z.3.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.4` · **Size:** medium
**Created:** 2026-12-20 06:52:55 EST · **Closed:** 2026-12-20 10:03:26 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:dev-16][1] | Direct claim failed during this phase on both the edited and unedited trees |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-16/README.md

<!-- sase:links:end -->

## Description

sase-bob-e2e-privacy-and-docs: Update e2e/privacy.py for v2 sase_block envelopes, add real-bob and real-sase E2E tests covering modifier/plan/research_swarm sase_blocks, +project private-to-public refusal, malformed blocks, $(...) gate confirmation, post-approval edit race refusal, and dual-read fallbacks, run both sase tool run check and debug-bob just e2e, and update docs/bob-contracts.md, docs/dispatch.md, and docs/commands.md.

## Notes

[2026-12-20T15:03:15Z · dev-z.3.1.4] PROPOSED FOLLOW-UP: test_real_sase_claim fails with sase bead_draft failed (RuntimeError) in this workspace venv (sase-research-artifacts 0.3.1 installed for the sase_blocks research proof); reproduces identically with phase-4 changes stashed, so it is unrelated to dev-z.3.1.4 — triage whether the claim world needs the plugin pinned or the draft path hardened

[2026-12-20T15:03:26Z · dev-z.3.1.4] Phase 4 done: privacy.py supports expected v2 sase_block text with leaf-only allowances; tests/e2e/test_real_sase_blocks.py (driver mode sase_blocks) proves modifier/plan/research_swarm dispatch with exact digests/sizes/linker plus real compile_sase_block_task_prompt, private-to-public refusal with zero sentinel leakage, malformed refusals, centrally gated approval-handoff, cmdsub gate_confirm with preview digests, edit-race hold, and dual-read; docs updated (bob-contracts, dispatch sase_block section + bead fields, commands scan/preview/doctor). Verified: sase tool run check 1420 passed/78 skipped/coverage 90.24%; new e2e suite passed; test_real_sase_privacy 5 passed. test_real_sase_claim fails identically with changes stashed (pre-existing, recorded as follow-up).

## Dependencies

- **Depends on:** [dev-z.3.1.3](dev-z.3.1.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.4/README.md) | [dev-z.3.1.4](dev-z.3.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.3.1.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-z.3.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
