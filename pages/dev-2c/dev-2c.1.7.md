# Bead: dev-2c.1.7 — Turn it on for "starts after"

[Bead Pages](../README.md) / [dev-2c.1](dev-2c.1.md) / dev-2c.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-2c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-2c.plan.md) · **Assignee:** `dev-2c.1.7` · **Size:** small
**Created:** 2026-12-26 15:49:55 EST · **Closed:** 2026-12-27 06:47:38 EST
**Plan:** [202612/relation\_agent\_waits.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/relation_agent_waits.md)

## Description

turn_on: prove every dispatch machine is ready, then add the chezmoi line and check it on each machine.

## Notes

[2026-12-27T04:23:10Z · dev-2c.1.7] Readiness check at 23:20 EST on 2026-12-26: NOT ready, so the chezmoi line is not added and nothing was changed.
- athena: bob 1e4e7f7 has no agent_wait_labels in its answer (needs f70364193, offers need c07e05304). sase-bob 5a97f65 supports only version 3 (needs ddc4beb). Vault plugins are current: bob-ledger-tools 1.226.0, bob-navigation-hotkeys 2.144.0, task-status-cycler 1.76.0.
- apollo: bob 405e773, sase-bob 5a97f65, both behind in the same way. Its plugin files are old (1.223.0, 2.143.0, 1.75.0). They are git-ignored in the vault, so each host deploys its own; no Obsidian process was found there.
- mac: a third dispatch machine that the plan does not list (dispatch tick and lane enabled in sase_kellys_mbp.yml, intake on). bob 99362de knows the setting, but sase-bob 5a97f65 supports only version 3, so the config line would stop dispatch there. Plugins are behind (1.224.0, 2.143.0, 1.75.0).
- athena live ~/.config/bob/config.yml is still the 251-byte test fixture. It already sets agent_wait_labels and has no agents.machines, so athena ticks end as refused / not_writer. The restore gate (notification 8ac0ebba) is unanswered.
Order matters: update sase-bob before bob on athena. A new bob reading the fixture answers version 4, which the old sase-bob refuses.
sase-bob is an editable checkout, and pyproject.toml and its sase imports did not change since 5a97f65, so git pull is enough there.

[2026-12-27T04:23:15Z · dev-2c.1.7] Drill 11, confirmed in sase source at 3b70fd4036 (not by a live pair): the runner prepares the workspace when the agent launches. run_agent_runner_launch._prepare_workspace_and_repos calls prepare_workspace_if_needed, then runner_workspace_prepare._update_checkout checks out origin/<default branch>, and runner_workspace_heal.heal_sync_rung runs git fetch origin and rebases onto that remote tip (hard reset to it if the rebase conflicts). A failed fetch fails the launch, so B never starts on a stale checkout. This covers a launch on the default branch. A retry child skips preparation and keeps its parent checkout. A must have pushed its commit to the default branch.

[2026-12-27T11:41:33Z · dev-2c.1.7--1] Readiness check at 06:33 EST on 2026-12-27, after Bryan updated the machines: READY on all three.
- athena and apollo: bob 32af21d, sase-bob 76a92e7. mac: bob 735ed67 (one docs commit newer), sase-bob efe2bbc. Every sase bob doctor supports agents requests 3 and 4, and recent ticks on all three report the new waiting count.
- Vault plugins on athena and mac: bob-ledger-tools 1.227.0, bob-navigation-hotkeys 2.145.0, task-status-cycler 1.76.0. apollo's plugin files are still old (1.223.0, 2.143.0, 1.75.0); no Obsidian was found there, so no chips are missing.
- athena's live config.yml was still the test fixture and the restore gate (8ac0ebba) was unanswered. The planned chezmoi apply on athena writes the managed file over it; the gate's restore then does nothing.
- Edited chezmoi home/dot_config/bob/config.yml: agent_wait_labels: [starts after], and the successor_labels comment. bob reads it as version 4 with starts after; just check passes. 0 tasks are tagged, so turning it on launches nothing.
Remaining: after the commit lands, chezmoi update on all three machines and the live check, then close.

[2026-12-27T11:47:38Z · dev-2c.1.7--2] "starts after" now holds agents on all three dispatch machines. chezmoi 5e184775 (agent_wait_labels: [starts after]) was applied with chezmoi update -a --force on athena, apollo and mac at the same time, 2026-12-27 06:41-06:44 EST.
Verified on each machine after the apply:
- athena: config.yml matches chezmoi (rechecked later, empty diff); bob agents requests answers version 4 with "starts after"; machines are athena, apollo, mac again, so the test fixture is gone; sase bob doctor contract.agents-requests ok; dispatch tick 11:42:59Z outcome ok, no trip.
- apollo: config.yml matches; version 4 with "starts after"; doctor ok; tick 11:43:14Z outcome ok, no trip.
- mac: config.yml matches; version 4 with "starts after"; doctor ok; tick 11:44:31Z outcome no_op (quiet), no trip.
0 tasks are tagged, so nothing launched and no live wait has been seen yet.
Not proven live: drill 11 (B starts on a checkout that has A's landed commit) is confirmed in sase source only, not with a real pair; see note 2.
Left for Bryan: the label's description still says "a reminder, not a blocker". Command: bob relations describe "starts after" "It begins once the other task is out of your hands."
Off switch: untag the waiting tasks first, then remove the agent_wait_labels line from chezmoi home/dot_config/bob/config.yml and apply. Removing the line alone starts every waiting task at once.
The restore gate for athena's config (notification 8ac0ebba) was never answered and is still open; the apply already fixed the file, so it can be dismissed.

## Dependencies

- **Depends on:** [dev-2c.1.2](dev-2c.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-2c.1.3](dev-2c.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-2c.1.5](dev-2c.1.5.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-2c.1.6](dev-2c.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-2c.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.7.md) | [dev-2c.1.7](dev-2c.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@5e18477`](https://github.com/bbugyi200/dotfiles/commit/5e184775c79c0e0e99183a9d72fc5428f2e8e5c8) | feat(bob): hold a tagged task's agent until what it "starts after" lands | [dev-2c.1.7](dev-2c.1.7.md) | 2026-12-27 06:42:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2c.1.6][1] | Check whether the next phase already covers a follow-up | 2 |
| read-by | [agent:dev-2c.1.7--1][2] | Resume phase after Bryan answered: need scope, design file and notes | 1 |
| read-by | [agent:dev-2c.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.6/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.7.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md

<!-- sase:referenced-by:end -->
