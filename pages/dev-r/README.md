# Bead: dev-r — Align project macro source resolution for the Rust editor and Python snippet helper

[Bead Pages](../README.md) / dev-r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3.1.6.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.land/README.md) · **Size:** large
**Created:** 2026-12-19 02:35:24 EST

## Description

Reported by dev-q.3.1.6.2 #1. At sase 786a2ad4b1 and sase-core 6c288c2a, the editor uses the supplied root_dir for local macros while Python passes only the selected name to get_all_macros, which discovers files from CWD. With no project argument the loaders also differ in automatic project namespacing. These discovery paths predate the cutover. Reconcile precedence, workspace selection and namespacing for the same requested context without changing process CWD, weakening local trust, or loading untrusted parent configs. Add cross-loader regressions for matching and different launch CWD, collisions and no explicit project, including generated aliases and templates. Preserve opt-in overlay behavior. This is independent of the verified static Snipstop catalog.

---

\## Bug

- **Location:** `sase src/sase/snippet/catalog.py::load_snippet_catalog, src/sase/macro/loader.py::get_all_macros and sase-core crates/sase_core/src/macro_catalog/{entries,loader,loader_sources}.rs`

Run a fresh process with isolated HOME, XDG_CONFIG_HOME=$HOME/.config, SNIPSTOP_CONFIG pointing at an empty version 1 config. Create an unregistered project root with .sase/ and sase/sase.yml. Define a prompt-only macro __snipstop_probe with content Test and snippet: demo there. Define the same macro with snippet: greet in $HOME/.config/sase/sase.yml. From a neutral directory outside the project compare sase_core_rs.load_editor_snippet_catalog(None, str(root), True)["entries"] with editor_helper_entries(load_snippet_catalog(launch_workspace=root)). The editor projects demo plus its capitalized alias, Python projects greet plus its alias. Repeat from the project root to test namespacing. Compare the source rows and macro names as well as the trigger sets.

Editors can advertise a different bare trigger from what the prompt bar and helper expand for the same project.

## Lineage

```mermaid
flowchart TD
    n0["dev-r: Align project macro source resolution for the Rust editor and Python snippet helper [open]"]
```
