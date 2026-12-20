# Bead: dev-z.1.1.11.1 — Fix block scan payloads, call validation and override diagnostics in sase-core

[Bead Pages](../README.md) / [dev-z.1.1.11](dev-z.1.1.11.md) / dev-z.1.1.11.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.land.md) · **Assignee:** `dev-z.1.1.11.1` · **Size:** medium
**Created:** 2026-12-19 21:50:53 EST · **Closed:** 2026-12-19 22:22:59 EST
**Plan:** [202612/task\_block\_dispatch\_landing\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch_landing_fixes.md)

## Description

core-fixes: Make parse_tag_at check for its + precondition, validate block calls with their : and :: payloads, require #bob to resolve, flag repeated leading overrides, and expose validate_task_dispatch through PyO3, with Rust, LSP and binding tests.

## Notes

[2026-12-20T03:22:51Z · dev-z.1.1.11.1] PROPOSED FOLLOW-UP: sase-core sase tool run check fails in untouched sase_gateway federation_worker IPC tests with SUN_LEN path-too-long for /home/bryan/.cache/sase/tmp/agent-tmp/.../worker.sock; all core-fixes suites (sase_block, project_tag, analyze/validate bindings, sase_macro_lsp incl. repeated_leading) pass — needs env short-TMPDIR rerun or task bead

[2026-12-20T03:22:59Z · dev-z.1.1.11.1] core-fixes done: parse_tag_at + precondition and is_line_action guard; framing-aware parsed_call and prompt_omitted; bob resolves only in populated catalog; every extra leading override emits multiple_leading_overrides; validate_task_dispatch PyO3 binding registered in editor_content. Verified: just test -p sase_core sase_block (54 pass), project_tag (55 pass), sase_core_py analyze and validate filters pass, sase_macro_lsp incl. repeated_leading pass; sase tool run check red only on untouched sase_gateway SUN_LEN socket-path env failure (noted as follow-up); epic-symbols clean

## Dependencies

- **Blocks:** [dev-z.1.1.11.2](dev-z.1.1.11.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.11.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.1/README.md) | [dev-z.1.1.11.1](dev-z.1.1.11.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.11.1][1] | Need full phase scope including notes and design | 2 |
| read-by | [agent:dev-z.1.1.11.2][2] | Need core-fixes SHA and what landed | 1 |
| read-by | [agent:dev-z.1.1.11.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md

<!-- sase:referenced-by:end -->
