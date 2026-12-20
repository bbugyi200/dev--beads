# Bead: dev-z.2.1.9 — Isolate raw capture payloads before parsing Bob markers

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.9` · **Size:** medium
**Created:** 2026-12-19 16:09:24 EST · **Closed:** 2026-12-19 20:21:16 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

capture-syntax: Carry one typed set or clear intent per eligible item through shared draft, directive and editor parsing. Protect raw line tails and child fences from tokenization, global declarations and item splitting. Test original UTF-8 ranges, collisions and incomplete input before enabling writes.

## Notes

[2026-12-20T01:21:04Z · dev-z.2.1.9] PROPOSED FOLLOW-UP: Clean-base cargo fmt --all -- --check failure — untouched src/native/task_block_layout.rs and src/native/task_children/tests.rs from base commit f2d47949 fail rustfmt check; no open/ready task bead tracks it yet (dev-z.2.1.9 touched files pass rustfmt --edition 2024 --check).

[2026-12-20T01:21:08Z · dev-z.2.1.9] PROPOSED FOLLOW-UP: Intermittent parallel --lib flake in native::capture::took::assemble::tests::settled_day_survives_production_reconcile_twice — failed once under cargo test --workspace --no-fail-fast with maintenance lock contention already seen on clean base f2d47949 (dev-z.2.1.5), and passed cleanly in isolation (1 passed; 0 failed in 2.11s); no open/ready task bead tracks it yet.

[2026-12-20T01:21:16Z · dev-z.2.1.9] Completed capture-syntax phase (SaseBlockIntent set/clear, UTF-8 ranges, %sase:/%sase! tails, standalone fenced sase child blocks, scanner/template/global-declaration isolation, collision/incomplete/refusal diagnostics, grammar-51 public gate preserved). Verified post-final-edit: git diff --check & own-file rustfmt --edition 2024 --check ok; just lint ok; cargo test --test cli capture:: 2603 passed 0 failed; cargo test --workspace passed all 46 integration binaries (5286 cli, 125 gcal_sync, 61 gmail_archive_apply, 60 gkeep_pull, etc.) & doctests, --lib 10484 passed 6 ignored 1 clean-base lock flake (settled_day_survives_production_reconcile_twice, passed 1/1 in isolation); just check-scripts ok; just check-release-tools 128 ok; just check-web-clip-adapter ok; zero --epic-symbol entries.

## Dependencies

- **Blocks:** [dev-z.2.1.10](dev-z.2.1.10.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.2.1.5](dev-z.2.1.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md) | [dev-z.2.1.9](dev-z.2.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.10][1] | Check prerequisite capture-syntax notes | 3 |
| read-by | [agent:dev-z.2.1.9][2] | Check current notes and status before preparing follow-up notes and closure | 4 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md

<!-- sase:referenced-by:end -->
