# Bead: dev-q.4.1.1 — Pure-Swift CaptureCore Snipstop wire models, resolver, process client, ranker, and vendored golden vectors

[Bead Pages](../README.md) / [dev-q.4.1](dev-q.4.1.md) / dev-q.4.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.md) · **Assignee:** `dev-q.4.1.1` · **Size:** medium
**Created:** 2026-12-18 11:29:26 EST · **Closed:** 2026-12-18 11:52:08 EST
**Plan:** [202612/bob\_mac\_capture\_snipstop.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_mac_capture_snipstop.md)

## Description

core-catalog: add pure-Swift CaptureCore Snipstop schema v1 models with strict UTF-16/surrogate validation, built-in em-dash fallback snapshot, executable and config-path resolvers, bounded SnipstopProcessClient, refresh state machine, CaptureSnippetPickerRanker, vendored golden_vectors.json, and portable tests.

## Notes

[2026-12-18T16:52:08Z · dev-q.4.1.1] core-catalog done: vendored golden_vectors.json (sha256:53274ffaad629...d730d50, byte-identical to snipstop@021c9fcc), added SnipstopModels/ExecutableResolver+ConfigPathResolver/ProcessClient/CatalogRefreshState/PickerRanker under Sources/CaptureCore (Foundation-only) plus 5 CaptureCoreTests files; Package.swift gains exclude:[Fixtures]; just portable-check green (3545 tests, 0 failures, 1 skipped); epic-symbols clean

## Dependencies

- **Blocks:** [dev-q.4.1.2](dev-q.4.1.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.4.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.1/README.md) | [dev-q.4.1.1](dev-q.4.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.4.1.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.1/README.md

<!-- sase:referenced-by:end -->
