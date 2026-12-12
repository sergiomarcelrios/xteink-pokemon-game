# xteink-pokemon-game

A monster-collecting RPG that runs on an e-ink reader and only levels up when you actually read.

![Home, battle and party on an Xteink X4 Pro](docs/screenshots/0-hero.png)

> Firmware for Xteink e-readers (X3, X4, X4 Pro, X4 Classic), inspired by projects in the community. Screenshots come from the desktop simulator with a made-up save and a sample book. Sprites come from the optional art pack, which isn't in this repo (see [Artwork](#artwork)).

## The problem

Reading streak apps nag you. Games eat the time you meant to spend reading. I wanted the opposite: a game on the reader itself that only moves forward while the pages do, with nothing to grind and no phone involved.

## What it does

- **Reading is the XP.** Real page turns train the lead Pokémon in your party. Leave a book open without turning pages and nothing happens.
- **The road comes to you.** While you read, wild encounters, trainers and item finds queue up. A `!` on the home screen tells you something is waiting.
- **Full Gen 1 loop.** Turn-based battles, catching, a 151-entry Pokédex, eight Gym Leaders, the Elite Four, the Champion, evolution by level, stone or trade item, a PC Box and a bag.
- **Still a real e-reader.** EPUB/TXT/XTC reader, reading stats, KOReader sync, 52 small apps, Bluetooth page turners and a Game Boy emulator on the X4 Pro.

### Extras (the layer I added)

Eight opt-in features under **Pokémon › Settings › Extras**, each with its own toggle. All off means the firmware behaves exactly like the base game, byte for byte:

| Extra | What it does |
|---|---|
| Eggs | Find an egg while reading; it hatches after enough reading time and counts as a catch |
| Reading streaks | Daily streak bonus XP and milestone encounters |
| Book boss | Finishing a book (with at least an hour read) summons a strong encounter, once per book |
| Kindle credit | Reading synced from another device via KOReader counts toward XP, with guards against double counting |
| Post-game | Gym rematches and a Battle Tower paid for with Battle Passes earned by reading |
| Day Care | Park a boxed Pokémon to gain a little XP while you read something else |
| Daily quests | Three small goals a day, with item rewards |
| Party sleep screen | Your party, and any egg, on the sleep screen |

## How it works

```mermaid
flowchart LR
  R[Reader: page turns + reading sessions] --> S[Reading stats]
  S --> H[Extras hooks]
  S --> G[Game service]
  H --> X[(pokemon-extras-a/b.bin)]
  G --> M[(pokemon-a/b.bin main save)]
  G --> E[Pending events: encounters, trainers, items]
  E --> UI[Pokémon menu, battles, Pokédex]
  X --> UI
```

- The game core (`lib/Pokemon`) is plain C++ with no hardware calls, so the battle math, XP curves and save codecs run as host unit tests.
- Saves are double-buffered (`-a`/`-b` files with sequence numbers), so a power cut mid-write leaves the previous save intact.
- Extras live in their own files and never change the main save format. Every extra is gated by a compile flag (`CROSSINK_POKEMON_EXTRAS`) and a runtime toggle; a flag-off build is checked to contain zero extras symbols. The rules are in [docs/extras/SAVE-SAFETY.md](docs/extras/SAVE-SAFETY.md).
- Extras logic is split into pure rule functions (`PokemonExtras*.cpp`, fully unit-tested) and thin hooks in the app that call them and do the writes.

## Screenshots

| | |
|---|---|
| ![Home](docs/screenshots/1-home.png) | ![Pokémon menu](docs/screenshots/2-pokemon-menu.png) |
| Home: current book and the lead Pokémon's progress | Pokémon menu with what's coming up next |
| ![Battle](docs/screenshots/3-battle.png) | ![Party](docs/screenshots/4-party.png) |
| A wild battle in progress | Party of six |
| ![Summary](docs/screenshots/5-summary.png) | ![Pokédex card](docs/screenshots/6-pokedex-card.png) |
| Summary: stats, IVs, moves, next evolution | Pokédex entry card |
| ![Gym Leaders](docs/screenshots/7-gym-leaders.png) | ![Extras settings](docs/screenshots/8-extras-settings.png) |
| Gym Leaders, unlocked in order | The Extras toggles |

## Stack

| Layer | Tech |
|---|---|
| Firmware | C++17 on ESP32-C3 / ESP32-S3, Arduino framework, PlatformIO |
| Display + UI | FreeInk SDK (vendored), 1-bit e-ink rendering |
| Game | `lib/Pokemon`: battle engine, XP and evolution rules, save codecs, Extras rules |
| Tests | ~2,200 host tests (CMake + GCC), simulator smoke tests (SDL2) |
| Tooling | Python build scripts for species, moves, learnsets, items and gym data |

## What I learned

- **Save safety is the whole job.** A bug that corrupts a months-long save is worse than any missing feature, so every extra got a compatibility test against a copy of a real save before it went on the device.
- **Pure rules, thin hooks.** Keeping the extras as functions of (state, minutes read) → (changes) made them testable in milliseconds and kept the reader code nearly untouched.
- **Flash is a budget.** The X4 Pro image sits around 92% of its partition; each milestone recorded its size cost before merging.

## How to run

Requirements: Python 3.11+, [PlatformIO](https://platformio.org/), and for the simulator SDL2, OpenSSL, wolfSSL and expat (`brew install sdl2 openssl wolfssl expat pkg-config` on macOS, or the `-dev` packages on Linux).

```sh
# host tests
python3 scripts/gen_i18n.py lib/I18n/translations lib/I18n/
cmake -S test -B build-tests -DCMAKE_BUILD_TYPE=Release
cmake --build build-tests -j
(cd build-tests && ctest)

# desktop simulator (X4 Pro, Pokémon + Extras on)
pio run -e pokemon-x4-pro-simulator
pio run -e pokemon-x4-pro-simulator -t run_simulator

# firmware
pio run -e pokemon-x4-pro          # X4 Pro
pio run -e pokemon-x3              # X3 / X4
```

Flash the `.bin` with **Settings › System › SD Card Firmware Update**. Back up the SD card first with `scripts/extras/backup_sd_save.sh <sd-card> [backup-dir]`. The X3/X4 and X4 Pro/X4 Classic builds target different chips and are not interchangeable.

There is no `.env` file: the build takes no secrets or environment variables. Wi-Fi, sync servers and similar settings are entered on the device.

Regenerating the UI icons (`scripts/generate_icons.py`) needs the Lucide and Tabler icon sets cloned into `freeink-sdk/libs/assets/Icons/lucide` and `assets/tabler-icons`. The built icons are already in the repo.

More docs: [user guide](docs/user-guide.md), [the game](docs/pokemon-game.md), [simulator](docs/simulator.md), [development](docs/development/README.md).

## Artwork

This repo has no Pokémon sprites or other artwork. Without the art pack the game shows a `?` where a sprite would be. With it, copy its `pokemon` folder to the root of the SD card (or to `fs_/` for the simulator). Where the community art comes from, and its terms, is in [NOTICE.md](NOTICE.md) and [docs/third-party-assets.md](docs/third-party-assets.md).

## License

MIT. The upstream [LICENSE](LICENSE) and its copyright notices are kept. Third-party code and credits are listed in [NOTICE.md](NOTICE.md); see also [RIGHTS_AND_ATTRIBUTION.md](RIGHTS_AND_ATTRIBUTION.md).

Pokémon and related names belong to their respective rights holders. This is an unofficial, noncommercial fan project, not affiliated with or endorsed by Nintendo, Creatures Inc., GAME FREAK Inc., The Pokémon Company or Xteink.
