# Pokémon Gold and Silver Recompiled

> [!WARNING]
> **Early preview — playtesters wanted**
>
> This game boots and appears to run well, but hasn’t been fully tested from start to finish.
>
> Build from source or [join RAID](https://discord.gg/Ad9BwSzctP) to request a playtest build.

Choose Gold or Silver from a single PC build and keep a separate adventure in each version. Widen the window to see farther along a route or turn it upright to see more of the path ahead.

| Gold at cartridge proportions | Gold in landscape | Gold in portrait |
|:---:|:---:|:---:|
| ![Gold at cartridge proportions](docs/screenshots/gold-normal.png) | ![Gold in landscape](docs/screenshots/gold-landscape.png) | ![Gold in portrait](docs/screenshots/gold-portrait.png) |

| Silver at cartridge proportions | Silver in landscape | Silver in portrait |
|:---:|:---:|:---:|
| ![Silver at cartridge proportions](docs/screenshots/silver-normal.png) | ![Silver in landscape](docs/screenshots/silver-landscape.png) | ![Silver in portrait](docs/screenshots/silver-portrait.png) |

## Features

| Available | Feature | What it adds |
|:---:|---|---|
| ☑ | **Adaptive overworld** | Fit to screen expands the visible map in landscape and portrait windows. |
| ☑ | **Original battles** | Battles and menus keep their original framing. |
| ☑ | **Cartridge profiles** | Keep your progress, controls and display choices with each game. |

## Getting started

Build from source with both cartridge images. Use Git, Python 3.11 or later, CMake 3.24+, Ninja, MinGW-w64 GCC, SDL2 and OpenGL development files on Windows. Keep the recursive checkout clean and on the default branch. Put your cartridge files outside the checkout.

Clone with submodules, then replace the example paths with your own.

```sh
git clone --recurse-submodules https://github.com/mstan/PokemonGoldAndSilverRecomp.git
cd PokemonGoldAndSilverRecomp
python gbcllr/tools/title.py --manifest games.json --rom "gold=../gold.gbc" --rom "silver=../silver.gbc" --build-dir ../build-gold --quality optimized --jobs 8
```

Open **gbcllr-run.exe** in the build folder, select your cartridge and choose **Play**. No boot ROM is required.

### Which ROM?

Use the original Gold and Silver cartridges for the combined build. Select either one to play. Compare your file with the SHA-256 in [games.json](games.json) or the table in Build details and references.

## Controls

Move with the arrow keys. **Z / X** act as A / B and **Enter / Right Shift** as Start / Select. **Esc** opens settings and Mods. Hold **Tab** for double speed. You can rebind controls in the launcher.

## Reporting problems

[Open an issue](https://github.com/mstan/PokemonGoldAndSilverRecomp/issues) with the commit you built, operating system, active mods and steps to reproduce the problem. Include where you were in the game, what you expected and what happened. Please leave game images and firmware out of attachments.

<details>
<summary>Build details and references</summary>

| Cartridge | SHA-256 |
|---|---|
| Pokémon Gold | `fb0016d27b1e5374e1ec9fcad60e6628d8646103b5313ca683417f52b97e7e4e` |
| Pokémon Silver | `72b190859a59623cbef6c49d601f8de52c1d2331b4f08a8d2acc17274fc19a8c` |

Keep native saves in your cartridge profile. Save states are specific to the build that made them.

See the [cover art credits](assets/boxart/README.md).

</details>

## License

The [gbcllr engine](https://github.com/mstan/gbcllr) has its own license. Third-party components retain their own licenses. Game images and game data belong to their respective rights holders and are excluded from the source distribution.

---

<p align="center">
  <sub><b>R.A.I.D. — Retro AI Development</b> · a Discord for AI-assisted retro reverse-engineering, decomp &amp; recomp</sub>
</p>

<p align="center">
  <a href="https://discord.gg/Ad9BwSzctP"><img src=".github/raid-discord.png" alt="Join the Retro AI Development (R.A.I.D.) Discord" width="200"></a>
</p>
