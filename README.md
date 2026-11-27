# Pokémon Gold and Silver

<img src="assets/boxart/gold.png" alt="Pokémon Gold boxart" width="200"> <img src="assets/boxart/silver.png" alt="Pokémon Silver boxart" width="200">

Initial **Windows and Linux preview builds powered by gbcllr**, with adaptive overworld presentation, native Game Boy Color graphics and the shared **GB/GBC recomp-ui**. The launcher provides boxart, input and audio settings; `Esc` opens settings and Mods during play. Adaptive **Fit to screen** is enabled for fresh profiles, while saved player choices are preserved. Battles and menus retain their original presentation.

Enhancements use gbcllr native mod packages, hooks and host services. The original cartridge is read-only and is never patched or rebuilt. This source repository starts directly on gbcllr; it has no earlier fork implementation or `legacy` branch.

## Screenshots

### Viewport sizes

#### Gold

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Gold — Original](docs/screenshots/gold-normal.png) | ![Gold — Landscape](docs/screenshots/gold-landscape.png) | ![Gold — Portrait](docs/screenshots/gold-portrait.png) |

#### Silver

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Silver — Original](docs/screenshots/silver-normal.png) | ![Silver — Landscape](docs/screenshots/silver-landscape.png) | ![Silver — Portrait](docs/screenshots/silver-portrait.png) |

## Builds and current scope

Initial preview validation is complete for the delivered Windows/Linux builds. Comprehensive game-content, connected-play and sustained performance qualification remain ongoing. See the pinned engine’s `STATUS.md` for the accepted scope and limitations.

Use the current game archive from the project’s release channel when available. Preserve your profile when updating. ROMs, boot ROMs, generated cartridge code, compiled binaries and player saves are not included in this repository.

## Build from source

Requires CMake 3.24+, Ninja, Python 3.11+, GCC or Clang with GNU C extensions, SDL2 and OpenGL. Windows uses MinGW-w64 GCC/Clang; MSVC C is unsupported.

1. Obtain the separate gbcllr source checkout at `engine_revision` in [`games.json`](games.json), then initialize its pinned submodules with `git submodule update --init --recursive`. Supply its location as `GBCLLR_ROOT`; the engine is not vendored here.
2. Supply an original cartridge matching the SHA256 below. Select a matching CGB boot ROM in the graphical launcher, or pass `-DGBCLLR_BOOT_ROM=/path/to/cgb_boot.bin` when configuring.
3. Build into a separate directory for each variant, then open the generated `Play.cmd` (Windows) or `Play.sh` (Linux) beside `gbcllr-run`. These launch the shared graphical UI.

```sh
cmake -S . -B build-gold -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGBCLLR_ROOT="/path/to/gbcllr" \
  -DGAME=gold -DGBCLLR_ROM="/path/to/owned/game.gbc"
cmake --build build-gold --parallel 1
ctest --test-dir build-gold --output-on-failure --no-tests=error
```

For Silver, use `-DGAME=silver`, its matching cartridge, and a separate `build-silver` directory. Gold and Silver each receive their own launcher cover.

The source defaults include the engine’s experimental linked-play UI. Additional compatible cartridge compilation uses `GBCLLR_ADDITIONAL_ROMS`; see the engine README for exact catalogue and peer-compatibility requirements. This does not imply general link-play qualification.

| Variant | Model | Original cartridge SHA256 |
| --- | --- | --- |
| `gold` | CGB | `fb0016d27b1e5374e1ec9fcad60e6628d8646103b5313ca683417f52b97e7e4e` |
| `silver` | CGB | `72b190859a59623cbef6c49d601f8de52c1d2331b4f08a8d2acc17274fc19a8c` |

Native saves and settings use gbcllr’s per-cartridge user profile. Save states are specific to a build. Artwork attribution is in [assets/boxart/README.md](assets/boxart/README.md).
