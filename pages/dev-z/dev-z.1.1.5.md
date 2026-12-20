# Bead: dev-z.1.1.5 — Isolate block scope and project catalogs per LSP document

[Bead Pages](../README.md) / [dev-z.1.1](dev-z.1.1.md) / dev-z.1.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.5` · **Size:** medium
**Created:** 2026-12-19 16:01:28 EST · **Closed:** 2026-12-19 19:22:30 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

## Description

virtual-documents: Thread URI and leading project context through sase_macro_lsp, use the block analyzer and scope for virtual documents, and test interleaved projects in one server.

## Notes

[2026-12-20T00:22:30Z · dev-z.1.1.5] Implemented per-virtual-document project resolution and isolated catalog contexts, SASE block scope, and URI-aware LSP surfaces; verified with just fast, the LSP crate tests, and the full sase tool run check gate.

## Dependencies

- **Depends on:** [dev-z.1.1.1](dev-z.1.1.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.1.1.4](dev-z.1.1.4.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.1.1.7](dev-z.1.1.7.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.5/README.md) | [dev-z.1.1.5](dev-z.1.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.11.land][1] | Review parent epic dev-z.1.1 descendants before resumed landing | 1 |
| read-by | [agent:dev-z.1.1.5][2] | Need the phase scope, prior notes, and design file before continuing its work | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.5/README.md

<!-- sase:referenced-by:end -->
