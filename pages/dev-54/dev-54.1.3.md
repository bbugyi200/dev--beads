# Bead: dev-54.1.3 — Start recording on all three machines

[Bead Pages](../README.md) / [dev-54.1](dev-54.1.md) / dev-54.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-54--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.md) · **Assignee:** `dev-54.1.3` · **Size:** small
**Created:** 2026-12-31 15:52:48 EST · **Closed:** 2027-01-01 05:47:11 EST
**Plan:** [202612/daily\_capacity\_tally.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/daily_capacity_tally.md)

## Description

start_recording: update SASE on athena, apollo, and hypnos and check that each one records and serves its days. Note when recording began on each host. This phase only runs commands on hosts, so it ends without a commit. It comes early because past days cannot be recovered.

## Notes

[2027-01-01T10:47:11Z · dev-54.1.3] Recording began (first saved capacity sample, America/New_York, 2027-01-01): hypnos 04:51:08, athena 04:51:21, apollo 05:38:02 (apollo's Rust rebuild took 46 min). So 2027-01-01 is a partial day on all three; no earlier capacity days exist. sase update put each host on sase 0.20.0+181.gd83d32f3b (includes record commit d041d7c7a6) and sase-core-rs 0.49.0+8.gce6e2d1af (includes gateway route 2ef03199), and restarted its scheduler and gateway. Verified per host: ~/.sase/machine_capacity_days.json exists with mode 0600 and timezone America/New_York; samples still being saved at 05:46 EST; GET https://<host>.tail297af1.ts.net/api/v1/capacity/days from apollo returned HTTP 200 with today's entry and no device token. No recorder errors matched in the scheduler logs, and the apollo auto-restart ledger is empty. Not verified: a finished day (first is due after midnight).

## Dependencies

- **Depends on:** [dev-54.1.1](dev-54.1.1.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [dev-54.1.2](dev-54.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-54.1.7](dev-54.1.7.md) ◐ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-54.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-54.1.3/README.md) | [dev-54.1.3](dev-54.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-54.1.5--1][1] | Cite the landed recorder and route in the decision record | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
