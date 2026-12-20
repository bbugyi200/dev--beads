# Bead: dev-z.2.1.11 — Publish capture grammar 52 and test the client contract

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.11` · **Size:** medium
**Created:** 2026-12-19 16:09:25 EST · **Closed:** 2026-12-20 04:19:40 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

grammar: Finish capture-parse spans, completion and rewrite isolation. Advertise revision 52 only with the full writer and preview contract. Update help, JSON examples, goldens and cross-command tests, and compare keystroke costs.

## Notes

[2026-12-20T07:23:42Z · dev-z.2.1.11--esc_62881aeb] Recovery after --9. Grammar 52 landed across 2ad24260, 0343c804 and 2fa74c4d. Reproduced grammar 51 link refusal in an isolated fixture: without a daily note the preview fails, and without an open Task Link it reports “no movable open Pomodoro Task Link”. With a source link in a later Pomodoro and a current destination, the preview reports moved. Verified a nine-lane smoke run on a private Markdown snapshot at 006445558b38 plus synthetic notes. The runner now preserves --link-draft during route discovery and reads JSON errors on stdout. All 12 Python bench tests pass. The previous phase recorded the same two failing YouTube CLI tests on unchanged 0ef4e323. Added nested marker support and scheduled a direct control at ca799e10 plus current checks. No phase symbols on two reads (origin/main:Justfile unavailable). Final acceptance still requires local and Mac release A/B, current docs, just check and end-to-end tests.

[2026-12-20T08:30:10Z · dev-z.2.1.11--a] Release measurements from 18hxpfwm20c9, bob-cli 0fd86da8 (grammar 51) → 59eb46b5 (52), Cargo 1.95.0. A private 9,161-file Markdown snapshot plus two synthetic notes was identical on both hosts. Both binaries moved the controlled link in preview. The candidate returned the stored recipe during preload. scripts/dev/bench_capture --json, 5 warmups then 30 per binary and lane in AB and BA, private caches, n=60 per binary, nearest-rank p95. Reference arm64 Mac on AC at 100%, lid open, nominal thermal state, no power or performance warnings before or after. Athena x86_64 Linux provides the local comparison.

Lane | input B | Mac p95 ms (change) | Athena p95 ms (change) | stdout B Mac / Athena (one value if identical)
parse-plain | 8 | 8.798→8.776 (−0.3%) | 6.046→6.696 (+10.8%) | 178
parse-link | 18 | 8.274→9.470 (+14.5%) | 6.468→7.092 (+9.6%) | 298
parse-after-commit | 8 | 8.493→8.532 (+0.5%) | 5.942→6.213 (+4.6%) | 178
complete-hash | 1 | 16.064→18.353 (+14.2%) | 21.150→21.095 (−0.3%) | 3113
complete-eq | 2 | 15.954→17.959 (+12.6%) | 22.165→22.009 (−0.7%) | 2562
rewrite-alias | 1 | 8.058→8.181 (+1.5%) | 5.309→6.385 (+20.3%, investigated below) | 248
dry-run-plain | 8 | 10.425→9.813 (−5.9%) | 9.726→9.257 (−4.8%) | 1055 / 1197
dry-run-routed | 19 | 9.665→10.215 (+5.7%) | 9.525→10.640 (+11.7%) | 1076 / 1218
dry-run-link | 18 | 50.701→53.177 (+4.9%) | 54.508→56.292 (+3.3%) | 2626→2753 / 2910→3037 (+127 B for pre-edit state and route)

Candidate-only, n=30 each, input B, Mac / Athena p95 ms, Mac / Athena stdout B
parse-tail 52, 7.009 / 6.475, 396 / 396
parse-multiline 95, 7.465 / 6.660, 844 / 844
dry-run-tail 52, 8.607 / 9.736, 1243 / 1385
dry-run-multiline 95, 9.024 / 9.731, 1403 / 1545
dry-run-preload 25, 8.578 / 8.612, 1710 / 1852

Mac REVIEW_LIMITS none. Max menu 18.353/50 ms, post-commit 8.532/25, max preview 53.177/150. No pooled Mac regression above 20%. Only Athena rewrite-alias flagged in the first run, concentrated in BA. Its single byte bypasses recipe scanning. Focused --only rewrite-alias with the same binaries, snapshot, draft and caches policy, 5 warmups and 60 runs per order (n=120) measured AB 5.562→5.771 and BA 5.456→5.988 ms, pooled p95 5.562→5.988 (+7.7%), stdout 248 B throughout. Including every original and repeat sample (n=180), 5.479→6.185 (+12.9%). No reproducible breach. Rechecked release inputs against the source tree. Subsequent edits are tests and documentation only.

[2026-12-20T08:30:29Z · dev-z.2.1.11--a] Direct controls from 18hxpfwm20c9. At unchanged ca799e10, cargo test --locked --test cli highlights::youtube_create reproduced both inherited failures (4 passed, 2 failed). dry_run_previews_short_and_longform_without_rendering_or_writing at youtube_create.rs:157 showed zero chapters instead of three. create_find_rename_and_doctor_roundtrip_on_short_and_longform at :241 likewise returned 0 vs 3. In 59eb46b5 the parser accepts a nested marker and markerKey alongside the original flat key. All six passed in the candidate full suite. The 8 SASE planner tests, 6 capture::sase_blocks CLI tests, malformed refusal with visible sibling, and many-owner single scan passed too. Mac client vectors are tests/fixtures/capture_sase/parse.json.

Original focused command supplied multiple filters before the Cargo separator and never ran. The full CLI run passed 5,297 tests and failed one new clear assertion. In a synthetic release run the stale one-space edit refused with digest_mismatch, a fresh bind kept the recipe, and clear agreed with preview. Capture also settles the area heading and badge after bind raises the lane (docs/capture.md, Settle). The corrected test expects that exact header and checks the rest of the note byte for byte with one fence removed. It checks preload, preview immutability and commit parity.

The original just docs-check at 59eb46b5 passed all gates (449 tests passed, one optional fonts skip). The mounted plugin-apis page logged the same nonfatal 10,737/8,000 word warning in both runs. No plugin follow-up. The ca799e10 control lint errors were from git check-ignore applying the outer /target/ rule to two tracked Mac landing pages. Isolated the archived control index and verified clean ca799e10 and both landing page exceptions. Current docs clarify explicit clear, the optional agent tag, literal tails, fences and preload. Lint word counter ca799e10 → edited tree, out of 6,000 for each reference page, capture-syntax 5,988→5,997, json-capture 3,942→4,119, json-outputs 3,867→3,867, compatibility 2,787→2,894. All 12 Python bench tests, changed Rust formatting, release-file comparison and git diff --check passed. Two epic-symbol checks reported no entries with the origin/main:Justfile warning. Rerunning corrected focused tests, isolated control and current documentation gates, and just check.

[2026-12-20T08:48:07Z · dev-z.2.1.11--b] Monitor 7y6nheb16cdx on bob-cli e6a05c9aac36f9a1143c3680621257be2e96a3cc passed just check (54 suites, 16,758 passed, 6 ignored, no failures), 15 focused CLI tests, 19 focused library tests and 12 benchmark tests. The dispatch lifecycle now checks the exact settled area, preserved work log and preview/commit parity. The malformed block, client vectors, signed and stale preflight refusals, and six YouTube cases all passed. The isolated ca799e10 docs control passed (449 tests, one fonts skip). Both trees only warned about plugin-apis at 10,737/8,000 words.

The one candidate docs failure was missing literal smoke queries for %sase: and %sase! at #sase-block. Reproduced both missing hits against the previous index. Single-token smoke queries match titles, so the fix names both tokens in the heading, keeps the existing fragment and adds both queries. The 10 targeted search and token tests passed. A strict just docs-build and all 148 search cases passed on the new index. The syntax reference uses 5,999/6,000 words. No source, scripts or crates differ from the measured 59eb46b5. Release metadata and dependencies match 0fd86da8. git diff --check ca799e10 passed. Repeated epic-symbols checks found zero entries. The warning reflects that neither the dev checkout nor its origin/main contains a Justfile.

[2026-12-20T09:02:35Z · dev-z.2.1.11--c] Monitor m4mn7trfqjwn verified clean bob-cli b034b4aff73069fb5d8699f9978adeaa4c2b3f20. just docs-check passed all gates with 148 search cases, 449 unit passes and one optional fonts skip. The plugin-apis warning was nonfatal. just check passed formatting, Clippy and 53 of 54 test suites, including all 5,298 CLI cases. Overall 16,757 passed, 6 ignored and one failed. The second pass of settled_day_survives_production_reconcile_twice encountered maintenance lock contention with retry timeout zero. The exact cargo test --locked -p bob-obsidian --lib filter passed on the same binary in isolation. Holding a scratch BOB_VAULT_SYNC_LOCK_FILE reproduced the failure on pass one. The test shared a machine-wide lock despite its private fixture. Added a private lock with TestEnvGuard without changing the timeout, assertions or production code. rustfmt --check and git diff --check ca799e10 passed and both epic-symbols checks returned no entries. Final verification will compare lock contention with ca799e10 and run both full gates after the test-only commit.

[2026-12-20T09:19:40Z · bryanbugyi34@gmail.com] Verified clean bob-cli ad825fffb78a0728abeb2b8e74aeceaaa1f44906. Grammar 52 exposes byte-accurate literal recipe spans, isolates completion and rewrite, supports preload, explicit clear and optional arming, and preserves the recipe across a guarded claim. just docs-check passed all gates including 148 search cases, generated drift and 449 unit tests with one optional fonts skip. just check passed (54 suites, 16758 passed, 0 failed, 6 ignored). git diff --check ca799e10 passed, zero phase symbols. The reconciliation fixture passed with a competing scratch lock held, which reproduced the failure on ca799e10. Only two lines under cfg(test) differ in src from measured 59eb46b5. Production sources, scripts and crates match that build. Release metadata and dependencies match 0fd86da8. See the previous notes for tests/fixtures/capture_sase/parse.json, synthetic dispatch, controls and paired release results. Mac p95 maxima were 18.353 ms for menus, 8.532 ms after commit and 53.177 ms for previews. Athena rewrite measured +7.7% on repeat and +12.9% over all samples. No reproducible budget breach.

## Dependencies

- **Depends on:** [dev-z.2.1.10](dev-z.2.1.10.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.12](dev-z.2.1.12.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.11](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.11.md) | [dev-z.2.1.11](dev-z.2.1.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.10][1] | Verify boundary between dev-z.2.1.10 (capture-edits) and dev-z.2.1.11 (grammar) | 1 |
| read-by | [agent:dev-z.2.1.11--1][2] | Need the phase scope, design file, and prior notes before resuming verification | 1 |
| read-by | [agent:dev-z.2.1.11--7][2] | Need phase scope and current completion criteria before recording benchmark results or a follow-up | 1 |
| read-by | [agent:dev-z.2.1.11--a][2] | Resume grammar 52 verification from monitor 18hxpfwm20c9 with all previous notes | 1 |
| read-by | [agent:dev-z.2.1.11--b][2] | Audit the assigned phase, latest notes and evidence before verifying and closing it | 1 |
| read-by | [agent:dev-z.2.1.11--c][2] | Verify exact phase identity and status field for guarded close after the final check | 2 |
| read-by | [agent:dev-z.2.1.11--esc_62881aeb][2] | Recover the stranded capture phase including its validation constraints and prior notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.11.md

<!-- sase:referenced-by:end -->
