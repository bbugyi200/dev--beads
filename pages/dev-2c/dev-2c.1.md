# Bead: dev-2c.1 — Hold a tagged task's agent until the task it "starts after" lands

[Bead Pages](../README.md) / [dev-2c](README.md) / dev-2c.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.land`
**Created:** 2026-12-26 15:49:52 EST · **Closed:** 2026-12-27 08:59:58 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/relation_agent_waits.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md

<!-- sase:links:end -->

## Description

Linking Bob task B as "starts after" task A and tagging B with #agent makes B's agent launch by itself once A's work has landed, and both tasks show the wait in Obsidian.

## Notes

[2026-12-27T12:45:24Z · dev-2c.1.land] Landing triage by the land agent, 2026-12-27. The epic is complete except for one gap that it caused itself, which a tale now covers.

REMAINING EPIC WORK (tale "Show bob's agent-wait messages in Bob Mac Capture"): dev-2c.1.2 #2, Bob Mac Capture prints the raw code has_agent for a held row, and #3, it hides bob's message for a label that is only in agent_wait_labels. Both come from this epic: it added the code and the setting, and its plan assumed that the Mac needed no change. The tale also closes this epic.

DONE IN THIS TURN: dev-2c.1.4 #1, bob-cli docs/task-tag-marks.md now links the waiting chip to reference/plugins/agent-waits.md#waiting. docs-check passed.

NEW TASKS: dev-2n (sase repo open race, from dev-2c.1.6 #5), dev-2o (bob-cli glossary SASE Block says schema 3, from dev-2c.1.1 #1), dev-2p (8 dead bob-cli links in the sase-bob docs, from dev-2c.1.3 #3; its other claim, a missing #sharing-the-lock anchor, is wrong), dev-2q (bob task relate does not name started agents, from dev-2c.1.2 #4).

CORROBORATED, no new bead: dev-15, dev-1m, dev-1n (from dev-2c.1.3 #2) and dev-1z (from dev-2c.1.6 #2).

DECLINED: dev-2c.1.5 #1, restore athena's config.yml. The dev-2c.1.7 apply already fixed it; the file is byte-identical to chezmoi's.

VERIFIED: bob-cli fd85b2ec5 sase tool run check passed (be02998fc030c40b644a03118c53feba). bob-plugins 327dfce3: unit 15222 pass / 0 fail, perf 75/75, validate, docs:check, and test:e2e:agent-waits in real Obsidian. sase-bob 76a92e7 on source SASE: all 12 tests in tests/e2e/test_agent_waits.py and 51 other fake-SASE e2e tests pass; the check has 13 failures, all tracked in dev-1m and dev-1n, and GitHub CI fails the same 88 tests before and after the epic. bob-cli's red macOS CI is bob-cli-14e and predates the epic. Shared vectors are byte-identical in both repositories. Live on athena, apollo and mac: requests version 4 with "starts after", doctor ok, last ticks ok. Vault plugins on athena match the landed builds.

INTEGRATION: later commits need no change. bob-cli-183 (tagging links a task into today) already covers a waiting task in fd85b2ec5, and its plugin commit 327dfce3 keeps the wait text in the Agent stage and the capsule.

No --epic-symbol entries. No NO COMMIT notes on any phase.

[2026-12-27T13:59:58Z · dev-2c.1.land--1] Closing the epic after its last tale, plan:202612/mac_agent_wait_messages.md, 2026-12-27.

WHAT THE TALE CHANGED (bob-mac-capture only): a relation_held row with a message now shows
bob's own sentence instead of the code has_agent. A label that is only in agent_wait_labels
decodes holds_agent, gets an hourglass "holds agents" capsule, and shows bob's message, or
its hint when there is no message. "starts after" looks as before, and an older bob still
works because both fields are optional. docs/protocol.md covers both fields.

CHECKS: just portable-check on athena (4100 tests, 0 failures, 2 skipped); just docs-check;
scratch bundle.sh and just typecheck-tests on the Mac; Scripts/macos-ci-check green, GitHub
run 52113827684, on a tree identical to the files being committed. The host commits them
after this close, and Scripts/macos-ci-check --landed follows the push. The setting is live
on athena, apollo and the Mac: bob agents requests answers schema_version 4 and lists
"starts after". No --epic-symbol entries.

OTHER CHECKS AND FOLLOW-UPS: note #1, "Landing triage", has them, with what became of every
follow-up. dev-2n, dev-2o, dev-2p and dev-2q are new.

NOT PROVEN LIVE: acceptance drill 11, B's workspace containing A's commit, is confirmed
only in SASE's source. Bryan's first real pair will prove it.

LEFT FOR BRYAN:
bob relations describe "starts after" "It begins once the other task is out of your hands."

OFF SWITCH: untag the waiting tasks first, then remove agent_wait_labels from chezmoi's
home/dot_config/bob/config.yml and apply. Removing the line alone starts every waiting task.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md) | [dev-2c.1](dev-2c.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@bd74525`](https://github.com/bbugyi200/dev--plans/commit/bd74525c16d6db9c78dacbb305201313c30fa4a3) | docs(plans): mark the relation agent waits epic plan done | [dev-2c.1](dev-2c.1.md) | 2026-12-27 09:04:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.1][1] | parent epic context | 1 |
| read-by | [agent:dev-2c.1.2][2] | Need epic notes and decisions | 1 |
| read-by | [agent:dev-2c.1.3][3] | Need epic notes and phase status | 1 |
| read-by | [agent:dev-2c.1.4][4] | Context for phase dev-2c.1.4: siblings' status and notes | 1 |
| read-by | [agent:dev-2c.1.5][5] | Need epic notes and sibling phase context | 1 |
| read-by | [agent:dev-2c.1.land][6] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:dev-2m][7] | dev-2m: confirm what is finished and what waits on Bryan for the weekly summary | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.5/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2m/README.md

<!-- sase:referenced-by:end -->
