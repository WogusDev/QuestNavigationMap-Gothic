[Deutsch](README.de.md) | **English**

**⬇️ [Download: Releases](https://github.com/WogusDev/QuestNavigationMap-Gothic/releases)**

# Wogus_QuestNavigationMap

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Compatibility](#compatibility)
4. [Minimap](#minimap)
5. [HD Maps](#hd-maps)
6. [Map Markers and Navigation](#map-markers-and-navigation)
7. [NPC Search](#npc-search)
8. [Tiered Hint System / Key System](#tiered-hint-system--key-system)
9. [Limits of the Hint System](#limits-of-the-hint-system)
10. [Gamepads](#gamepads)
11. [Controls](#controls)
12. [Recommendations for Use](#recommendations-for-use)
13. [Community Beta / Status](#community-beta--status)
14. [Credits and Assets](#credits-and-assets)
15. [License and Liability](#license-and-liability)

> **Note:** The screenshots were taken with the German version of the game, so the in-game texts you see in them are German. The captions explain what each screenshot shows. The plugin itself is fully available in English.

## Overview

Wogus_QuestNavigationMap is a Union plugin that extends the PC game "Gothic 2 - Night of the Raven" with the following features:

- Strip compass with an optional close-range minimap ("Exploratory Minimap")
- Classic minimap
- Exploration fog, i.e. a visible area on the map that the player has already visited
- Map markers
- Navigation by setting a navigation marker, including a path display on the minimap and a navigation light that guides the player to the destination; navigation into unvisited areas can optionally be enabled or disabled
- NPC search, which records every encounter with an NPC and can show a marker at the last known position (map, minimap)
- Tiered hint system
- Tiered key search system

The plugin also offers full gamepad support (see [Gamepads](#gamepads)).

It supports the languages German, English and Russian. The language can be chosen automatically or manually in the plugin options. "Russian" absolutely requires a Russian version of Gothic.

About automatic selection: The plugin determines the language that is entered in the file `[GOTHIC2]/System/SystemPack.ini` under "[CORE] -> Language". For German, choose "DEU" there, for English "ENG" and for Russian "RUS".

## Installation

Copy the VDF files into the directory `[GOTHIC2]/Data/Plugins`. To uninstall, remove the files again.

"Union 1.0m" (or higher) must be installed.

## Compatibility

The plugin is compatible with all games/mods that support UNION.

All tests so far (BETA release) have focused largely on "Gothic 2 - Night of the Raven". Version 1.0 should also be compatible with its predecessor "Gothic" as well as the majority (hopefully all?) of mods.

Compatibility with other Ninja/Union plugins is likely, though not guaranteed. In particular, plugins that extend the map should be checked for how well they work together with this plugin.

## Minimap

The plugin supports two kinds of minimap.

**Explorative Minimap:**

| ![Explorative Minimap, compass only](docs/img/IMG01a_ExpMinimap.png) | ![Explorative Minimap](docs/img/IMG01b_ExpMinimap.png) |
|:---:|:---:|
| *Explorative Minimap, compass only* | *Explorative Minimap* |

In its default view it corresponds to a classic strip compass that can be extended at the push of a button by a forward-facing minimap. This minimap only shows the most important information in the immediate vicinity.

**Classic Minimap:**

A fully configurable minimap that shows a wide range of information about the player's surroundings.

| ![Classic Minimap, close view (terrain graphic)](docs/img/IMG02a_ClassicMinimap.png) | ![Classic Minimap, far view](docs/img/IMG02b_ClassicMinimap.png) |
|:---:|:---:|
| *Classic Minimap, close view (terrain graphic)* | *Classic Minimap, far view* |

The options offer numerous settings for the minimap. It is recommended to play around with these settings until you have found the view that best supports your own game.

The Explorative Minimap is aimed more at players who only want a little help.

The Classic Minimap is aimed at players who are used to this feature from modern games and want more info about their surroundings.

<p align="center">
  <img src="docs/img/IMG06_Enemy.png" width="700" alt="Classic Minimap with enemies (map graphic)"><br>
  <em>Classic Minimap with enemies (map graphic)</em>
</p>

The Classic Minimap supports a close view and a far view. The close view can be configured so that the display is based on the following data:

- Map graphic: The graphic of the map is used as the background of the minimap. As a result, the graphic can look very pixelated, since the map area is stretched to the currently visible close range. An upscaled map graphic can help here. It is also possible to extract these map graphics from the game data using external community tools and to upscale them yourself (e.g. with Upscayl). More information on this can be found under [HD Maps](#hd-maps).

  With this option, the minimap is only available if the player owns the map for the current area.

  Please note that the map graphic cannot always be accurate to the player's current world position and is sometimes offset by a few meters. This is NOT a bug of the plugin, but an accuracy problem of the original map. A manual correction of the offset is possible, but goes against the idea of the plugin to support all mods "out of the box" in principle.

  Since the minimap graphic equals the map graphic, special areas such as caves or building interiors are not treated separately.

- Terrain graphic: At runtime, the game evaluates the world data of the surroundings and generates the minimap graphic from it. The display is very precise and can also provide a useful display in special areas such as caves. Minor inaccuracies are to be expected where an area has stronger differences in height.

  The terrain graphic is my personally preferred source for the minimap.

  Please note that the far view is always displayed using the map graphic.

Note: A combination of both data sources would certainly be nice, but unfortunately it fails too often because of the inaccuracies of the original maps.

## HD Maps

Adding upscaled map graphics is optional! The following steps are only necessary if you explicitly want HD maps. In my opinion the game benefits from upscaled graphics, but if you prefer it "classic", you can skip this section.

The map graphics are extracted with community tools; a description is easy to google or to ask for in the community.

For the plugin to find the upscaled maps, they must be named according to a fixed scheme. `<Map>` stands for the name of the original map, for example MAP_NEWWORLD (Khorinis) or MAP_ADDONWORLD (Jharkendar).

`NAVIGATIONMAP_MINI_<Map>.TGA` – for the minimaps. Recommended: 4096 × 4096 pixels.

`NAVIGATIONMAP_HD_<Map>.TGA` – for the large map (and as a fallback for the minimaps if there is no MINI file). Recommended: 2048 × 2048 pixels.

Example: `NAVIGATIONMAP_HD_MAP_NEWWORLD.TGA`

The files must be placed in the directory `[GOTHIC2]/_work/Data/Textures/_compiled`. If a compiled `NAVIGATIONMAP_..._<Map>-C.TEX` from an earlier attempt is already there, please delete it. On first load the game recreates the TEX file, which can cause a brief stutter.

Recommendations for upscaling: The edge length must be a power of two (1024, 2048, 4096). 8192 × 8192 will most likely crash the game. Transparent borders of the original map should be preserved (TGA with alpha channel). If you run into problems: simply delete the files from the "_compiled" directory, both the TGA and the TEX files.

## Map Markers and Navigation

<p align="center">
  <img src="docs/img/IMG03a_Map.png" width="700" alt="The map with markers"><br>
  <em>The map with markers</em>
</p>

The plugin supports one (1) navigation marker and up to seven (7) position markers per map in the game. In addition, there are markers for one (1) NPC as well as one (1) lock/key location.

<p align="center">
  <img src="docs/img/IMG03b_Map.png" width="700" alt="Marker menu on the map"><br>
  <em>Marker menu on the map</em>
</p>

Position markers are used to remember a certain position for later. The navigation marker, in turn, is used to determine a path from the current position to the destination.

Position markers can be set anywhere on the map. In general, the marker always marks the point on the surface; if there is a cave at the same position, it is not accepted as a destination. For setting an underground marker there is a separate option in the marker menu.

By default, navigation markers can only be set in areas the player has already visited. To unlock navigation for all areas from the start, the "exploration fog" can be disabled in the options. Position markers can be converted into a navigation marker; this is helpful for enabling navigation to destinations in caves as well.

Navigation to the destination can also be supported by activating the navigation light. It guides the player to the chosen navigation destination and dissolves as soon as it is reached.

<p align="center">
  <img src="docs/img/IMG04_Navigation.png" width="700" alt="Navigation with path"><br>
  <em>Navigation with path</em>
</p>

## NPC Search

The plugin records all NPCs the player has to do with in their immediate vicinity. It is NOT necessary to interact with them. The name and the position (location) of the NPC are then saved. Through the search it is possible at any time to show the NPC on the map and to mark it.

<p align="center">
  <img src="docs/img/IMG05_NPCSearch.png" width="700" alt="NPC search"><br>
  <em>NPC search</em>
</p>

Important: This is not a live location of the NPCs! If the NPC follows a daily routine or has been bumped off by monsters in the meantime, the NPC search does not "know" that. If the player later is at the place where they expect the NPC and does not find them there, this is marked in the NPC search; only meeting again (dead or alive) leads to an update of the NPC's saved position.

## Tiered Hint System / Key System

The plugin supports the player in following quests by first adding its own quest log. In it, all quests in the game are recorded and additional information, such as the quest giver, is kept.

<p align="center">
  <img src="docs/img/IMG07_Quests.png" width="700" alt="The quest window"><br>
  <em>The quest window</em>
</p>

The core of the system is the activation of different hint levels per quest. Every quest starts at the default level set in the options (default: 0, i.e. no support). The player can raise the level and step by step unlock more information about the current quest. The system knows 3 levels:

- 1 ("Memory"): Gives information the player "could" know. This means that sometimes, when the player has not yet gathered enough information or has not visited the required places, no hints are shown. This level is the least intrusive and very close to the vanilla experience.

- 2 ("Hints"): The information goes beyond ordinary remembering and gives concrete hints about where to look for the solution. The hints are based on the actual locations, but still have a certain fuzziness.

- 3 ("Solution"): The system gives the player the exact quest-relevant locations.

Example: Constantino wants the player to look for various plants for him.

At level 1 the player would remember that on the way from Xardas' tower to the city they passed several meadows on which some of the plants were growing. The system would mark these places (with a little fuzziness).

At level 2 the player would have the inspiration that the plants must be somewhere in their surroundings and have an idea where that could be. The system would mark nearby areas (and also traders), even if the player has not yet visited these places. The search area is also given with some fuzziness.

At level 3 we are no longer talking about remembering or intuition: Here the concrete locations are marked. No fuzziness, just the target marker.

Only one active target is shown on the minimap at a time, even if there are several. To change this, you can open the quest log via the map (!), select the (tracked) quest and switch the target with the corresponding keys. For some quest targets there are also alternative locations (e.g. plants); if a quest target is blocked or in a locked area, for example, an alternative location can be selected this way.

A brief word on the key system: Locks that the player clicks on and for which a key exists in the world are added to the key log (accessible via the quest log). Locks that can only be opened with a lockpick or after quest conditions have been fulfilled are ignored. In addition, keys that are not in the current "world" (or have not been created yet) are ignored as well.

## Limits of the Hint System

Since Gothic itself does not support quest hints, the degree of help the hint system can give always depends on how quests in the game were designed and implemented. If, for example (!), the quest target is only created later, dynamically, based on events in the game, markers may appear later (or not at all). This depends on the quest and is not a general problem.

Example: NPC A sends the player to NPC B to fetch a package. Even at level 3 the hint system shows no target; this is surprising, since a very similar quest was able to show markers perfectly before. The player now sets off on their own, as they always did, and walks into an ambush on the way. Only once it is over does the quest marker suddenly appear; the target was therefore not tied to the quest giver but to the event.

## Gamepads

The plugin has full gamepad support, which builds on the zGamepad plugin by Gratt. Installing zGamepad is therefore required to play the plugin with gamepads.

## Controls

| Function | Keyboard | Gamepad |
|---|---|---|
| Open large map | `M` | Right stick (click) + D-pad left |
| Open quest log | `J` | Right stick (click) + D-pad right |
| Toggle minimap | `CTRL` + `K` | Right stick (click) + D-pad up |
| Set navigation marker (flag) | `CTRL` + `1` | – |
| Set position marker | `CTRL` + `2` … `8` | – |
| Marker menu | `P` | `LT` |
| NPC search | `N` | `LB` |
| Navigation light (with a navigation marker set) | `L` | Right stick (click) + D-pad down |
| Quest window (on the map) | `Q` | `BACK` |
| Raise hint level | hold `E` | hold `LT` + D-pad right |

Further notes on the key layout can be found in the in-game help. In addition, the legend in every menu lists all available inputs.

## Recommendations for Use

Gothic is known for its classic ("hardcore") gameplay experience. The plugin SEEMINGLY contradicts this principle by offering features that extend the classic approach.

The goal during design and development was to provide both Gothic veterans and newcomers with a plugin that is useful to both. Where the central extensions "minimap, map markers, navigation and NPC search" are concerned, the principle always applies that the player can never use more than they already know: the NPC search only for NPCs you have found; navigation only for areas you have already visited; the minimap by default as a simple compass navigation aid; the quest hints "OFF" by default. The player decides for themselves whether and where the help goes beyond that, for example "free" navigation by disabling the exploration fog, or raising the default level for hints, or explicitly raising the level on the quest itself.

My recommendation is therefore: Switch the hint levels off by default and raise them step by step only when needed. Set the minimap so that exactly the amount of information you need is displayed. Enable the exploration fog. And change things where necessary, when needed.

## Community Beta / Status

This is a version that has not yet been fully tested.

What is already in good shape:

- Minimap/compass
- NPC search
- Map markers and navigation
- Stability

Successful in tests so far, but further tests pending:

- Hint system (Gothic 2)
- Performance

Little tested:

- Key/lock hint system
- Story mods

Players are warmly invited to use this version. Because of the scope that thorough testing requires, it is hardly possible for a single person to cover all the eventualities that can occur.

The goal is therefore to collect feedback on how the plugin behaves in concrete game situations. I am particularly interested in

- How does the plugin behave in mods?
- Are sensible hints displayed?
- Does the key system work?

Helpful information for this:

- BetaLog (this must be activated beforehand in the options). If possible, not the entire BetaLog from several hours of play, but only the specific error. It is a text file that is placed in the installation directory; you can check it before sending it.
- The savegame folder with which the error can be reproduced
- A description: What happens, what is expected?
- Screenshots

About the reports: Please only report errors that are clearly errors. As described above, the hint system, for example, has its limits; if a hint is "occasionally" missing, then that is (probably) unavoidable.

## Credits and Assets

The Russian texts were first created by machine and finally proofread by a native speaker. It is worth mentioning that the native speaker knows little about Gothic, so some texts probably sound more wooden than they should.

The plugin builds on zGamepad when gamepads are used. Thanks to Gratt for the excellent plugin!

The keyboard and gamepad symbols come from Xelu (Free Controller & Keyboard Prompts, CC0). Thank you very much!

Some symbols, frames and sound effects are self-made, partly with AI assistance.

## License and Liability

Unofficial: Wogus_QuestNavigationMap is an unofficial fan plugin. Gothic and all related names, worlds and content belong to their respective rights holders. The plugin contains no game files.

**License:** © 2026 Wogus. The plugin is and will remain free.

You may

- use and share it free of charge,
- include it in mod collections and mod packs,
- bundle it with the game or an expansion, including in official stores (GOG & Co.).

Please do not:

- **sell the plugin on its own** or put it behind a paywall,
- pass it on in modified form or pass it off as your own work.

A link back to GitHub and a short message about where it shows up would make me happy – a friendly request, not a condition. For everything else: just ask.

**Liability:** Use is at your own risk. The plugin is provided "as is" without any warranty, and I am not liable for damages arising from its use, including lost savegames. Back up your savegames before trying out plugins. This applies to every plugin, not just this one.

> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
