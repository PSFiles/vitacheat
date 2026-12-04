# Merge notes

This repository is a consolidated build of `r0ah/vitacheat` plus every unique
contribution found across its forks.

Base: `r0ah/vitacheat@bb8158a` (master, 2024-01-07).

## Method

All 287 forks were compared against upstream. A fork was considered to carry
unique work only when its default branch was **ahead** of upstream — forks that
were merely snapshots of an older upstream state were discarded.

- 287 forks listed
- 269 had a default branch differing from upstream
- **9** were ahead of upstream
- 1 of those (`theAlevan`) contained merge commits only, with no file changes
- **8 forks** contributed content

Cheats were merged as a **union**: upstream blocks kept in their original
order, fork-only blocks appended. Where a fork held an older copy of a file,
its missing blocks were preserved rather than replaced. No upstream cheat was
removed; verified block-by-block (7990 upstream blocks, 0 lost).

## Sources

| Fork | Contribution |
|---|---|
| `nishinji` | 7 new JP titles; 39 cheats merged into 8 existing files; 4 `AUTO PLAY` additions |
| `ness151` | 13 cheats added to `PCSH10001` |
| `abo0od02011` | 6 cheats added to `PCSB00213` |
| `KOlek0` | new `PCSE01037` |
| `sifulony` | new `PCSA00011` |
| `BishamonIl` | metadata/author update to `PCSE00608` |
| `theAlevan` | nothing (merge commits only) |

## Discarded

- `RTH-Retribution/PCSF00482.psv` and `Maiwei50/PCSH10079.psv` — byte-identical
  cheat content to entries upstream already ships with fuller headers. Those
  forks predate the `db/` layout and saved the files at repository root.
- `nishinji/PCSG00361 (2).psv` — empty (no cheats).
- `nishinji/PCSG00361 (3).psv`, `(4).psv` — exact duplicates of `PCSG00361.psv`.
- 21 file deletions made by `nishinji` ("Remove vitamin cheats") — not applied,
  since the merge is additive.
- 260 forks with no commits beyond upstream.

## Normalisation

- All `.psv` files live in `db/`, the folder the plugin loads. Fork files found
  at repository root or under `JP/` were moved there.
- 8 JP files from `nishinji` duplicated titles already present in `db/`; their
  extra cheats were merged into the existing files instead of shadowing them.
- 62 free-text annotation lines inside cheat blocks were converted to `#`
  comments so the files parse cleanly.
- `LIST.md` regenerated from the `# Title:` header of every file (685 entries).

## Second pass: local collection

A local collection of 830 files (822 titles plus 8 alternate variants under
`Check/`) was merged in on top of the consolidated tree.

- 144 titles existed only locally and were copied in as-is.
- 170 titles existed on both sides with different content; 1480 fork-side
  cheats were appended.
- 588 cheat blocks shared a name but carried different code. Both versions are
  kept: the consolidated block keeps its name, the local one is appended with
  an `[alt]` suffix so it can be told apart and tested in-game.
- The 8 `Check/` variants contributed 118 cheats the same way. They are
  unverified alternates and are marked `[alt]` for that reason.

Verified in both directions: no block from the previous commit was lost, and
every block from the local collection is represented.

## Totals

| | Files | Cheat blocks |
|---|---|---|
| Upstream | 676 | 7990 |
| After fork merge | 685 | 8166 |
| After local merge | 829 | 12093 |
