# TestGame-DynRPG

Tests of the [DynRPG](https://rewrking.github.io/DynRPG/) plugins that EasyRPG Player emulates.
DynRPG is a patch for RPG Maker 2003 that loads plugins (DLL files) from the `DynPlugins`
folder of a game. EasyRPG Player doesn't run the DLLs: it reimplements each plugin.

A new game starts in the hub (map 14). Each person there leads to the room of one plugin.
In every room, the comments in the event commands say what each plugin call tests and what
you should see.

## Running the tests

- **EasyRPG Player:** open this folder as a game. `EasyRPG.ini` turns the DynRPG patch on.
- **RPG_RT (to compare with the original plugins):** the plugin DLLs are not part of this
  project. Download the ones you need from the links below into a `DynPlugins` folder here,
  and patch `RPG_RT.exe` with DynRPG.
- game_clock and faster_atb_advanced change the game without being called by a comment, so
  the Player only runs them for games that use them: either their DLL is in `DynPlugins`, or
  `DynRPG.ini` has their section, as it does here.

## Plugins

| Plugin | Author | DLL | Download | Source code | Tested on | Documentation |
| --- | --- | --- | --- | --- | --- | --- |
| Dynamic Text Plugin (DynText) 1.10 | Kazesui | `DynTextPlugin.dll` | [DynRPG-Plugin-Archive/dyntext](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dyntext) | not released | Map 17, DynTextPlugin | [dyntext](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dyntext) |
| DynParams 1.2.2.1 | Aubrey the Bard | `DynParams.dll` | [DynRPG-Plugin-Archive/dynparams](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dynparams) | [dynparams/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dynparams/src) | Map 22, DynParams | [dynparams](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dynparams) |
| Particle Effects V1 | Kazesui | `ParticleEffects.dll` (and `Particle.PNG`) | [DynRPG-Plugin-Archive/particle_effects_v1](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v1) | [particle_effects_v1/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v1/src) | Map 23, Particle Effects V1 | [particle_effects_v1](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v1) |
| Particle Effects V2 2.01 | Kazesui | `KazeParticles.dll` | [DynRPG-Plugin-Archive/particle_effects_v2](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v2) | [particle_effects_v2/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v2/src) | Map 24, Particle Effects V2 | [particle_effects_v2](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/particle_effects_v2) |
| Main Menu Game Playtime Clock 4.1 (game_clock) | PepsiOtaku | `game_clock.dll` | [DynRPG-Plugin-Archive/game_clock](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/game_clock) | [game_clock/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/game_clock/src) | Map 25, game_clock | [game_clock](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/game_clock) |
| CMS Tools: Advanced Faster ATB 2.0 (faster_atb_advanced) | PepsiOtaku | `faster_atb_advanced.dll` | [DynRPG-Plugin-Archive/faster_atb_advanced](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/faster_atb_advanced) | [faster_atb_advanced/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/faster_atb_advanced/src) | Map 26, faster_atb_advanced | [faster_atb_advanced](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/faster_atb_advanced) |
| Pathfinder | anti-freak | `Pathfinder.dll` | [DynRPG-Plugin-Archive/pathfinder](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/pathfinder) | [pathfinder/src](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/pathfinder/src) | Map 27, Pathfinder | [pathfinder](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/pathfinder) |
| Kaze Line of Sight Plugin 1.01 (KazeLoS) | Kazesui | `KazeLoS.dll` | [DynRPG-Plugin-Archive/kazelos](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/kazelos) | not released | Map 28, KazeLoS | [kazelos](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/kazelos) |
| DynDataAccess 1.2 | Aubrey the Bard, DJC, xshobux | `DynDataAccess.dll` | [AubreyTheBard/DynDataAccess](https://github.com/AubreyTheBard/DynDataAccess/blob/master/DynDataAccess/DynPlugins/DynDataAccess.dll) | [AubreyTheBard/DynDataAccess](https://github.com/AubreyTheBard/DynDataAccess/tree/master/DynDataAccess/DynPlugins/DynDataAccess) | Map 29, DynDataAccess (the enemy commands run in the battle against troop 91, started from that map) | [dyndataaccess](https://github.com/oulianov/DynRPG-Plugin-Archive/tree/main/dyndataaccess) |

Notes on the tests:

- **game_clock** has no commands. Its map shows the variables it writes, and tells you to
  open the main menu, save and load. One person opens the other scenes that show its
  background, one after the other.
- **faster_atb_advanced** has no commands either. Each person on its map sets the speed
  variable to one value and starts a battle, where the speed of the gauges shows.
- **Particle Effects V1** numbers its effects and doesn't save them: start a new game before
  testing that map.
  In RPG_RT, `Particle.png` must be in `DynPlugins` beside the DLL: it is already there.
- **Particle Effects V2**: every command is tested but `pfx_load_effect`, which does nothing in
  the plugin.
  Use DynRPG 0.20 or later in RPG_RT: the version that comes with the plugin (0.13b) can add
  garbage to a text at the end of a comment.

## Original demos

The demos that the plugins were released with. The cave in the room of a plugin leads to its
demo, the stairs in the demo lead back.

| Plugin | Map of the demo |
| --- | --- |
| DynText | Map 33 |
| DynParams | Map 34 |
| Particle Effects V1 | Maps 35 to 38 (the shift key goes to the next one) |
| Particle Effects V2 | Map 39 |
| game_clock | Map 40 |
| Pathfinder | Map 30, common event 4 |
| KazeLoS | Map 31 |
| DynDataAccess | Map 32, common events 5 and 6, troops 92 to 94 |

faster_atb_advanced has no demo. The events are the original ones, except for:

- **Graphics and sounds:** files of the RTP, or of unknown origin, are replaced by free ones.
  The tiles of the Particle Effects V2 map are set again for the free Dungeon chipset.
- **Numbers:** switches, variables, troops and common events that this project already uses
  have other numbers.
- **Particle Effects V1:** maps 1 to 7 of its demo can't be reached in the game and are left out.
- **Particle Effects V2:** the demo ended on a black screen, now it goes back to the room.
  Its black smoke uses `Particle2.png`, because `particle.png` is missing in the download.
- **DynDataAccess:** only the slimes of its battles have a graphic here, the other monsters are
  only visible with the RTP.

## Commands of DynRPG and EasyRPG Player

These need no plugin:

| Command | From | Tested on |
| --- | --- | --- |
| `@call` | DynRPG | Map 20, DynRPG @call |
| `@easyrpg_add` | EasyRPG Player | Map 18, EasyRPG @easyrpg_add |
| `@easyrpg_output` | EasyRPG Player | Map 19, EasyRPG @easyrpg_output |

## Where the plugins are archived

- [oulianov/DynRPG-Plugin-Archive](https://github.com/oulianov/DynRPG-Plugin-Archive): the
  plugins above that had no repository.
- [rewrking/DynRPG-plugin-archive](https://github.com/rewrking/DynRPG-plugin-archive):
  PepsiOtaku's plugins and others.
- [CortiWins/CortiPluginCollection](https://github.com/CortiWins/CortiPluginCollection):
  Corti's plugins.

The documentation each plugin was released with is in oulianov/DynRPG-Plugin-Archive, one
folder per plugin (see the Documentation column).

## Editing the project

The maps and the database are edited with [rpgsync](https://github.com/oulianov/rpgsync),
as Python scripts in a `Scripts` folder that git ignores: run `rpgsync pull` in this folder
to create them.

## Other documentation

- [DynRPG](https://wiki.easyrpg.org/development/technical-details/patches/dynrpg) on the EasyRPG Wiki
- [DynRPG](https://www.makerpendium.de/wiki/DynRPG) on Makerpendium
