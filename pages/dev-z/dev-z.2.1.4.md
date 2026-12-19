# Bead: dev-z.2.1.4 — Version agent requests and bind claims to the exact recipe

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.4` · **Size:** medium
**Created:** 2026-12-19 16:09:24 EST · **Closed:** 2026-12-19 18:05:21 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

requests: Ship only agents requests at schema 2, including targeted, image and error paths. Emit structured state, protect both digests, isolate snapshots, preserve bind and refusal behavior, and commit the breaking change with !.

## Notes

[2026-12-19T23:05:21Z · dev-z.2.1.4] Implemented requests schema 2 with structured SASE block state and exact recipe protection in both digests. Verified with 119 agent unit tests, 29 agent CLI tests, docs-gen and docs-check. epic-symbols reported no local entries.

[2026-12-19T23:20:31Z · dev-z.2.1.4] Post-close refinement: intent_digest excludes only real task-owned refusal rows while hashing fenced decoys. Reverified 120 agent unit tests and 29 agent CLI tests; docs-gen and docs-check passed.

## Dependencies

- **Depends on:** [dev-z.2.1.2](dev-z.2.1.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.5](dev-z.2.1.5.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.4/README.md) | [dev-z.2.1.4](dev-z.2.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.4][1] | Check for prior phase notes before implementation | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.4/README.md

<!-- sase:referenced-by:end -->
