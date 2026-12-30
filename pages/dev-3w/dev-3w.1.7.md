# Bead: dev-3w.1.7 — Update links to the new owner

[Bead Pages](../README.md) / [dev-3w.1](dev-3w.1.md) / dev-3w.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-3w.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.plan.md) · **Assignee:** `dev-3w.1.7` · **Size:** small
**Created:** 2026-12-29 13:08:02 EST · **Closed:** 2026-12-29 16:06:41 EST
**Plan:** [202612/move\_area\_repos\_to\_bugyi\_life.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/move_area_repos_to_bugyi_life.md)

## Description

links: replace old-owner links in the dev README, the dotfiles and the public repos that cite dev's research.

## Notes

[2026-12-29T21:06:41Z · dev-3w.1.7] Updated old-owner (bbugyi200 -> bugyi-life) links across 8 repos: (1) dev: README.md (Mermaid diagram, Related projects table/note, Choosing a project, Public repository research links) and authorized memory note sase/memory/public_research_links.md (per update_links_note=yes), followed by sase memory init (regenerating sase/memory/README.md and sase/task_types.json); (2) chezmoi: all 12 dev--research links in README.md and the clone URL in home/bin/executable_alertctl (keeping local checkout path /home/bryan/projects/github/bbugyi200/fleet unchanged), plus assertion in tests/bash/alertctl_shim_test.sh — verified prettier --check --prose-wrap=always --print-width=88 '**/*.md', just lint-keep-sorted, and bashunit ./tests/bash/alertctl_shim_test.sh (3/3 passed, 8/8 assertions) — commit lands via host finalizer so chezmoi update -a --force applies it afterward; (3) public citing repos: roost (6 files), nut (10 files), snipstop (5 files, verified doc link check), bob-cli (README.md, docs/agents.md, docs/guides/run-another-agent-on-the-same-task.md, and docs/_meta/privacy.yml allowing both bugyi-life/dev--research and the old-owner redirect for mounted docs), sase-bob (3 files, leaving gh_bbugyi200__dev project keys and test fixtures untouched), and mounted bob-plugins (docs/agent-plan-reader.md, discovered via bob-cli just docs-check; verified node scripts/validate-manifests.mjs and npm run docs:inventory:check). Verified all 52 updated dev--research links against origin/main tracked paths, verified all 10 fragment heading slugs, passed git diff --check in all 8 repos, and passed all 10 gates of bob-cli just docs-check (with updated bob-plugins mounted; 449 passed, 1 skipped). Left changelogs, generated pages, test fixtures, non-moved bbugyi200 repos, and fleet README (deferred to verify) untouched.

## Dependencies

- **Depends on:** [dev-3w.1.5](dev-3w.1.5.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3w.1.9](dev-3w.1.9.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-3w.1.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.7/README.md) | [dev-3w.1.7](dev-3w.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`f96548e`](https://github.com/bbugyi200/dev/commit/f96548ee2065fd9dab0340e685c6321f022df57d) | docs(links): update README and public\_research\_links.md to bugyi-life | [dev-3w.1.7](dev-3w.1.7.md) | 2026-12-29 16:08:13 EST |
| chezmoi | [`chezmoi@0d865bb`](https://github.com/bbugyi200/dotfiles/commit/0d865bb17c88a55f905dc8f2706278defe48f2c0) | docs(links): update research links and alertctl clone URL to bugyi-life | [dev-3w.1.7](dev-3w.1.7.md) | 2026-12-29 16:08:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3w.1.7][1] | Verify no concurrent changes on dev-3w.1.7 before finishing | 2 |
| read-by | [agent:dev-3w.1.9--1][2] | Check dev-3w disk note, pilot page publishing behavior, and links chezmoi workflow | 2 |
| read-by | [agent:dev-42][3] | Sequencing dev-23 with related index and link work | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-3w.1.9.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-42/README.md

<!-- sase:referenced-by:end -->
