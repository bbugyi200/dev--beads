# Bead: dev-4y.1.5 — Update the hosts, add the config, and backfill

[Bead Pages](../README.md) / [dev-4y.1](dev-4y.1.md) / dev-4y.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.5` · **Size:** small
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2027-01-01 12:39:36 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

## Description

turn-on: update the Bob hosts, commit the four-number config in chezmoi, dry-run and backfill on athena through `bob stats collect`, and check the results against the source commands.

## Notes

[2027-01-01T17:39:36Z · dev-4y.1.5--1] Turn-on complete across all hosts, config deployed, and Q4 backfill verified with 0 blank days. Hosts: updated bob-cli (3d9c40b61) and sase-bob (84c89e1) on athena, apollo, and hypnos (CI build on hypnos), ran bob plugins sync, and verified bob-host-currency (6/6 current). Cron: verified clean cronrun env on athena with no time limit. Config: committed stats.collect + stats.numbers (agent_commits, since 2026-09-28 for commits/plans and 2026-12-16 for beads) in chezmoi (5b1b4278), ran chezmoi update -a --force on athena, apollo, and hypnos (all sha256 163f0fb5...), and removed /var/tmp/bob-config-dev-4y-1-5.yml on athena. Backfill: monitor z67fg4bd44hr exited 0 in 18m58s, writing all 95 daily notes (2026-09-28..2026-12-31) across 7 vault commits (ee1627571..1cae0a63d) with 0 blank days; rerun dry-run exited 0 with no writes. Verified deployed config on athena (no BOB_CONFIG_FILE): bob stats metrics lists all 4 numbers on all 3 hosts; bob stats show matches sase stats project and sase bob stats exactly for 2026-12-30 (116/41/38/52) and 2026-12-31 (87/23/24/24) and marks 2027-01-01 pending; bob periods show 2026-W53 (417/116/155/155, 4/4 through 2026-12-31), 2026-W52 (786/192/180/160, 7/7), and 2026-Q4 (9740/3093 95/95, 345/320 16/16 since 2026-12-16) match exact daily sums.

## Dependencies

- **Depends on:** [dev-4y.1.1](dev-4y.1.1.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [dev-4y.1.2](dev-4y.1.2.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [dev-4y.1.3](dev-4y.1.3.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [dev-4y.1.4](dev-4y.1.4.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.5](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.1.5.md) | [dev-4y.1.5](dev-4y.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@5b1b427`](https://github.com/bbugyi200/dotfiles/commit/5b1b4278ab0446d255a7bdb8bce6b253fb10a85c) | feat(bob): configure daily numbers collection for Bob stats | [dev-4y.1.5](dev-4y.1.5.md) | 2027-01-01 12:15:22 EST |
