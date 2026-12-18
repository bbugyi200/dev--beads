# Bead: dev-q.5.1.3 — Run headless Neovim + sase-macro-lsp proof and finalize patch

[Bead Pages](../README.md) / [dev-q.5.1](dev-q.5.1.md) / dev-q.5.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) · **Assignee:** `dev-q.5.1.3` · **Size:** small
**Created:** 2026-12-18 11:35:18 EST
**Plan:** [202612/neovim\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/neovim_cutover.md)

## Description

headless-proof: verification-only phase (no repo commit) that applies the registered chezmoi patch with git am --3way in a fresh disposable clone and isolated $HOME, reruns chezmoi just check, and proves scoped loading, zero code-filetype leakage, multi-generation atomic reload + empty {} clearing without duplicates or ghosts, cb/cbb visual wrap + -- (---/---), missing-binary safety, sase-macro-lsp non-duplication, and 5-shim removal via chezmoi apply; refines and supersedes the patch artifact only if proof uncovers a gap.

## Dependencies

- **Depends on:** [dev-q.5.1.2](dev-q.5.1.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.5.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.3/README.md) | [dev-q.5.1.3](dev-q.5.1.3.md) | 0 |
