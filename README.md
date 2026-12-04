# Dad Gaming: a Skyrim load order for the Steam Deck

## Purpose

This is a Skyrim load order for dad gaming: short sessions of about 1.5 hours, played by a busy father of young children. Even in one session you should be able to disappear into the world and come back having achieved something.

Legacy of the Dragonborn is the backbone. Relic hunting for the museum gives every session a clear goal, and filling the displays gives motivation for the long run.

The platform is the Steam Deck (SteamOS, Proton, Amethyst Mod Manager, Skyrim AE 1.7.104), so performance and controller play count for every choice.

### Sources of inspiration

We take ideas from these lists. We do not copy their mod lists or build a "lite" version of them.

| Source | What it is | What we take from it |
|---|---|---|
| [Gate to Sovngarde](https://www.nexusmods.com/games/skyrimspecialedition/collections/qdurkx) | A large Nexus collection by JaySerpa, a total overhaul aimed at roleplay and immersion. It installs through Vortex or Wabbajack. Community variants such as *Gate To Sovngarde: Legacies* add Legacy of the Dragonborn. | Quest and adventure choices, and a believable, living world |
| [Immersive & Pure](https://www.nexusmods.com/games/skyrimspecialedition/collections/qfftpq) | A Nexus collection by canliberk of roughly 500 mods: quests, new locations, followers, player homes and an open civil war. It is the version of *Immersive & Adult* without adult content. | Immersion, lore-friendliness and a living world |
| [Tuxborn](https://github.com/Omni-guides/Tuxborn) | A Wabbajack modlist built for the Steam Deck and Linux, with a *Low-Deck* profile that targets 40 FPS on the Deck. | Performance settings and Deck-specific choices: INIs, texture sizes, frame limits |

### Design principles

Every mod and setting is checked against these principles.

1. Every mod must work on the Steam Deck: acceptable performance, playable with the controller, and SKSE plugins built for 1.7.104.
2. Prefer content that gives a session a goal, such as quests, relics and museum displays, over content that only adds grind.
3. The game must always be able to pause. No mods that keep the game running while a menu is open.
4. Immersive and lore-friendly, but without setups that need long preparation at the start of every session.

### Decisions and terms

Decisions are recorded as ADRs in [docs/adr](docs/adr/), and terms in [GLOSSARY.md](GLOSSARY.md). We build the load order until David declares the freeze. Then the playthrough starts, and only save-safe changes go in ([ADR-0001](docs/adr/0001-freeze-before-the-playthrough.md)).

## Tools

- Amethyst Mod Manager
- Skyrim AE **1.7.104** · SKSE **2.3.1** ([ADR-0007](docs/adr/0007-pinned-to-skyrim-ae-1-7-104.md))

> **How the order works in Amethyst:** the **highest priority number wins** a conflict.
> Look at the numbers, not at top or bottom on the screen (that depends on the sort order).
> Green plus = wins a conflict, red minus = loses. After every change: ***Plug-ins sorteren*** (Sort plugins), then deploy. Never *Sync* ([ADR-0003](docs/adr/0003-modular-layout-with-patches-last.md)).

---

## Golden rules

1. **Check every SKSE plugin for 1.7.104 first.** Only another version listed, such as 1.6.1170? Don't install it, or wait.
2. **Add a few mods at a time**, launch the game, and only then continue. An SKSE error message names the `.dll` that failed.
3. **Steam updates:** Skyrim → Properties → Updates → *Only update this game when I launch it*. After an update, update SKSE and Engine Fixes first.
4. **No ENB, Community Shaders, parallax, CPM depth or PBR** on the Deck. Textures 1K, at most 2K ([ADR-0004](docs/adr/0004-graphics-budget-for-the-deck.md)).
5. **Start a new game** after adding gameplay, AI, quest or NPC mods.
6. **Test locations:** a cave (Bleak Falls Barrow), Whiterun at night, the Bannered Mare, and a forest with grass.
7. **Deck frame limit:** 40 FPS (30 in heavy places such as a museum).

---

## Layout

Every mod sits in a group, and the groups have a fixed numbering. Module 1 loads first (lowest priority), module 9 loads last and wins everything. In Amethyst the groups are named as in the column *Name in Amethyst*.

| Module | Group | Name in Amethyst | What goes in it |
|---|---|---|---|
| **1. Foundation** | 1.1 | Game & Engine Altering | SKSE, Address Library, Engine Fixes, USSEP/UCCP, frameworks (SPID, KID, BOS, PapyrusUtil, SkyPatcher), bug fixes, UI basics (SkyUI, I4) |
| | 1.2 | Settings | Settings and survival system mods (Survival Mode Improved, Starfrost) |
| **2. Character & story** | 2.1 | Magic | Magic overhauls (Mysticism) |
| | 2.2 | Enchanting | Enchanting |
| | 2.3 | Perks | Perk overhauls (Adamant) |
| | 2.4 | Quests | Quest mods (Legacy of the Dragonborn) |
| **3. World & atmosphere** | 3.1 | Core Graphics | Base models and textures (SMIM, Skyland Bits and Bobs) |
| | 3.2 | Bob Ross | Landscape: mountains, flora, grass, landscape textures, roads, water |
| | 3.3 | Weather & Lighting | Weather, light, fire, smoke |
| | 3.4 | Audio | Sound (our own addition) |
| **4. Locations** | 4.1 | Places | Cities, villages, new locations |
| | 4.2 | Player Homes | Player homes |
| | 4.3 | Maps | Maps |
| **5. Characters** | 5.1 | NPC | NPC appearance, animals, creatures, dragons |
| | 5.2 | Followers | Followers |
| | 5.3 | Body & Beauty | Skin, hair, eyes, races, body |
| | 5.4 | Skeleton / Ragdoll | Skeleton and ragdoll |
| | 5.5 | Idles & Animations | Animations |
| **6. Equipment** | 6.1 | Weapons, Armor & Clothing | Weapons, armor, clothing |
| | 6.2 | Gear & Equipment | Cloaks, bags, gear (Winter Is Coming) |
| **7. Gameplay** | 7.1 | Gameplay Tweaks & Systems | Combat and systems (Smilodon) |
| | 7.2 | Crafting | Crafting and cooking (Gourmet, Crafting Categories) |
| | 7.3 | Alternate Start | Alternate Start |
| **8. AI & dialogue** | 8.1 | AI | AI overhauls (Immersive Citizens) |
| | 8.2 | Dialogue & Conversations | Dialogue mods |
| **9. Patches** | 9 | Patches | All compatibility patches, always last |

### Rules of thumb

- A patch goes in 9, even when it belongs to a mod from another module. That way it always wins file conflicts. Record conflicts follow the plugin order, which LOOT sets: a patch loads after its masters, and other cases get a *Plugin Rules* entry ([ADR-0003](docs/adr/0003-modular-layout-with-patches-last.md)).
- An NPC overhaul (or its patch) must load after the AI mods, otherwise NPCs get black faces. So put that patch in 9 for the files, and its plugin in the LOOT group `NPC Appearance` for the records ([ADR-0003](docs/adr/0003-modular-layout-with-patches-last.md)).
- A mod without a group in Amethyst points to a forgotten step: always assign a group.

### Source

The layout follows *The Ancient Gamer's Modular Load Order Framework for Skyrim on Xbox*, with three changes for the Steam Deck:

- The cheat module from the original is dropped, so module 8 starts at AI (8.1).
- 3.4 Audio is our own addition.
- Weapons, Armor and Clothing are merged into one group (6.1). Gear & Equipment stays separate (6.2).

---

## 1.1 Game & Engine Altering

| Mod | Version | Choices / notes |
|---|---|---|
| Skyrim Script Extender (SKSE64) Steam | 2.3.1 | |
| Address Library All in One | v13 (up to 1.7.104.0) | Offsets files not needed |
| Engine Fixes beta for Skyrim AE 1.7.99 | 7.0.21 | The preloader (part 2) is **not** needed for 1.7.99 → `[Root_Folder]` stays empty |
| Unofficial Skyrim Special Edition Patch | 4.3.9c | |
| Unofficial Creation Club Content Patch | 8.5 | After USSEP |
| Spell Perk Item Distributor (SPID) | 7.3.3 | Framework |
| Keyword Item Distributor (KID) | 4.1.0 | Framework |
| Base Object Swapper | 3.5.0 | Framework |
| PapyrusUtil AE SE | 4.8 | Framework |
| SkyPatcher | 8.0.1 | Framework |
| Bug Fixes SSE | 10 (for 1.7.99.0 and later) | |
| powerofthree's Tweaks | 1.18.0 | Default ini |
| SkyUI | 6.11 | Needed for MCM menus, Crafting Categories and I4. For merchants with the controller: set **Switch Tab** via MCM > SkyUI > Controls |
| Inventory Interface Information Injector (I4) | 1.1.1 | UI; requires SkyUI |

## 1.2 Settings

| Mod | Version | Choices / notes |
|---|---|---|
| Survival Mode Improved SKSE | 1.7.0 | On top of the Creation *Survival Mode*; tune it mild in the menu. Loses conflicts to Starfrost on purpose |
| Starfrost – A Survival Overhaul | 2.0.0 | Simonrim survival overhaul for the Creation *Survival Mode*. Builds on Survival Mode Improved: it holds the settings for that mod, so it wins their conflicts |

---

## 2.1 Magic

| Mod | Version | Choices / notes |
|---|---|---|
| Mysticism – A Magic Overhaul | 2.5.0 | Main + **Survival Spells Addon**. No Jump Spells, no Ordinator patch. Slower Spell Unlocks = to taste |

## 2.2 Enchanting

_(open, decide before the freeze: [#9](https://github.com/breuerid/kb-skyrim/issues/9))_

## 2.3 Perks

| Mod | Version | Choices / notes |
|---|---|---|
| Adamant – A Perk Overhaul | 6.0.4 | Main + **Crossbow Addon**, **Smithing Addon**, **Simonrim Attack Speed Fix**, **Saints and Seducers Smithing Fix**. **No** Blade & Blunt Integration, **no** Scrambled Bugs Settings. Message about Scrambled Bugs: *Negeren* (Ignore) |

## 2.4 Quests

| Mod | Version | Choices / notes |
|---|---|---|
| Legacy of the Dragonborn | 6.11.0 | Requires a new game. Test the FPS in the museum |

---

## 3.1 Core Graphics

| Mod | Version | Choices / notes |
|---|---|---|
| SMIM SE | 2-08 | **Lite (Same as XBox One Lite)**. No Farming CC patch unless you own that Creation |
| Skyland Bits and Bobs – Performance | 1.91 | |

## 3.2 Bob Ross

Landscape. Order from low to high (highest wins):

| Mod | Version | Choices / notes |
|---|---|---|
| Majestic Mountains Darkside | 4.02 | **AE version**, Moss Rocks **ESL**, **no** Effect Meshes, Sun Direction **North** |
| Skyrim Flora Overhaul | 2.74a | With FPS problems: raise `iMinGrassSize` (60–80) in `skyrim flora overhaul.ini`. No second grass mod |
| Landscape Fixes For Grass Mods | 5.9 | |
| Skyland AIO 1k | 4.32 | Blended Roads **Yes** + SMIM patch **Yes**, Snowy **Stone** Roads, Dirt Roads **No**, Mountains **Majestic Mountain Dark**, all cities on except Windhelm Donor Wall, Towns **Grey**, forts/ruins/boats/tents/windows **Yes**, all mod add-ons **off**, road signs + lanterns **Yes**, water color **none**, Night Skies **None** (Azurite has its own stars). **No** Complex Parallax |
| YXZ Diversity Blended Roads Redone | v1.0 | **CPM – 1K** (no PBR). Main roads **Default**, Reach roads **Moss Stone**. After Skyland. If the roads shine oddly → turn it off |
| Water for ENB | 2.21 | Style **Nordic Blue** (no Shades of Skyrim), **2K**, LOD **Default**, waterfalls **Transparent / 2K / No Parallax**, extra options off. **Must win** (highest in this group) |

## 3.3 Weather & Lighting

| Mod | Version | Choices / notes |
|---|---|---|
| Azurite Weathers III | 3.35 | Regular version (not *Enhanced/CS*). Brightness of interiors and nights in-game via the Azurite power |
| Relighting Skyrim SE | 3.1 | Main file only (Window Shadows version skipped on purpose, for FPS) |
| Cathedral – Luminosity | 4.2 | Only **Cathedral – Luminosity v4.2** |
| Smoking Torches and Candles | 1.76 | **Subtle**, **Optimized**, **ESPFE** |
| Embers XD 1K | 3.3.0 | Flames **Embers HD**, Particle Lights **None**, **Standard (Master + ESP)**, add-ons Fire Magick/Forges/Torches/Lava **on**, Less Flying Embers, Minimize Light Leaks, Reduced Fake Glow, Solitude Braziers, Subtle Smoke. Patches: **Smoking Torches And Candles**, **Survival Mode Improved** (+ Survival Mode). After STAC |

## 3.4 Audio

| Mod | Version | Choices / notes |
|---|---|---|
| Audio Overhaul for Skyrim | **3.4.4 (Non-SKSE)** | 4.1.3 requires Sound Record Distributor, which failed on 1.7.99. Message about SRD: *Negeren* (Ignore). No add-on patches |
| Immersive Sounds Compendium | 3.0 | Weapon Impact **Less Intense + Instant Impacts**, Unarmed default, Draw/Sheathe **Smooth Equip**, Bow **Realistic – No Twang**, Pull default, Arrow Impact **Less Intense**, Smooth Weapon Swings + Silent Arrow Loop **on**, no Extra Gory Killmoves, Demonic Draugr/Well-Mannered Wolves/Sensible Storm Atronachs **on**, Nirnroot **Vanilla**, Silent Weapon Enchants + Silent Left Hand **on**, Dungeon Ambiance **off** |
| Audio Overhaul – Immersive Sounds Integration | 1.1.0 | Made for AOS 4.x; if it sounds a bit odd → turn it off |

---

## 4.1 Places

_(fill before the freeze: [#11](https://github.com/breuerid/kb-skyrim/issues/11))_ Light city and town mods go in before the freeze, standalone new locations after it. The candidates are on the wish list; the evidence is in the [research note](docs/research/places-candidates.md).

## 4.2 Player Homes

_(empty by choice)_ The Legacy Safehouse is the player home ([ADR-0002](docs/adr/0002-legacy-of-the-dragonborn-is-the-backbone.md)).

## 4.3 Maps

_(empty for now)_ Gets a map mod after the freeze (see the wish list).

---

## 5.1 NPC

| Mod | Version | Choices / notes |
|---|---|---|
| Bellyaches Animal and Creature Pack SSE | 1.2 | **Default Replacement** |
| BellyAches HD Dragon Replacer | 1.4 | Not the 8K/4K package |

## 5.2 Followers

_(open: [#12](https://github.com/breuerid/kb-skyrim/issues/12))_

## 5.3 Body & Beauty

Vanilla body for now. Another body is allowed when it's useful or needed.

| Mod | Version | Choices / notes |
|---|---|---|
| Superior Lore-Friendly Hair | N/A | **Rough**, **Performance (1K)** |
| The Eyes of Beauty SSE | 1.2.1 | The option that replaces the vanilla eyes |
| Argonian Retexture SE | 1.0 | 4K on purpose: about 60 MB, and no cheaper alternative of good quality was found ([#7](https://github.com/breuerid/kb-skyrim/issues/7), [ADR-0004](docs/adr/0004-graphics-budget-for-the-deck.md)) |
| CoverKhajiits | 1.3 | **2K** |
| Simply Skin – Female | 2.3 | |
| Simply Skin – Male | 2.1 | |

## 5.4 Skeleton / Ragdoll

_(empty by choice)_ Unless an animation mod in 5.5 needs XPMSSE.

## 5.5 Idles & Animations

_(empty for now)_ Gets Animated Eating and Immersive Animated Looting (see the wish list).

---

## 6.1 Weapons, Armor & Clothing

Order from low to high:

| Mod | Version | Choices / notes |
|---|---|---|
| Cathedral Armory | 3.21 | Including CC content where possible |
| Sleeves of Skyrim | 1.1 | Sleeves for winter realism |
| Unique Armors and Weapons Retexture SE (Xavbio) | 1.4.0 | **Half Res**, all vanilla + **Install Everything** CC, Savior's Hide **Black** + **Pants and Sleeves – Cubemaps**, no Open Helmets patch, no mod add-ons |
| Realistic Armor Overhaul | 5.3.3 (2K) | More realistic Stormcloaks and Imperials. Needs **SRD** (Sound Record Distributor), hence the yellow warning in Amethyst; SRD comes back once it supports 1.7.104 |
| Rustic Clothing SE | 3.0 (2K-1K) | **Last** in the group, so that clothing from Rustic wins |

## 6.2 Gear & Equipment

_(open: [#13](https://github.com/breuerid/kb-skyrim/issues/13))_ Candidate: Winter Is Coming.

---

## 7.1 Gameplay Tweaks & Systems

| Mod | Version | Choices / notes |
|---|---|---|
| Smilodon – Combat of Skyrim | 2.00SSE | Casual, close to vanilla. Not together with Blade & Blunt/Wildcat |

## 7.2 Crafting

| Mod | Version | Choices / notes |
|---|---|---|
| Gourmet – A Cooking Overhaul | 1.2.0 | Cooking |
| Crafting Categories for SkyUI | 1.2.0 | Categories in the crafting menus; requires SkyUI |

## 7.3 Alternate Start

| Mod | Version | Choices / notes |
|---|---|---|
| Alternate Start – Live Another Life | 4.2.6a | Requires a new game |

---

## 8.1 AI

| Mod | Version | Choices / notes |
|---|---|---|
| Immersive Citizens – AI Overhaul AE | 0.4.0.2 | An NPC overhaul (or patch) must load after this, otherwise black faces |

## 8.2 Dialogue & Conversations

_(open, decide before the freeze: [#10](https://github.com/breuerid/kb-skyrim/issues/10))_

---

## 9 Patches

| Mod | Version | Choices / notes |
|---|---|---|
| Deck Name Fix | 0.3.2 | Fixes the name field during character creation |
| Static Mesh Improvement Mod Patch (Relighting Skyrim) | 3.0 | Wins over SMIM |
| Cathedral Armory Patch (Sleeves of Skyrim) | 1 | Wins over Cathedral Armory and Sleeves |
| Legacy of the Dragonborn Patches (Official) | 6.10.10 | Official patches for Legacy |

---

## Deliberately not used

| Mod | Reason |
|---|---|
| Sound Record Distributor / AOS 4.x | Failed to load on 1.7.99. Try again after an update |
| Crash Logger | Not compatible with 1.7.99 |
| Scrambled Bugs | No 1.7.99 version yet. Add later (then reinstall Adamant with *Scrambled Bugs Settings*) |
| Blade & Blunt | Too many SKSE requirements that don't all support 1.7.99 |
| Lux, ELFX, RLO | Lux is for ENB, ELFX is no longer maintained, RLO clashes with Azurite |
| Window Shadows (RT) | FPS; flickers with the full Relighting |
| ENB, Community Shaders, parallax, PBR | Too heavy for the Deck |
| Skyrim Souls | Menus must be able to pause the game (kids 🙂), see [ADR-0005](docs/adr/0005-the-game-must-always-pause.md) |
| Fluffworks, 4K/8K packages | FPS |
| WSCO / WICO | Outdated, UNP, many patches |
| High Poly Head NPC overhauls (Bijin, Pandorable, HPNPC) | Heavy, extra requirements |
| Book of Silence | Doesn't cover the CC content |
| Completionist | Overlaps with The Curator's Companion; one museum tracker is enough |

---

## Wish list

Candidates, not commitments. Ordered by phase first, then by preference ([ADR-0001](docs/adr/0001-freeze-before-the-playthrough.md)).

### Before the freeze

1. Recheck the mods rejected for 1.7.99 against 1.7.104, Crash Logger first: [#15](https://github.com/breuerid/kb-skyrim/issues/15). If Scrambled Bugs works, reinstall Adamant with *Scrambled Bugs Settings*
2. Decide 2.2 Enchanting ([#9](https://github.com/breuerid/kb-skyrim/issues/9)) and 8.2 Dialogue & Conversations ([#10](https://github.com/breuerid/kb-skyrim/issues/10))
3. Legacy add-ons ([research](docs/research/legacy-of-the-dragonborn-complementary-mods.md)): **The Curator's Companion** and **Legacy Of The Dragonborn - Mark Items** in 2.4, **Relic Hunter - Guildmaster Start** in 7.3, the **Creation Club Patch Hub** in 9 after the official patches. Leave moreHUD out of TCC until it supports 1.7.104
4. **The Forgotten City** (Nexus 1.8, clean its 7 ITMs in SSEEdit) and **Wyrmstooth** (Nexus 1.20.3, keep the default start after *Way of the Voice*) in 2.4. Their Azurite weather patches go in 9. Then rerun the official Legacy patches and tick both on page 5 (Quest Displays). Each stays only if it holds the FPS target on the Deck: 40 FPS on the Wyrmstooth island and in the Forgotten City. If not, it moves to *Deliberately not used*
5. **Cutting Room Floor**; the official Legacy patches cover it. **Awesome Artifacts** only if the official Legacy patches FOMOD offers an option for it; its own Legacy patch dates from 2023, before Legacy 6. No option means it moves to *Next playthrough*
6. **Wet and Cold** (or a SPID alternative) and **Wait Your Turn**
7. Decide 5.2 Followers ([#12](https://github.com/breuerid/kb-skyrim/issues/12)) and 6.2 Gear & Equipment ([#13](https://github.com/breuerid/kb-skyrim/issues/13))
8. Places (4.1): **Spaghetti's Cities AIO**, **Spaghetti's Towns AIO** and the *Lite* variants of **JK's interiors**. Rerun the official Legacy patches afterwards: page 7 has patches for five JK's interiors. Each stays only if Solitude and Whiterun hold 40 FPS on a test save and the museum entrance next to the Blue Palace stays clear. If not, it moves to *Deliberately not used*
9. NPC appearance: a Jarls overhaul, **Modpocalypse NPCs v1** or **Northbourne**, then **RS Children**. Their patches go in 9
10. LOD ([#14](https://github.com/breuerid/kb-skyrim/issues/14)), last, because it has to be regenerated after every mod that changes the world

### After the freeze

Save-safe only, checked per mod.

1. **Wheeler** and **Quick Light** (controller convenience)
2. Light animations (5.5): **Animated Eating**, **Immersive Animated Looting**
3. A map mod (4.3)
4. Could-haves: Player Spell Lighting, TB's Improved Dust Particles (512)
5. **Winter Is Coming – Cloaks** (6.2) + *Detailed NPCs – Winter is Coming for NPCs (SPID)*, if [#13](https://github.com/breuerid/kb-skyrim/issues/13) allows it. Check for a Survival Mode patch for warmth
6. Legacy textures, after the museum FPS test: the **2K-1K** file of *Legacy of the Dragonborn 4K-2K - Cleaned and Upscaled Textures* (Nexus 84058) and **Legacy of The Dragonborn - Cube Maps Fixed**. Neither states support for Legacy 6, so check the museum on a test save
7. Standalone new locations (4.1), each checked for save-safety and for new unique items: those are only allowed when Legacy has a display for them. Candidates: **Old Hroldan Ruins**, **Unmarked Locations Pack AIO**, **Explore Skyrim**

### Waiting for 1.7.104 support

Whatever [#15](https://github.com/breuerid/kb-skyrim/issues/15) finds unsupported. For now: Crash Logger, Scrambled Bugs, SRD (also needed by Realistic Armor Overhaul) + AOS 4.1.3, moreHUD SE (shows The Curator's Companion icons in the world).

### Next playthrough

Mods that aren't save-safe and come up after the freeze, or need a new game and wait for the next one.

1. Quest mods with Legacy displays: Falskaar, Helgen Reborn, Clockwork, Moon and Star, Zim's Immersive Artifacts, Legacy of the Dragonborn - Hall of Forgotten ([research](docs/research/legacy-of-the-dragonborn-complementary-mods.md))

---

## Open points

Not solved yet, only noted:

1. **Legacy of the Dragonborn:** test the FPS in the museum.
