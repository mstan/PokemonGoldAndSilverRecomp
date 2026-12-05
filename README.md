# Pokémon Gold and Silver

<img src="assets/boxart/gold.png" alt="Pokémon Gold boxart" width="200"> <img src="assets/boxart/silver.png" alt="Pokémon Silver boxart" width="200">

Built on the shared **gbcllr** engine, with adaptive overworld presentation, native Game Boy Color graphics and the shared **GB/GBC recomp-ui**. The launcher provides boxart, input and audio settings; `Esc` opens settings and Mods during play. Adaptive **Fit to screen** is enabled for fresh profiles, while saved player choices are preserved. Battles and menus retain their original presentation.

Enhancements use gbcllr native mod packages, hooks and host services. The original cartridge is read-only and is never patched or rebuilt. This source repository starts directly on gbcllr; it has no earlier fork implementation or `legacy` branch.

## Screenshots

These screenshots and earlier delivered-preview notes refer to historical builds.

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

Earlier preview builds and their validation notes are historical; the current source has been built and checked on Windows only. Comprehensive game-content, connected-play and sustained performance qualification remain ongoing. The source pin records the engine used by this consumer; broader qualification remains separate.

No release has been published from this repository yet. Preserve your profile when updating. ROMs, boot ROMs, generated cartridge code, compiled binaries and player saves are not included in this repository.

## Build from source

Requires the engine's documented CMake, Ninja, Python, compiler and SDL dependencies. Initialize the pinned engine with `git submodule update --init --recursive`, then use its shared title builder and packager:

```sh
python gbcllr/tools/package_game.py --manifest games.json \
  --rom "gold=/path/to/owned/gold.gbc" \
  --rom "silver=/path/to/owned/silver.gbc" \
  --build-dir build --review --jobs 3 --output preview
```

This produces one quick HLE app supporting both original cartridges. Select the cartridge you own in its launcher and choose Play; the app remembers it and uses the matching cover. No boot ROM is required. Startup, Mods, controls, generation and packaging come from the engine; this repository contains the title data and artwork.

Fresh profiles use Widescreen with Fit to screen. Existing aspect, mod and control choices and native saves stay in their per-cartridge profiles. Linked play uses the existing shared engine path; general connected-play qualification remains separate.

| Variant | Model | Original cartridge SHA256 |
| --- | --- | --- |
| `gold` | CGB | `fb0016d27b1e5374e1ec9fcad60e6628d8646103b5313ca683417f52b97e7e4e` |
| `silver` | CGB | `72b190859a59623cbef6c49d601f8de52c1d2331b4f08a8d2acc17274fc19a8c` |

Native saves and settings use gbcllr’s per-cartridge user profile. Save states are specific to a build. Artwork attribution is in [assets/boxart/README.md](assets/boxart/README.md).
