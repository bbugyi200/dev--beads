# Bead: dev-1e.1.3.1 — Make Bob prove the actual caret and target before expanding

[Bead Pages](../README.md) / [dev-1e.1.3](dev-1e.1.3.md) / dev-1e.1.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.land.md) · **Assignee:** `dev-1e.1.3.1` · **Size:** medium
**Created:** 2026-12-21 23:34:51 EST · **Closed:** 2026-12-22 00:48:22 EST
**Plan:** [202612/capture\_shortcut\_repairs.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/capture_shortcut_repairs.md)

## Description

eligibility: Fix the rewrite and menu policy mismatch, require a complete eligible target, and test the current machine-aware JSON contract.

## Notes

[2026-12-22T05:48:15Z · dev-1e.1.3.1] Eligibility phase evidence. Built and tested on bob-cli master 9e69e910 plus this change (grammar 54, schema 1 unchanged). The landed SHA is the commit from this turn's final declaration; record editor fixtures from that commit, not from 9e69e910.

FIXED: (1) capture-rewrite and the capture-complete % menu load one shared EditorPolicies (record, notebook, URL routing, scopes, tags, machines), so `Fix @dev_tools %sa` stays literal in both. The generic rewrite no longer contains the SASE rule, so no weaker second proof can run. space_sase_recipe is unchanged. (2) The proof requires needs == [sase_payload], one closed inline set at the exact marker and payload offsets, no added error and unchanged item boundaries. `@work+ %sa`, `Fix @ %sa`, and also `Fix # %sa`, `Fix %o: %sa`, `Fix @work: %sa`, `First & %sa` now decline. (3) The real caret reaches the proof: `Fix %s|a`, `Fix %sa|se`, `Fix |%` offer no recipe. A 252-reply old/new differential changed 8 menu replies, all the unwanted row disappearing.

CONTRACT for the editor phase, input `Fix @work:demo %o:agent %sa` + newline + `- detail`, caret 27: no machines -> insert `se: ` at [27,27), cursor 31; one existing space -> `se:`, cursor 31; two machines -> `se:`, cursor 30, continuation 30, next context sase_machine. Marker [24,30); payload [31,31). With two machines and no space the payload is [30,30).

CHECKS: 17095 tests passed, 0 failed (just check run as its fmt, clippy and test parts), just docs-check passed, git diff --check clean, no external docs failures.

ALSO: upstream master CI was red at 9edcd7e5 and 9e69e910 because tests/machines.rs lacked the new `goto` field, so unit tests did not compile. Fixed here (one line).

LATENCY, Linux, matched release builds, 5 fresh copies x 40 runs each, p50/p95 ms old -> new: rewrite pictured 6.26/7.06 -> 6.90/7.88 (+10%/+12%, one more config parse); completion 10.36/13.08 -> 10.16/12.42; parse 8.20/10.36 -> 8.28/10.88; plain dry-run 18.80/23.98 -> 18.72/22.20. scripts/dev/bench_capture did not finish: it stops when the live vault's Git status changes, and something else wrote to it mid-run.
MAC, installed older bob d68ca211 (NOT this change), n=40, quiet machine, p95 ms: rewrite 6.4, completion 10.8, parse 8.7, dry-run 22.4. An earlier run under load 6-10 had completion p95 52.7. OWED: Mac p95 on the landed build, and settled preview in the app. Not built on the Mac because it has 8 GB and rustc for this crate peaks near 6 GB.

[2026-12-22T05:48:22Z · dev-1e.1.3.1] Menu and rewrite share one policy load and one stricter proof; all three reported failures and their siblings decline, the plan's three-row table holds for LF/CRLF, and dry-run preload, empty refusal and clear were checked in a scratch vault. 17095 tests, clippy, fmt, docs-check pass on 9e69e910 plus this change. Mac p95 on the landed build is still owed (see note).

## Dependencies

- **Blocks:** [dev-1e.1.3.2](dev-1e.1.3.2.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.3.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md) | [dev-1e.1.3.1](dev-1e.1.3.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.3.1][1] | Confirm the phase closed | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md

<!-- sase:referenced-by:end -->
