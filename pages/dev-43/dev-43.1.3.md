# Bead: dev-43.1.3 — Read the owner in sase-bob instead of probing for it

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.3` · **Size:** small
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 03:55:52 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

owner_use: In sase-bob, decide whether a logged run is this machine's from the note's `owned` field. Keep the old probe when the verdict is missing or null. Second half of dev-3p.

## Notes

[2026-12-30T08:55:52Z · dev-43.1.3--1] Implemented owner_use in sase-bob (second half of dev-3p): parsed owner/owned on AgentNote, updated BobClient.owns_note(note) and LogBob/LogDesk/FakeVault to use boolean note.owned without spawning bob while preserving the dispatch-update fallback probe when owned is missing (older bob builds) or null (invalid routing), re-recorded the 12 changed note fixtures with --only against debug bob (bob-cli 9567cb60), updated docs/bob-contracts.md, and added unit/integration/e2e tests. Verified with sase tool run check 6e91f11cecfdec29e734789ff48d2339 (monitor pfgjpkj88pw2, exit 0: ruff check/format, mypy --strict on 70 files, pytest 4572 passed, 196 skipped, 0 failed, 92.61% coverage >= 90.0%) and BOB_E2E_BIN=<debug bob from bob-cli 9567cb60> just e2e tests/e2e/test_logged_runs.py (4 passed). Older bob builds without owner/owned keep probing as before.

## Dependencies

- **Depends on:** [dev-43.1.1](dev-43.1.1.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [dev-43.1.2](dev-43.1.2.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.3.md) | [dev-43.1.3](dev-43.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.3--1][1] | Verify dev-43.1.3 closed cleanly and published | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.1.3.md

<!-- sase:referenced-by:end -->
