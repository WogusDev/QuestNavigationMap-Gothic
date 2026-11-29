[Deutsch](README.de.md) | **English**

# Wogus_QuestNavigationMap

An unofficial Union plugin for *Gothic II: Night of the Raven*: minimap, compass, map markers, navigation, NPC search and a tiered hint system.

> **Status: Community Beta 0.9.0** – see [Community Beta](#community-beta).

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Compatibility](#compatibility)
4. [Minimap](#minimap)
5. [HD Maps](#hd-maps)
6. [Markers and Navigation](#markers-and-navigation)
7. [NPC Search](#npc-search)
8. [Hint System and Key System](#hint-system-and-key-system)
9. [Limits of the Hint System](#limits-of-the-hint-system)
10. [Gamepads](#gamepads)
11. [Controls](#controls)
12. [Recommended Use](#recommended-use)
13. [Community Beta](#community-beta)
14. [Credits and Assets](#credits-and-assets)
15. [License and Liability](#license-and-liability)

## Overview

Wogus_QuestNavigationMap is a Union plugin that adds the following features to the PC game *Gothic II: Night of the Raven*:

- Strip compass with an optional close-range minimap ("Exploratory Minimap")
- Classic minimap
- Exploration fog: a visible area on the map that the player has already visited
- Map markers
- Navigation via a navigation marker, including path display on the minimap and a navigation light that guides the player to the destination; navigation into unvisited areas can optionally be enabled or disabled
- NPC search: every encounter with an NPC is recorded, and a marker can show the last known position (map, minimap)
- Tiered hint system
- Tiered key search system

The plugin also offers full gamepad support (see [Gamepads](#gamepads)).

It supports German, English and Russian. The language is selected automatically (game language) or in the plugin options. "Russian" requires a Russian version of Gothic.

## Installation

Copy the VDF files into `[GOTHIC2]/Data/Plugins`. To uninstall, remove the files again.

`Union 1.0m` (or newer) must be installed.

## Compatibility

The plugin is compatible with all games and mods that support Union.

Testing during this beta release has focused largely on *Gothic II: Night of the Raven*. Version 1.0 should also be compatible with the original *Gothic* and the majority (hopefully all?) of the mods.

Compatibility with other Ninja/Union plugins is likely but not guaranteed. In particular, plugins that extend the map should be checked for interoperability with this plugin.

## Minimap

The plugin supports two kinds of minimap.

### Exploratory Minimap

![Exploratory minimap, compass only](docs/img/IMG01a_ExpMinimap.png)
![Exploratory minimap with minimap](docs/img/IMG01b_ExpMinimap.png)

By default it works like a classic strip compass that can be extended at the press of a button by a forward-facing minimap. This minimap only shows the most important information in the immediate vicinity.

### Classic Minimap

A fully configurable minimap that shows a lot of information about the player's surroundings.

![Classic minimap, close view](docs/img/IMG02a_ClassicMinimap.png)
![Classic minimap, far view](docs/img/IMG02b_ClassicMinimap.png)

The options offer numerous minimap settings. It is worth experimenting until you find the view that best supports your own playstyle.

The Exploratory Minimap is aimed at players who want little help. The Classic Minimap is aimed at players who are used to this feature from modern games and want more information about their surroundings.

![Classic minimap with enemies](docs/img/IMG06_Enemy.png)

The Classic Minimap offers a close view and a far view. The close view can be configured to draw from one of these sources:

- **Map graphic:** The map image is used as the minimap background. Because the map area is stretched to the visible close range, the picture can look very pixelated. An upscaled map graphic helps: the graphics can be extracted from the game data with external community tools and upscaled yourself (e.g. with Upscayl). See [HD Maps](#hd-maps) for details. With this option the minimap is only available if the player owns the map of the current area.

  The map graphic does not always match the player's world position exactly and is sometimes offset by a few meters. This is **not** a plugin bug but an accuracy problem of the original map. A manual correction would be possible but contradicts the plugin's idea of supporting all mods "out of the box".

  Since the minimap equals the map graphic, special areas such as caves or building interiors are not treated separately.

- **Terrain graphic:** At runtime the game evaluates the world data around the player and generates the minimap from it. The display is very accurate and also useful in special areas such as caves. Minor inaccuracies are to be expected where the terrain has strong height differences. The terrain graphic is the author's preferred source.

The far view is always drawn using the map graphic.

> Note: Combining both data sources would be nice, but it too often fails because of inaccuracies in the original maps.

## HD Maps

Upscaled map graphics are **optional**. The following steps are only needed if you explicitly want HD maps. If you prefer the "classic" look, skip this section.

Extracting the map graphics is done with community tools; instructions are easy to find or to ask for in the community.

For the plugin to find the upscaled maps, they must follow a fixed naming scheme. `<Map>` stands for the name of the original map, e.g. `MAP_NEWWORLD` (Khorinis) or `MAP_ADDONWORLD` (Jharkendar).

| File | Used for | Recommended size |
|---|---|---|
| `NAVIGATIONMAP_MINI_<Map>.TGA` | minimaps | 4096 × 4096 |
| `NAVIGATIONMAP_HD_<Map>.TGA` | large map (and fallback for the minimaps if there is no MINI file) | 2048 × 2048 |

Example: `NAVIGATIONMAP_HD_MAP_NEWWORLD.TGA`

Put the files into `[GOTHIC2]/_work/Data/Textures/_compiled`. If a compiled `NAVIGATIONMAP_..._<Map>-C.TEX` from an earlier attempt already exists there, delete it. On first load the game rebuilds the TEX file, which may stutter briefly.

Upscaling recommendations:

- The edge length must be a power of two (1024, 2048, 4096). 8192 × 8192 will most likely crash the game.
- Transparent borders of the original map should be preserved (TGA with alpha channel).
- If you run into problems: delete the files in the `_compiled` folder, both the TGA and the TEX files.

## Markers and Navigation

![Map with markers](docs/img/IMG03a_Map.png)

Per map, the plugin supports one (1) navigation marker and up to seven (7) position markers. In addition there are markers for one (1) NPC and one (1) lock/key location.

![Map with markers, detail](docs/img/IMG03b_Map.png)

Position markers remember a spot for later. The navigation marker determines a path from the current position to the destination.

Position markers can be placed anywhere on the map. A marker always marks the point on the surface; if there is a cave at the same position, it is not accepted as a target. For underground markers there is a separate option in the marker menu.

By default, navigation markers can only be placed in areas the player has already visited. To enable navigation to all areas from the start, disable "Exploration fog" in the options. Position markers can be converted into navigation markers, which helps to navigate to targets inside caves.

Navigation can additionally be supported by the navigation light. It guides the player to the chosen destination and dissolves once it is reached.

![Navigation with path and navigation light](docs/img/IMG04_Navigation.png)

## NPC Search

The plugin records every NPC the player comes close to. Interacting with them is **not** required. Name and position (location) are saved. Through the search you can show the NPC on the map and mark it at any time.

![NPC search](docs/img/IMG05_NPCSearch.png)

**Important:** This is not a live location! If the NPC follows a daily routine or has been killed by monsters in the meantime, the NPC search does not "know". If the player later goes to where they expect the NPC and does not find them, this is noted in the NPC search; only meeting the NPC again (dead or alive) updates the saved position.

## Hint System and Key System

The plugin supports the player in following quests by first adding its own quest log. It records all quests of the game together with additional information such as the quest giver.

![Quest window](docs/img/IMG07_Quests.png)

The core of the system is hint levels per quest. Every quest starts at the default level set in the options (default: 0, i.e. no assistance). The player can raise the level and thereby unlock more information about the running quest step by step. There are three levels:

| Level | Name | What the system shows |
|---|---|---|
| 1 | **Reminder** | Information the player *could* know. If the player has not gathered enough information or has not visited the required places, no hints may be shown. Least intrusive, very close to the vanilla experience. |
| 2 | **Hint** | Goes beyond mere remembering and gives concrete hints on where to look for the solution. The hints follow the actual locations but remain somewhat fuzzy. |
| 3 | **Solution** | The system gives the exact quest-relevant locations. |

**Example:** Constantino wants the player to find various plants for him.

- **Level 1:** The player remembers passing several meadows on the way from Xardas' tower to the city where some of the plants grew. The system marks these places with a little fuzziness.
- **Level 2:** The player gets the feeling that the plants must be somewhere nearby and has an idea where. The system marks nearby areas (and also traders), even if the player has never been there. The search area is also fuzzy.
- **Level 3:** We no longer talk about remembering or intuition: the concrete locations are marked. No fuzziness, just the target marker.

Only one active target is shown on the minimap at a time, even if there are several. To change this, open the quest log via the map (!), select the (tracked) quest and switch the target with the matching keys. Some quest targets have alternative locations (e.g. plants); if a target is blocked or lies in a locked area, you can select an alternative location this way.

**Key system (in brief):** Locks that the player clicks and for which a key exists in the world are added to the key log (reachable via the quest log). Locks that can only be opened by lockpicking or after fulfilling quest conditions are ignored. So are keys that are not in the current world or have not been created yet.

## Limits of the Hint System

Gothic itself has no quest hints. How much help the hint system can give therefore always depends on how the quests were designed and implemented. If, for example, a quest target is only created dynamically later by in-game events, markers may appear late or not at all. This depends on the quest and is not a general problem.

**Example:** NPC A sends the player to NPC B to pick up a package. Even at level 3 the hint system shows no target, although a very similar quest showed markers perfectly before. The player sets off on their own and walks into an ambush. Only after it is over does the quest marker suddenly appear: the target was tied to the event, not to the quest giver.

## Gamepads

The plugin has full gamepad support, built on the **zGamepad** plugin by Gratt. zGamepad must be installed to play the plugin with a gamepad.

## Controls

| Function | Keyboard | Gamepad |
|---|---|---|
| Open large map | `M` | Right stick (click) + D-pad left |
| Open quest log | `J` | Right stick (click) + D-pad right |
| Toggle minimap | `CTRL` + `K` | Right stick (click) + D-pad up |
| Navigation light (with a navigation marker set) | `L` | Right stick (click) + D-pad down |
| Set navigation marker (flag) | `CTRL` + `1` | – |
| Set position marker | `CTRL` + `2` … `8` | – |
| Marker menu | `P` | `LT` |
| NPC search | `N` | `LB` |
| Quest window (on the map) | `Q` | `BACK` |
| Raise hint level | hold `E` | hold `LT` + D-pad right |

With the Exploratory Minimap, the toggle switches between "compass only" and "compass with minimap"; with the Classic Minimap it cycles close view, far view and off.

More information on the key layout is in the in-game help. In addition, the legend in every menu shows all available inputs.

## Recommended Use

Gothic is known for its classic ("hardcore") gameplay experience. The plugin only *seemingly* contradicts that principle by offering features that extend the classic approach.

The goal of design and development was a plugin useful to both Gothic veterans and newcomers. For the central features "minimap, map markers, navigation and NPC search" the principle always applies that the player can never use more than they already know:

- NPC search only for NPCs the player has found
- navigation only for areas the player has already visited
- minimap by default as a simple compass aid
- quest hints "OFF" by default

The player decides whether and where the help goes beyond that, for example "free" navigation (by disabling exploration fog), a higher default hint level, or raising the level on a single quest.

**The author's recommendation:** Keep the default hint level off and raise it step by step only when needed. Set the minimap to show exactly as much information as you need. Keep exploration fog enabled and change things only where necessary.

## Community Beta

This version is not yet fully tested.

**Already in good shape:**

- Minimap/compass
- NPC search
- Map markers and navigation
- Stability

**Tested successfully so far, more tests pending:**

- Hint system (Gothic II)
- Performance

**Little tested:**

- Key/lock hint system
- Story mods

Everyone is warmly invited to try this version. Given the effort thorough testing takes, it is nearly impossible for one person to cover every eventuality. The goal is to collect feedback on how the plugin behaves in concrete game situations. I am particularly interested in:

- How does the plugin behave in mods?
- Are the hints sensible?
- Does the key system work?

**Helpful information for bug reports:**

- **BetaLog** (must be enabled first: `BetaLog=1` in the `[NAVIGATIONMAP]` section of `Gothic.ini`). Preferably not the whole log from several hours of play, but only the part with the bug. It is a text file (`NavigationMap_Beta_<date>_<time>.log`) in the main Gothic folder; you can check it before sending.
- The savegame folder with which the bug can be reproduced
- A description: what happens, what is expected?
- Screenshots

**Please report via [GitHub Issues](https://github.com/WogusDev/QuestNavigationMap-Gothic/issues).**

Please report only errors that are clearly errors. As described above, the hint system has its limits; if a hint is missing now and then, that is (probably) unavoidable.

## Credits and Assets

- The Russian texts were first created by machine translation and then proofread by a native speaker. She is not familiar with Gothic, so some texts probably sound stiffer than they should.
- The plugin builds on **zGamepad** when gamepads are used. Thanks to Gratt for the excellent plugin!
- The keyboard and gamepad icons are by **Xelu** ("Free Controller & Keyboard Prompts", CC0). Thank you!
- Some icons, frames and sound effects are self-made, partly with AI assistance.

## License and Liability

**Unofficial.** Wogus_QuestNavigationMap is an unofficial fan plugin. *Gothic*, *Union* and all related names, worlds and content (including supported mods) belong to their respective owners. The plugin contains no game files.

**License.** © 2026 Wogus. All rights reserved except as expressly granted. The plugin is free of charge. You may:

- use it privately and non-commercially;
- redistribute it unmodified and free of charge, including in mod packs or bundled with the game or mods (also by mod teams), with credit to the author and a link to <https://github.com/WogusDev/QuestNavigationMap-Gothic>.

You may **not**:

- sell the plugin or offer it for payment in any other way (e.g. paywalls, forced donations, paid memberships) – except as a mere inclusion in a game or mod that is distributed anyway;
- modify, decompile or reverse engineer it, or redistribute modified versions.

A short note about where the plugin shows up is appreciated – a friendly request, not a condition. For any further use (e.g. commercial use or modified versions), please ask first via GitHub Issues/Discussions.

**Liability.** Use is at your own risk. The plugin is provided "as is", without warranty of any kind, and I am not liable for damages arising from its use, including lost savegames. Back up your savegames before trying plugins. This applies to every plugin, not just this one.

> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
