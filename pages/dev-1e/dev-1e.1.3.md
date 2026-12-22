# Bead: dev-1e.1.3 — Repair SASE shortcut eligibility and Mac editing across machine configurations

[Bead Pages](../README.md) / [dev-1e.1](dev-1e.1.md) / dev-1e.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.land.md) · **Assignee:** `dev-1e.1.3.land`
**Created:** 2026-12-21 23:34:51 EST · **Closed:** 2026-12-22 10:44:17 EST
**Plan:** [202612/capture\_shortcut\_repairs.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/capture_shortcut_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_shortcut_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/capture_shortcut_repairs.md

<!-- sase:links:end -->

## Description

Typing %sa and picking the recipe row agree on valid locations. The Mac panel applies Bob's edit, honors the configured machine menu, and preserves manual spelling, undo, and later lines.

## Notes

[2026-12-22T10:57:33Z · dev-1e.1.3.land] Landing triage. Reviewed all 11 notes on dev-1e.1.3.1 and .2. Neither has a PROPOSED FOLLOW-UP or NO COMMIT entry. No new tasks or declines. Also checked the original phases and dev-1e.1 #1 with /sase_new_task. The only inherited proposal, dev-1e.1.1 #1, already has corroboration by dev-1e.1.land on dev-b (both plugin page budgets) and bob-cli-rs (navigation) plus DISCOVERED ISSUE on bob-cli-11y #6. Verified those entries. bob-cli-11y.8 reports navigation back to 5984/6000 and docs passing. The plugin API warning predates this work. No new reproduction to count again. The cc531abc LSP race was fixed in 7381c60f and cancelled jobs with no test steps were runner availability, not test failures.

[2026-12-22T10:57:36Z · dev-1e.1.3.land] Landing review, keep open. Checked both plans, governing decisions, phases, commits and later master history. Bob 83d9079f then f79ac433 share the actual caret and policy proof. CLI 70f7281d CI 51030201407 passed all six shortcut CLI tests and 13 expansion tests after the project relationship and Closed-picker changes. Mac 94f719df/acad9c1d/cc531abc then 7381c60f directly on MACHINE a78a96f8, tree 810aba6c, passed exact-SHA macOS CI 51018535496 attempt 2 (6994 tests, 2 skipped, 0 failures), including the LSP retry and shortcut tests. Later 64eb0e17 only affects agenda and related docs/tests. Independently replayed 24/24 Mac fixtures byte-exactly, rebuilt both text layouts with and without the space and checked [24,30) marker, payload and cursors 31/30. Reviewed the paired Mac figures in dev-1e.1.3.2 #4-5, within budgets under normal load using a harness. The prescribed bench_capture run was interrupted and capture-perf-report was not used. Both symbol lists empty, plan links validate. No sponsor return yet.

[2026-12-22T10:57:40Z · dev-1e.1.3.land] DISCOVERED ISSUE: In 7381c60f through 64eb0e17, I ran the actual CaptureCore decoder, coveringEdit and SaseDirectiveExpansion initializer in Swift on one-rewrite-space.json. It accepts ok=false and accepts replacing se: with "se: " in the reply and its output, creating two spaces at cursor 31. A decoded Int.min cursor overflows cursor - end before range validation (confirmed with subtractingReportingOverflow). The client checks exit and schema only. The hosted malformed case instead changes the rule, so it misses these. Preserve valid replies and reject inconsistent ones before any edit. Also reconcile the Mac menu guidance with the grammar 54 machine handoff and the old grammar 53 current-version sentence in Bob docs. Remaining work belongs to this epic. Tale coder must finish both landings, with a done return to dev-1e before closing dev-1e.1.

[2026-12-22T15:44:17Z · dev-1e.1.3.land--code] Verified and closing. Rechecked both repair phases (dev-1e.1.3.1, .3.2, closed done) and notes 2-3 here.
Shortcut cases, on Bob 5d634999 (grammar 54): the pictured draft with and without the older space, one and two machines: rewrite and CAPTURE AS row give the same draft and caret (31, or 30 at the colon with two machines), marker [24,30), payload [31,31) or [30,30) in the slot. %s/%s3 stay Schedule. Notebook, open route and open task decline. Clear and preload dry runs pass, an empty recipe is refused.
Note 3 fixed in the tale: the initializer now needs ok=true, an in-range %sa, the exact replacement and caret for the older space, and compares the caret without subtraction. New portable tests cover a failed reply, a second separator, extreme cursors and trigger offsets; all five fail on 64eb0e17. New hosted tests feed three bad exit-0 replies: text stays, queued keys replay once, Return writes nothing. Guides now describe the MACHINE stop in both repos, and Bob docs say grammar 54.
Checks: Mac portable-check on 73bb5e6f plus the fix (3759 tests, 0 failures); the test-target typecheck and the bundle on a scratch Mac copy, plus all 16 hosted shortcut tests there in a stand-in runner (the undo test needed its key sent as a real AppKit event); Bob SASE tests 119 passed; docs-check passed. Hosted 51043038495 built and ran 7024 tests with 0 failures but is red: the suite took 1203.8 s against a 1200 s watchdog, since fixed by sharding in 4a612e40. Hosted 51069998692 on 16cfba19 plus the fix: test 1/2 and package passed, test 2/2 never got a runner. A run on 73bb5e6f is queued.
Matched latency evidence (one Bob 70f7281d, Mac 64eb0e17 vs the validation change, Mac under normal shared load). Panel harness: real panel model, controller and AppKit text view, synthetic vault, one- and two-machine configs, with and without the older space, five interleaved passes, 200 rounds per build, 0 wrong drafts. before -> after p50/p95 ms: settled preview 46.3/132.1 -> 45.5/113.3, rewrite 21.0/80.1 (n=300) -> 21.6/78.2 (n=300), parse 21.2/79.0 -> 21.4/72.3, completion 15.5/50.7 -> 15.3/53.0, keystroke-to-paint 25.6/90.3 -> 25.7/80.7. No lane started more than one request per draft change in either build. Two earlier noisy passes showed a higher p95 after the change; it did not repeat, and the initializer itself costs 0.5 us more. bench_capture on the Mac, isolated tracked fixture, Bob f79ac433 -> 70f7281d, n=60: MACHINE menu 8.6/16.3 -> 9.2/17.6, first parse after commit 10.3/16.6 -> 9.7/18.8, shortcut rewrite 9.1/17.1 -> 8.8/18.1, largest p95 rise 14%. All budgets hold (menu 50, settled preview 150, parse after commit 25, regression 20%). capture-perf-report pairs spans by thread, so the async lanes were paired per process instead.
Later history reviewed: Bob f79ac433..5d634999 (picker, draft refs, relationship output) and Mac 7381c60f..73bb5e6f (agenda, sharded CI, relationship rows) leave the shortcut paths alone; MACHINE a78a96f8 is covered by the two-machine cases.
Triage: no NO COMMIT entries and no new proposals. The one inherited proposal, dev-1e.1.1 #1, is already counted on dev-b and bob-cli-rs and noted on bob-cli-11y #6. No new tasks or declines.

[2026-12-22T18:22:12Z · dev-1e.1.3.land--code] Hosted result after the close: run 51096710185 on Mac 73bb5e6f plus the validation change is green (both test shards, package and check), including the shortcut suites. Earlier attempts only waited for macOS runners. Mac master has since gained 96bdece6 (agent walk mark) and 5165cc58 (docs); portable-check (3773 tests, 0 failures) and docs-check pass on that merge.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1e.1.3.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.land.md) | [dev-1e.1.3](dev-1e.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@ef4815a`](https://github.com/bbugyi200/dev--plans/commit/ef4815afca23ac9e41d6e4ba9b94115379431682) | docs(plans): mark the SASE capture directive and shortcut repair plans done | [dev-1e.1.3](dev-1e.1.3.md) | 2026-12-22 13:28:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1e.1.3.1][1] | Parent epic decisions | 1 |
| read-by | [agent:dev-z.land][2] | Check that the running epic does not overlap the dev-z glyph fix | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1e.1.3.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
