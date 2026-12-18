# Bead: dev-q.2 — Go live 1 · install snipstop and seed additive snippets.yml

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.2` · **Size:** small
**Created:** 2026-12-18 09:48:42 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

rollout-seed: generate and verify home/dot_config/snipstop/snippets.yml in a scratch chezmoi clone, gate installing snipstop across reachable hosts and committing snippets.yml additively (leaving sase.yml untouched), and post SEED MANIFEST.

## Notes

[2026-12-18T16:42:13Z · dev-q.2] Scratch seed verified: snipstop 021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5 pinned on origin/main; migrate --from-sase --add-em-dash in scratch chezmoi clone gives 113 global + 17 scoped entries (1 skipped), settings.chezmoi true, keep-sorted blocks; snipstop check --scope sase + --profile capture clean; chezmoi just check clean; sase.yml untouched; snippets_yml sha256 b088278a...; sase.yml baseline ec098220.... No release tarball published, so install source is cargo install --git --rev. Staged gate custom-e9a84725 (Go live 1) with approve/reject/show_status/show_diff; bead stays open for the gate follow-up to land, manifest, and close.

## Dependencies

- **Depends on:** [dev-q.1](dev-q.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.7](dev-q.7.md) ◐ · ⧖ 2026-12-18
- **Blocks:** [dev-q.8](dev-q.8.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.2.md) | [dev-q.2](dev-q.2.md) | 0 |
