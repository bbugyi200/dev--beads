# Bead: dev-29.1.1 — Split headed section fields into parts in sase-core

[Bead Pages](../README.md) / [dev-29.1](dev-29.1.md) / dev-29.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.md) · **Assignee:** `dev-29.1.1` · **Size:** medium
**Created:** 2026-12-26 13:35:03 EST · **Closed:** 2026-12-26 15:50:49 EST
**Plan:** [202612/drawer\_sections.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md)

## Description

core-parts: in sase-core, add the headed field mark and the parts list on rendered task-type sections, with the splitting rule, validation, mobile contract, and tests.

## Notes

[2026-12-26T20:50:26Z · dev-29.1.1] PROPOSED FOLLOW-UP: Update the stale Rust `stable` toolchain on apollo, which fails `sase tool run check` in sase-core on a clean tree — rust-toolchain.toml says channel = "stable"; apollo has rustc 1.95.0 (2026-04-14) under that name while CI installs 1.101.0. Clippy 1.95 rejects two untouched lines that CI and local clippy 1.100.0 accept: crates/sase_core/src/agent_scan/index/lookup_recovery.rs:310 (nonminimal_bool) and crates/sase_core/src/editor/sase_block/analyze_tests.rs:495 (overly_complex_bool_expr). Clippy stops the gate before its test stage. `rustup update stable` fixes the host; no bead in the dev store tracks it.

[2026-12-26T20:50:31Z · dev-29.1.1] For bob-mirror and proof: where the plan leaves a fence ambiguous, core reads it this way (crates/sase_core/src/task_type/parts.rs). An opener can fit several closers, for example ````a``` b before a later bare fence, or an info string that starts with backticks. Core picks the reading that leaves the fewest plain fence lines unmatched, then the longest fence. A fence line whose info holds a backtick may be prose at no cost. A line with a later backtick run of the same length is an inline span, never an opener. Always taking the longest fence misread 199 to 1281 of 40000 random tasks in a scratch model; this rule misread none. A line that is only ":" is prose.

[2026-12-26T20:50:49Z · dev-29.1.1] sase-core: `headed` field mark (refused without the section role, omitted when false), `TaskTypeSectionPartWire` and `parts` on rendered sections, the splitter in task_type/parts.rs, and the mobile contract and snapshot. Verified: 8624 workspace tests pass, 0 failed, including the committed contract snapshot, the binding test, the legacy mobile payload, and 14641 row mixes rejoined byte for byte. The digest of an existing spec is pinned to the value the released core gives. fmt-check, features and script-test pass. `sase tool run check` itself exits 101 on apollo: clippy from its stale 1.95 `stable` rejects two untouched lines (see note 1). Workspace clippy passes on the installed 1.100.0, and CI passed on the base commit. The snapshot was edited by hand rather than with UPDATE_MOBILE_CONTRACT=1; its test confirms it matches the generated text.

## Dependencies

- **Blocks:** [dev-29.1.3](dev-29.1.3.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-29.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.1/README.md) | [dev-29.1.1](dev-29.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-29.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-29.1.2][2] | Check whether core-parts landed and which split rule it uses | 1 |
| read-by | [agent:dev-29.1.3][3] | Need the notes from the core phase | 1 |
| read-by | [agent:dev-29.1.4][4] | See how the core phase was verified and which wheel exists | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md

<!-- sase:referenced-by:end -->
