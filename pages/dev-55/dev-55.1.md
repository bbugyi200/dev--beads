# Bead: dev-55.1 — Capacity pacing: let Bob pick the machine with %sase:auto

[Bead Pages](../README.md) / [dev-55](README.md) / dev-55.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.land`
**Created:** 2026-12-31 17:09:03 EST · **Closed:** 2027-01-01 03:05:38 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capacity_pacing.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md

<!-- sase:links:end -->

## Description

Typing %o:a or %sa in the capture panel writes %sase:auto, Bob saves the task to the machine with the most free capacity under its real name, and Bryan can turn this off or keep one machine out of it.

## Notes

[2027-01-01T08:05:38Z · dev-55.1.land] Verified the plan, the four reviewer decisions, every child note and all six epic commits: bob-cli 297697a65, 3cf41341a, be56bf2f3, 24bcadf86, bob-mac-capture af4d54a7, chezmoi 0c1de3a1. No NO COMMIT notes.

CHECKS. A debug build of bob-cli 24bcadf86 passed 16 landing scenarios in throwaway vaults with stub gateways: apollo picked at 40% free and saved by name, idle hypnos never picked when both servers are full, an offline save lands on athena with the warning, previews never fetch, no note holds the word auto as a machine, a recipe edit keeps its machine, the existing-task fill requires an absent recipe, and pacing off refuses and names the setting. With the live config and real gateways it prints an auto line for athena and marks hypnos not automatic. GitHub CI passed on 24bcadf86 (CI, macOS, Mac build). Mac master run 53097380170 passed Build, both test halves and lint for af4d54a7 itself, which phase 4 had left open. The 20% speed gate rests on the numbers phase 3 recorded; I did not rerun the bench.

FIXED. The new decision record had its percentage example backwards (1 of 4 is 25%, 0.75 of 2 is 37.5%). Corrected it to match the plan and regenerated docs/develop/decisions.md. just docs-check passed. sase tool run check (8aad362ba2f0e14cc09e066f01e48063) failed on one library test; the full library suite then passed on the same tree (11,878 passed), and every other stage and target had passed in that run. I did not rerun the whole check.

INTEGRATION. Read ca4ba8a3b (capacity by day), 1e1e3ec8a, 7211db531 and the chezmoi changes 75863ff3 and 7a8aafc9. Nothing needed changing; the day report works with the pacing keys. bob-plugins and sase-bob have no related change.

FOLLOW-UPS. dev-55.1.3 #1 (live check cannot run as written): declined, phase 5 ran it with a config copy that has no agent signature. dev-55.1.5 #1 (chezmoi update owed): done in part. Only ~/.config/bob/config.yml was applied on athena. A full chezmoi update would also apply the worker limit that waits for Bryan in the sase-29t.1.5 gate, so that is left to the gate; hypnos does not have the config yet. New task dev-5n: the flaky library test above, which predates this epic.

KNOWN NIT. In bob-mac-capture CapturePanelModel.swift, the doc comment of HeldTypeExpansionReturn now sits above SaseAutoFillArm. Comment only, left for the next Mac change.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.land/README.md) | [dev-55.1](dev-55.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@59c8f84`](https://github.com/bugyi-life/dev--plans/commit/59c8f84dd827f15a1ff436bff2bb61b4f963755c) | chore(plans): mark the capacity pacing plan done | [dev-55.1](dev-55.1.md) | 2027-01-01 03:06:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.3][1] | Epic notes | 1 |
| read-by | [agent:dev-55.1.5][2] | Check epic notes and sibling phase outcomes for turn-on | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.3/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
