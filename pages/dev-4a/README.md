# Bead: dev-4a — sase-github: launching by a moved repo's new name creates a second project

[Bead Pages](../README.md) / dev-4a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-3w.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-3w.1.land/README.md) · **Size:** medium
**Created:** 2026-12-30 08:31:37 EST

## Description

Found while landing dev-3w.1, which moved seven project repos to a new GitHub owner and
kept their SASE project keys. That epic did not cause it: any registered GitHub project
whose repo changes owner is affected. Bryan approved filing it in the plan
(`file_sase_fix = yes`).

`_resolve_repo_path_ref` and `_peek_repo_path_ref` in sase-github's
`src/sase_github/workspace/refs.py` turn `owner/repo` into the folder where a new clone
would go, and match a registered project only by that folder. After a transfer the
project keeps its old folder and key, so the new name matches nothing. The resolver then
clones the repo again and allocates a second key.

`sase project add` already gets this right: with `gh:bugyi-life/gtd` it reports the
existing `gh_bbugyi200__gtd` and plans no change. Launch refs should do the same.

**Suggested fix:** when no project uses the derived folder, look for one registered
project whose primary checkout's `origin` is the requested `owner/repo`, before cloning
or allocating a key. Share the matching `sase project add` uses instead of writing it
again. Both resolvers need it, because previews use the peek. If two projects match, stop
with an error. The old name must keep resolving to the same project.

Until then, launch the moved areas with `+<area>`.

---

\## Bug

- **Location:** `sase-github src/sase_github/workspace/refs.py (_resolve_repo_path_ref, _peek_repo_path_ref)`

On sase 0.20.0 with sase-github 0.2.26, for a project registered as
`gh_bbugyi200__gtd` whose origin is now `bugyi-life/gtd`:

- `peek_gh_ref("bbugyi200/gtd")` returns `gh_bbugyi200__gtd`.
- `peek_gh_ref("bugyi-life/gtd")` returns `None`.
- `allocate_canonical_project_name("bugyi-life", "gtd", records)` returns
  `gh_bugyi-life__gtd`, the second key a launch would register.

These calls are read-only. I did not launch by the new name, because that would create
the second project.


A launch by the new name clones the repo again and splits the area's agents, beads and workspaces across two project keys.

## Lineage

```mermaid
flowchart TD
    n0["dev-4a: sase-github: launching by a moved repo's new name creates a second project [open]"]
```
