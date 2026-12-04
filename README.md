# Trails to Azure on Peanuts Native

Notes for bringing up The Legend of Heroes: Trails to Azure (Switch 1, NIS America) in
[Peanuts Native](https://github.com/igawa6/peanuts-native), for a new-game pull request upstream.

This repo holds notes and a copy of the hand-written profile files. It never holds game files, keys, firmware,
`.nup` files, packs, APKs, shader tables built from the game, or logs.

## Status

- Survey: done. See [notes/01-survey.md](notes/01-survey.md).
- Bring-up: plays on the AYN Thor at 60 fps on Turnip and on the system driver, with Trails from Zero's memory layout and Vulkan fix. See [notes/02-bring-up.md](notes/02-bring-up.md).
- Upstream: fork branch [`azure-dev`](https://github.com/ydorb-design/peanuts-native/tree/azure-dev); PR to `dev`: [igawa6/peanuts-native#1695](https://github.com/igawa6/peanuts-native/pull/1695) (opened 2026-12-04). Depends on the Trails from Zero PR [#1691](https://github.com/igawa6/peanuts-native/pull/1691).

## Game

| | |
|---|---|
| Title ID | `0100FBE015910000` (Western release) |
| Update | version 393216 |
| main build ID | `c451a5adcc2ebb581d40c1bfc51ddfcd` |
| SDK | 22.2.8 |
| Graphics | Direct3D 11 through DXVK 1.9.1 on Vulkan, shaders made at run time (no shader split) |

The Asian release (`010085B01388A000`) is a separate title and isn't covered. Its update won't apply to the Western base, or the other way round.

## Files here

- [profile/game-keys.tsv](profile/game-keys.tsv): the hand-written part of `dm/games/0100FBE015910000/game.tsv`.
- [profile/README.md](profile/README.md): the game note for `dm/games/0100FBE015910000/README.md`.
- [notes/03-pr-text.md](notes/03-pr-text.md): the upstream PR text.
