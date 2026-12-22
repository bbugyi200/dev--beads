# Bead: dev-1e.1 — Highlight and complete the SASE recipe directive in Bob Mac Capture

[Bead Pages](../README.md) / [dev-1e](README.md) / dev-1e.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.md) · **Assignee:** `dev-1e.1.land`
**Created:** 2026-12-21 13:16:27 EST · **Closed:** 2026-12-22 10:44:50 EST
**Plan:** [202612/sase\_capture\_directive.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_capture_directive.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_capture_directive.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_capture_directive.md

<!-- sase:links:end -->

## Description

Typing %sa on an eligible task line inserts %sase: followed by one space, highlights the marker and leaves the caret ready for a recipe. Schedule, clear, undo and recipe editing keep working.

## Notes

[2026-12-22T04:31:42Z · dev-1e.1.land] Follow-up triage for interrupted landing: dev-1e.1.1 #1 was the only PROPOSED FOLLOW-UP. With bob-cli 7195231d count_words/check_budget and bob-plugins 58aabc22, I verified 6026/6000 on bob-navigation-hotkeys.md (error, 5996 before bob-cli-11y.3 commit 36acd181) and 10737/8000 on plugin-apis.md (pre-existing warning). Corroborated dev-b for both and bob-cli-rs for navigation, and attached the regression to active bob-cli-11y for its docs pass. No new task or decline. The Mac page at cc531abc is 5953/6000. No NO COMMIT entries. No whitelist entries found. Include these outcomes in final close.

[2026-12-22T04:31:45Z · dev-1e.1.land] Landing review, keep open. Read the plan, both closed phases, all 4 notes and history. Bob 83d9079f inherited grammar 53 from ba5652bd, Mac 94f719df/acad9c1d/cc531abc uses genuine 08889b4e fixtures. Reviewed drift including shared Mac fixes ed34dbaa and 9700d631, picker/peek changes, Bob draft refs, projects, and grammar 54 machine routing ebf4c6ef/f466f6f7. On isolated 42dfd969 the pictured two-line edit is [27,27) to cursor 31, directive [24,30), empty payload [31,31). Schedule, explicit clear, preload dry run and duplicate rejection checked. But a dev_tools notebook wrongly expands despite empty completion, @work+ %sa still needs task, Fix %s|a offers SASE mid-token. Rechecked code at f466f6f7. On Linux Swift with cc531abc model methods and Bob replies the reused-space se: edit is rejected, and se: or se! above a note passes through instead of reconciling. The new two-machine colon stop also needs integration with bob-cli-122.10. No paired Mac p95 evidence in phase notes. The noted green 2212269e run does not prove cc531abc (push run 50970567794, recheck). No done return yet. Parent dev-1e has both close flags. The resuming lander must verify the fixes and current CI, record dev-1e return with both actual landed SHAs BEFORE closing dev-1e.1, then verify delegated closure.

[2026-12-22T15:44:50Z · dev-1e.1.3.land--code] Rechecked before closing. All phases dev-1e.1.1, .1.2 and the repair epic .1.3 (with .3.1, .3.2) are closed done. Note 2's gaps are fixed and rechecked on Bob 5d634999: notebook, open route and mid-token no longer expand or offer SASE; both separator edits apply above a note; full spelling reconciles; the two-machine stop opens MACHINE; paired latency evidence is in the dev-1e.1.3 close note. The tale also rejects inconsistent exit-0 replies in the Mac client. Landed evidence: Bob 83d9079f, f79ac433; Mac 7381c60f (exact-SHA CI 51018535496 green on attempt 2, 6994 tests, 0 failures). Later Bob and Mac history reviewed through 5d634999 and 73bb5e6f with no regression to the shortcut. Epic symbols: none. Plan links validate. The dev-1e return was recorded done and read back before this close.
Triage outcomes: dev-1e.1.1 #1 was the only proposal. It is counted on dev-b (both plugin page budgets) and bob-cli-rs (navigation), and noted on bob-cli-11y, whose docs pass brought navigation to 5984/6000. The plugin API guide warning predates this work. No NO COMMIT entries, new tasks or declines.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.land.md) | [dev-1e.1](dev-1e.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.3.1][1] | Grandparent epic decisions | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md

<!-- sase:referenced-by:end -->
