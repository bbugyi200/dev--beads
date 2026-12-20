# Bead: dev-z.2.1.11 — Publish capture grammar 52 and test the client contract

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.11` · **Size:** medium
**Created:** 2026-12-19 16:09:25 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

grammar: Finish capture-parse spans, completion and rewrite isolation. Advertise revision 52 only with the full writer and preview contract. Update help, JSON examples, goldens and cross-command tests, and compare keystroke costs.

## Notes

[2026-12-20T07:23:42Z · dev-z.2.1.11--esc_62881aeb] Recovery after --9. Grammar 52 landed across 2ad24260, 0343c804 and 2fa74c4d. Reproduced grammar 51 link refusal in an isolated fixture: without a daily note the preview fails, and without an open Task Link it reports “no movable open Pomodoro Task Link”. With a source link in a later Pomodoro and a current destination, the preview reports moved. Verified a nine-lane smoke run on a private Markdown snapshot at 006445558b38 plus synthetic notes. The runner now preserves --link-draft during route discovery and reads JSON errors on stdout. All 12 Python bench tests pass. The previous phase recorded the same two failing YouTube CLI tests on unchanged 0ef4e323. Added nested marker support and scheduled a direct control at ca799e10 plus current checks. No phase symbols on two reads (origin/main:Justfile unavailable). Final acceptance still requires local and Mac release A/B, current docs, just check and end-to-end tests.

## Dependencies

- **Depends on:** [dev-z.2.1.10](dev-z.2.1.10.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.12](dev-z.2.1.12.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.11](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.11.md) | [dev-z.2.1.11](dev-z.2.1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.10][1] | Verify boundary between dev-z.2.1.10 (capture-edits) and dev-z.2.1.11 (grammar) | 1 |
| read-by | [agent:dev-z.2.1.11--1][2] | Need the phase scope, design file, and prior notes before resuming verification | 1 |
| read-by | [agent:dev-z.2.1.11--7][2] | Need phase scope and current completion criteria before recording benchmark results or a follow-up | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.11.md

<!-- sase:referenced-by:end -->
