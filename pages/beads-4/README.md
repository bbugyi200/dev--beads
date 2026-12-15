# Bead: beads-4 — bob-cli: swap\_replaces\_local\_svg\_image\_and\_keeps\_caption\_width flakes under parallel just check

[Bead Pages](../README.md) / beads-4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Created by:** [bbugyi200.athena.beads-2.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md) · **Size:** large
**Created:** 2026-12-15 00:04:47 EST

## Description

\## Observation

During the beads-2.4 conflict repair in bob-cli (tree = `e42e4c3e` plus the rebased agents commit,
which does not touch `src/native/highlights_ref/`), `just check` failed exactly one test:

\```
---- native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width stdout ----
thread '...' panicked at src/native/highlights_ref/diagrams.rs:2209:9:
[ Figure
    ( "fig" , [] , [] )
    (Caption
       Nothing [ Plain [ Str "Figure" , Space , Str "caption" ] ])
    [ Plain
        [ Image
            ( "" , [] , [ ( "width" , "50%" ) ] )
            [ Str "Figure" , Space , Str "caption" ]
            ( "figure.svg" , "" )
        ]
    ]
]
test result: FAILED. 9805 passed; 1 failed; 6 ignored
\```

The swapped pandoc native output still points at `figure.svg` instead of the rendered `fig.pdf`. The
SVG-to-PDF swap did not apply on that run.

\## Reruns on the unchanged tree

- `RUST_TEST_THREADS=16 cargo test -p bob-obsidian --lib`: 9806 passed, 0 failed.
- `cargo test -p bob-obsidian --lib swap_replaces_local_svg_image` five times in a row: all passed.

Environment: athena, pandoc 3.1.11.1, `just check` with up to 16 test threads, alongside the other
workspace test binaries.

\## Suspects (unverified)

The test returns early when `swap_native` yields `None` and otherwise asserts on pandoc output. It
writes a one-page PDF into a `TempDir`. Possible causes: contention or a timeout in the pandoc
subprocess under load, or a shared temp or cache path colliding with a concurrent highlights test.
Last touched in `921e51d9` and `7eb82440` (SVG landing work).

---

\## Flake report

- **Test:** `bob-obsidian::native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width`
- **Repro:** `just check (in bob-cli; parallel, up to 16 test threads)`

1 failure in 1 full `just check` run (parallel, up to 16 threads, other test binaries running). Then 0 failures in 1 full rerun of the `bob-obsidian` lib binary at 16 threads, and 0 failures in 5 serial single-test runs, all on the same tree. It has not reproduced serially; it appears only under load.

## +1 Evidence

> **+1** by `beads-2.land` · 2026-12-15 09:19:30 EST
> **Observed since:** 2026-12-15 09:02:51 EST
>
> Independent report from beads-2.2 (PROPOSED FOLLOW-UP #4), relayed by the beads-2 land agent: a sibling test in the same module, native::highlights_ref::diagrams::tests::swap_preserves_identifier_and_drops_source_in_native, failed once in a full cargo test --workspace run (panicked at src/native/highlights_ref/diagrams.rs:1785 'identifier preserved', pandoc Figure AST mismatch, so the swap did not apply) and passed on the next full run with no change to that code. Same shape: the highlights_ref diagram swap intermittently does not apply under parallel load. The fix should cover both tests.

## Lineage

```mermaid
flowchart TD
    n0["beads-4: bob-cli: swap_replaces_local_svg_image_and_keeps_caption_width flakes under parallel just check [ready]"]
```
