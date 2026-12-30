# Bead: dev-43.1.6 — Link the public research and the Bob docs both ways

[Bead Pages](../README.md) / [dev-43.1](dev-43.1.md) / dev-43.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.6` · **Size:** medium
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 03:55:34 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

## Description

links: Index the plan review study under bob-plugins, link it and its docs page both ways, and apply the reviewer's choices for the memory table and the sase-bob study. Covers dev-23, dev-y and dev-o.

## Notes

[2026-12-30T08:55:34Z · dev-43.1.6] Linked the public research and the Bob docs both ways (dev-23, and dev-o's public edition). Research: new bobs-org/bob-plugins heading with the plan review row, that study's edition line moved under its title with a link to the plan reader docs, and new 202612/bob_sase_agent_loop/bob_sase_agent_loop_public_design.md, checked against sase-bob ec46e89, with its row under sase-bob; the original is untouched. Docs: bob-plugins README 'Public background:' bullet; sase-bob README bullet plus one link each in docs/macro.md and docs/dispatch.md; dev README bob-plugins bullet, 'seven', and the design link in the sase-bob bullet. update_links_note = no, so public_research_links.md was not edited: the memory rows for dev-23, dev-y and dev-o are still missing. Verified: 64 repository links and fragments resolve on the remote or in this diff; git diff --check clean in all four repositories; no hostnames, local paths or private links in the new edition, which passes prettier at 88 columns; bob-plugins validate 15/15, docs:check passed (449 passed, 1 skipped), and bob plugins sync without -F (43 files unchanged). sase-bob ruff check and format pass; mypy fails with 4 errors in sase_api.py because this venv uses the released sase, which lacks newer APIs (already noted on dev-44.1.3); no Python changed here. The full sase-bob test suite was not run for these Markdown edits. The dev README already failed prettier before this change.

## Dependencies

- **Depends on:** [dev-43.1.1](dev-43.1.1.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [dev-43.1.5](dev-43.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.6/README.md) | [dev-43.1.6](dev-43.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`1afc4e7`](https://github.com/bbugyi200/dev/commit/1afc4e72961ec430667ced566b539e374017aabc) | docs(readme): add bob-plugins and the agent loop design to public research | [dev-43.1.6](dev-43.1.6.md) | 2026-12-30 03:56:15 EST |
| dev--research | [`dev--research@cd39199`](https://github.com/bbugyi200/dev--research/commit/cd3919952b174ae75afe85c972a106cd9e2c7f76) | docs(research): publish the sase-bob design study and index bob-plugins | [dev-43.1.6](dev-43.1.6.md) | 2026-12-30 03:56:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.6/README.md

<!-- sase:referenced-by:end -->
