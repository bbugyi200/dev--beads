# Bead: beads-h — sase-bob rename follow-through on apollo and the Mac (checkout mv, chezmoi update, reinstall)

[Bead Pages](../README.md) / beads-h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Created by:** [bbugyi200.athena.1n0--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.1n0.md) · **Size:** small
**Created:** 2026-12-15 11:05:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-8][1] | beads-8 works in the same renamed repo; its rename note documents the athena-side project registration |
| related | [bead:beads-e][2] | The Mac reinstall needs --with sase-bob because install-dev drops non-PyPI plugins without it (beads-e) |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-8/README.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-e/README.md

<!-- sase:links:end -->

## Description

Athena-side rename landed via plan:202612/sase_bob_repo_rename.md; this bead carries the per-host follow-through for apollo and the Mac. See the proposal field for exact steps.

---

\## Feature proposal

Finish the bobs-org/bob-sase -> bobs-org/sase-bob rename on apollo and the Mac. On 2026-12-15 the ^bob subtask-1 gate (plan:202612/sase_bob_repo_rename.md) renamed the GitHub repo, added the sase--plugin topic, and fixed up athena only. In dotfiles (chezmoi) commit 3c1d27ed, symlink_bob-sase became symlink_sase-bob (-> ../bobs-org/sase-bob), the host-limited entry in home/.chezmoiignore was renamed to match, and the sase.yml comment above bob_sase: was rewritten. The dist name is now sase-bob. The import package bob_sase, the bob_sase: config key, and the `sase bob` command are unchanged.

On each of apollo and the Mac (Tailscale SSH; see the tailnet memory note):
1. If ~/projects/github/bobs-org/bob-sase exists: mv it to ~/projects/github/bobs-org/sase-bob, run `git -C ~/projects/github/bobs-org/sase-bob remote set-url origin git@github.com:bobs-org/sase-bob.git`, then `git pull --ff-only`.
2. Remove the old symlink ~/projects/github/sase-org/bob-sase if it is a symlink. chezmoi does not delete a symlink it no longer manages.
3. `chezmoi update -a --force` creates sase-org/sase-bob where .chezmoiignore allows it.
4. If that host's ~/.local/share/uv/tools/sase/uv-receipt.toml names bob-sase: run `sase plugin uninstall bob-sase`, then `just -f ~/projects/github/sase-org/sase/Justfile install-dev --sync -y --with sase-bob` (acei --with sase-bob). install-dev is human-only, so this goes through a gate. Uninstall first: install-dev merges --with on top of the receipt, and a stale bob-sase entry would fall back to PyPI, where the package does not exist. Both dists also ship the bob_sase module.
5. Verify: the receipt names sase-bob only, `sase bob status` is healthy, and `sase plugin list` shows plugin bob / repo sase-bob as installed.
If the SASE project is registered on that host, repeat the athena re-registration: disable bob-sase, then `sase project add gh:bobs-org/sase-bob -S -n sase-bob`.


The subtask-1 plan scoped its gate to athena only ("Other-machine (apollo/Mac) follow-through beyond the task bead filed in follow-up step 5" is listed under Out of scope). Each host has its own chezmoi apply and install-dev state, and nothing propagates them automatically.

## References

- [plan:202612/sase\_bob\_repo\_rename.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_repo_rename.md)

## Lineage

```mermaid
flowchart TD
    n0["beads-h: sase-bob rename follow-through on apollo and the Mac (checkout mv, chezmoi update, reinstall) [ready]"]
```
