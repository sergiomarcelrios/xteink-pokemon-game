# Extras

Optional features layered on top of the base game. Each one has a toggle under
**Pokémon › Settings › Extras** and is compiled only when `CROSSINK_POKEMON_EXTRAS=1`
(set in the `pokemon-x4-pro` and `pokemon-x4-pro-simulator` environments).

- [Save safety](SAVE-SAFETY.md): the rules every extra follows (R1–R11), the backup and restore scripts, and the test ladder.
- Feature specs: [eggs](features/01-eggs.md), [reading streaks](features/02-streaks.md), [book boss](features/03-book-boss.md), [Kindle credit](features/05-kindle-credit.md), [post-game](features/06-post-game.md), [Day Care](features/07-day-care.md), [daily quests](features/08-daily-quests.md), [Party sleep screen](features/10-party-sleep-screen.md).

## Layout

| Part | Files |
|---|---|
| State, toggles, RNG | `lib/Pokemon/PokemonExtras.{h,cpp}` |
| File format (`/.crosspoint/pokemon-extras-{a,b}.bin`) | `lib/Pokemon/PokemonExtrasCodec.{h,cpp}`, `src/pokemon/PokemonExtrasStore.{h,cpp}` |
| Pure rules | `lib/Pokemon/PokemonExtras{Rules,Eggs,Quests,Boss,Kindle,PostGame,Layout}.{h,cpp}` |
| Hooks (reader, sync, sleep, menus) | `src/pokemon/PokemonExtrasHooks.*`, `src/pokemon/PokemonServiceExtras.cpp`, `src/activities/pokemon/PokemonActivity.cpp`, `src/activities/boot_sleep/PartySleepScreen.*` |
| Tests | `test/pokemon_extras`, `test/pokemon_extras_store`, `test/pokemon_extras_compat` |

The rule functions take the current state and the reading minutes credited, and return the
changes; the hooks apply them after the main save commits. With every toggle off, the main save
and reading-stats files stay byte-identical to the base game's.
