# Bead: dev-55.1.1 — Config keys, the picker, and the auto line in bob agents capacity

[Bead Pages](../README.md) / [dev-55.1](dev-55.1.md) / dev-55.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.1` · **Size:** medium
**Created:** 2026-12-31 17:09:03 EST · **Closed:** 2026-12-31 18:51:38 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

## Description

picker: add both capacity_pacing keys to bob-cli, reserve the name auto, write the one picking function, and show its answer in bob agents capacity.

## Notes

[2026-12-31T23:51:38Z · dev-55.1.1] Implemented both capacity_pacing settings, reserved auto, the shared picker and capacity text/JSON v1 in bob-cli. Verified sase tool run check (11f0f127ea84d70ecc37ecbdb6736ba7, 19,160 passed, 6 ignored), just docs-check with this build (7c751ca6fd7196df439d7102bce1c6fe, 449 passed, skipped font test passed separately), git diff --check and no epic symbols. Stubbed gateways confirmed apollo at 40% free, hypnos excluded, shortest queue when full and athena fallback offline. Tests cover off-state byte equality and failed checks. For resolve, capacity::pick::pick_machine takes config, cache doc, UTC instant, and promised units by name. collect_capacity returns CapacitySnapshot { doc, now }.

## Dependencies

- **Blocks:** [dev-55.1.2](dev-55.1.2.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.1/README.md) | [dev-55.1.1](dev-55.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.1][1] | Confirm scope and notes after the long verification queue before closing the picker phase | 2 |
| read-by | [agent:dev-55.1.2][2] | Check landed picker verification and any existing failures affecting this phase | 1 |
| read-by | [agent:dev-55.1.3][3] | See what phase 1 landed | 1 |
| read-by | [agent:dev-55.1.5][4] | Check earlier phase notes before turn-on | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.2/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.3/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
