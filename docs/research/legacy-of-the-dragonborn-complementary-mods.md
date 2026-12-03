# Mods that complement Legacy of the Dragonborn

Research note. Accessed 2026-12-03. Load order context: Legacy of the Dragonborn (LotD) 6.11.0, Legacy of the Dragonborn Patches (Official) 6.10.10, Skyrim AE 1.7.104, SKSE 2.3.1 ([ADR-0007](../adr/0007-pinned-to-skyrim-ae-1-7-104.md)).

## How the sources were read

Nexus Mods returned HTTP 403 to every direct fetch, and the LotD wiki on Fandom (HTTP 402) and UESP (HTTP 403) could not be fetched either. Every claim below therefore comes from search-engine excerpts of the cited Nexus pages, not from reading the pages themselves. The cited URL is the page the excerpt came from. Treat every row as "reported by the mod page, not yet read in full", and confirm version numbers and file options on the page before installing.

## Summary

- The one mod in this note that explicitly states 1.7.104 support is **Legacy Of The Dragonborn - Mark Items**: an SKSE plugin that marks items you can still display in the museum. It is UI only and needs no new game.
- **The Curator's Companion (TCC)** is the standard museum tracker for LotD. It is a Papyrus/MCM mod that needs SKSE, SkyUI and PapyrusUtil (all already in the load order). Its in-world and inventory icons depend on **moreHUD**, and moreHUD's changelog names 1.7.99 but not 1.7.104. So under ADR-0007, TCC fits but moreHUD does not yet.
- **Completionist** has a museum mode but its latest entry names 1.7.99 only. Not a fit until it states 1.7.104.
- **Texture upgrade:** the mod the user most likely saw is *Legacy of the Dragonborn 4K-2K - Cleaned and Upscaled Textures* by XilaMonstrr. It is not an LotD team release. The page reports 4K as the maximum and its changelog mentions 2K-1K and 1K-512 versions, which would fit [ADR-0004](../adr/0004-graphics-budget-for-the-deck.md). The page does not say it supports LotD 6.x.
- **Wish list:** Cutting Room Floor is covered by the official patch hub (changes in 6.1.0 and 6.6.0). Awesome Artifacts has its own LotD patch, dated July 2023, older than its current main file (3.7.0, March 2025) and older than LotD 6.11. Whether that patch still matches LotD 6.11 is unverified.
- Quest mods with display support in the official patch hub include The Forgotten City, Moon and Star, Wyrmstooth, Falskaar, Helgen Reborn, Clockwork and Zim's Immersive Artifacts.
- **Relic Hunter** is an Alternate Start option for LotD and needs Alternate Start - Live Another Life, which is already installed.

## Official LotD add-ons and patches

| Mod | Author | What it adds | LotD integration | 1.7.104 status | Texture size | Fits constraints? | Source |
|---|---|---|---|---|---|---|---|
| Legacy of the Dragonborn SSE (6.11.0) | LotD team (icecreamassassin; the wiki names Pickysaurus and SirJesto as managers) | The museum. The page lists SKSE64 as optional ("SKSE enabled functions") and SkyUI as optional for the MCM. A guide says LotD 6 needs `_ResourcePack.esl` from game version 1.6.1130 or later | n/a | No SKSE plugin of its own reported. 1.7.104 is newer than the 1.6.1130 minimum | Not stated | Yes, already installed | [Nexus 11802](https://www.nexusmods.com/skyrimspecialedition/mods/11802), [changelog](https://www.nexusmods.com/skyrimspecialedition/mods/11802?tab=logs), [Full Guide](https://www.nexusmods.com/skyrimspecialedition/articles/2084) |
| Legacy of the Dragonborn Patches (Official) (6.10.10) | LotD team, curated by SirJesto | FOMOD patch hub. Per the Full Guide it auto-detects almost all active supported mods and recommends patches, so install other mods first and rerun it. Requires LotD 6+ and a new game | Official patch hub | No SKSE plugin reported | n/a | Yes, already installed. Rerun the FOMOD after adding any supported mod | [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980), [Full Guide](https://www.nexusmods.com/skyrimspecialedition/articles/2084) |
| Legacy of the Dragonborn - Creation Club Patch Hub | Jelidity (the hub says no official support is offered for CC patches) | Separate FOMOD for Creations with displays, for example Hendraheim, Imperial Dragon Armor, Shadowfoot Sanctum, Rare Curios. Moves new displays into a "Hall of Wonders" MCM checklist section | Community patch hub, not covered by official support | No SKSE plugin reported | n/a | Unclear: only needed if the installed Creations include displayable items. The load order uses Creations (UCCP, Cathedral Armory CC), so worth running | [Nexus 31563](https://www.nexusmods.com/skyrimspecialedition/mods/31563) |
| Legacy of the Dragonborn - The Curator's Companion (7.0.11) | Unverified | MCM tracking of museum rooms, displays, paintings and Dibella statues, with "New / Found / Displayed" icons. Updates when you display items; manual scan at the Prep Station or in the MCM. Since 6.3, Fossils, New Treasure Hunt and Treasure Hunter are built in | Built for LotD. Changelog: "carries forward Legacy 6.10.3"; patch pages cite TCC 7.0.8+ with LotD 6.10.1+ | Requires SKSE64 (off-site), SkyUI, PapyrusUtil SE. Whether it ships a DLL is unverified; none is reported. moreHUD (optional, for icons) is not confirmed for 1.7.104 | Not stated | Yes, with moreHUD left out until it states 1.7.104. The 6.3 changelog says a new game is required, so install before the freeze. MCM menus pause the game (ADR-0005) | [Nexus 38529](https://www.nexusmods.com/skyrimspecialedition/mods/38529) |
| Relic Hunter - Guildmaster Start (Legacy and ASLAL addon) (3.0.1) | Unverified | Extra Alternate Start option themed on LotD. 3.0.0 "updated for Legacy V6". Install after LotD and Alternate Start - Live Another Life | Built for LotD | No SKSE plugin reported | Not stated | Unclear: fits technically (ASLAL is installed), but whether a guildmaster start suits the relic-hunt goal is David's call | [Nexus 12253](https://www.nexusmods.com/skyrimspecialedition/mods/12253) |
| Legacy of the Dragonborn SSE - Settings Loader | Unverified | Saves and loads LotD MCM settings through MCM Helper | Built for LotD | Needs MCM Helper; no game version stated | n/a | No: the page targets LotD 6.2.1 to 6.7.0, not 6.11.0 | [Nexus 70356](https://www.nexusmods.com/skyrimspecialedition/mods/70356) |

## Texture upgrades

| Mod | Author | What it adds | LotD integration | 1.7.104 status | Texture size | Fits constraints? | Source |
|---|---|---|---|---|---|---|---|
| Legacy of the Dragonborn 4K-2K - Cleaned and Upscaled Textures for LotD SSE | XilaMonstrr (uploader); credits icecreamassassin, the LotD author, for the originals. Not released by the LotD team | LotD textures cleaned of compression artifacts, upscaled with chaiNNer/ESRGAN and recompressed to BC7. Facegen textures are a separate choice. The page says the originals were mostly 1K or below | Texture replacer, no plugin. LotD version it targets: not stated. Posted roughly 1,385 days before the excerpt was indexed, so before LotD 6 | No plugin | Max 4K. Changelog mentions a 2K-1K version and a 1K-512 version; the page says "performance options are available" | Unclear: the 2K-1K or 1K-512 file fits ADR-0004, but LotD 6.x support is not stated and newer LotD meshes may not match | [Nexus 84058](https://www.nexusmods.com/skyrimspecialedition/mods/84058) |
| Legacy Textures Upscaled - Legacy of the Dragonborn (v2-0-1a, 13 May 2023) | Lurker667 | All-in-one bundle: Kartoffels' cleaned textures, AgentW's Better Wine Labels, XilaMonstrr's book covers and Lost Library, Visage of the Dragonborn. Changelog v1.6 adds "LotD Textures 2k-1k by XilaMonstrr"; a 1k-512 set exists | Texture replacer. Last update predates LotD 6 | No plugin | 2K-1K and 1K-512 sets reported | Unclear: sizes fit, LotD 6.x match unverified | [Nexus 72484](https://www.nexusmods.com/skyrimspecialedition/mods/72484) |
| Legacy of The Dragonborn - Cube Maps Fixed | Unverified | Replaces vanilla cube maps that LotD overwrote "with files of incorrect format". Recommended by the 4K-2K page | Fix for LotD | No plugin | Not stated | Likely yes (no parallax or PBR reported); LotD 6.x status unverified | [Nexus 85872](https://www.nexusmods.com/skyrimspecialedition/mods/85872?tab=description) |
| Legacy of the Dragonborn - Tweaks and Options | Unverified | Alternative museum wood and glass textures and a re-swizzled staircase mesh | Built for LotD; "current version is compatible with LotD SSE v6" | No plugin reported | Not stated | Unclear: texture size unverified | [Nexus 58517](https://www.nexusmods.com/skyrimspecialedition/mods/58517) |
| Official LotD 2K texture pack | icecreamassassin | An optional "2k Texture Pack" existed for Legendary Edition LotD V19 (August 2017). The base mod shipped with 1K. For SSE, the main page reports that several textures were optimized to 2K inside the main files; no separate SSE pack was found | Official | No plugin | 1K base, 2K pack (LE only) | Not applicable to SSE as far as found; unverified | [Nexus LE 52248](https://www.nexusmods.com/skyrim/mods/52248?tab=files), [Nexus 11802](https://www.nexusmods.com/skyrimspecialedition/mods/11802) |

## Quest and artifact mods with display support

The official patch hub is the place where display support comes in. After installing any of these, rerun the Official Patches FOMOD.

| Mod | Author | What it adds | LotD integration | 1.7.104 status | Texture size | Fits constraints? | Source |
|---|---|---|---|---|---|---|---|
| Cutting Room Floor (README wish list) | Arthmoor | Restores cut content: NPCs, quests, locations | Official patch: 6.1.0 "fixed unresolved error"; 6.6.0 removed the Ring of Khajiit changes because CRF no longer places it. The Nexus copy of CRF triggers that patch | No SKSE plugin reported | Not stated | Yes on the evidence found. New game needed, so before the freeze | [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980), [AFK Mods CRF](https://www.afkmods.com/index.php?%2Ffiles%2Ffile%2F1894-cutting-room-floor%2F=) |
| Awesome Artifacts (README wish list) (3.7.0, 2 Mar 2025) | Unverified | Changes to vanilla artifacts | Own LotD compatibility patch on its files tab: ".DBM.v44", 12 Jul 2023. Whether the Official Patches hub also covers it: unverified | No SKSE plugin reported | Not stated | Unclear: the LotD patch is older than both the current main file and LotD 6.x. Ask the author or check the files tab before installing | [Nexus 13776](https://www.nexusmods.com/skyrimspecialedition/mods/13776?tab=files) |
| Zim's Immersive Artifacts | Unverified | Unique meshes for artifacts | Official patch: Zim's versions of relics appear in the museum. "New game is required for this feature" | No SKSE plugin reported | Not stated | Unclear: texture size unverified | [Nexus 9138](https://www.nexusmods.com/skyrimspecialedition/mods/9138), [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980) |
| The Forgotten City | Unverified | Standalone quest | Official patch (by TheModernStoryTeller): quest display in the Dragonborn Hall after the main quest, plus space for its unique relics | Own SKSE needs not found | Not stated | Unclear: requirements not checked | [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980) |
| Moon and Star | Unverified | Quest | Built into LotD and covered by the official patches. The LotD page says not to use the separate Moon and Star immersion patch; a Dec 2025 sticky on Moon and Star says that patch seems incompatible with LotD 5.0+ | Not stated | Not stated | Unclear: requirements not checked | [Nexus 4301](https://www.nexusmods.com/skyrimspecialedition/mods/4301?tab=posts), [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980) |
| Wyrmstooth | Unverified | Island quest | Official patch has a quest display that enables after the main quest. A separate armory display patch exists. An old LotD FAQ says SSE LotD does not support the SSE Wyrmstooth because its forms were re-rolled | Not stated | Not stated | Unclear: conflicting statements; the FAQ is old | [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980), [Nexus 74671](https://www.nexusmods.com/skyrimspecialedition/mods/74671), [LotD FAQ](https://www.nexusmods.com/skyrim/articles/49974) |
| Falskaar, Helgen Reborn, Clockwork, Gray Cowl, Teldryn Sero, Wheels of Lull | Various | Quest mods | Named in the official patch changelog (e.g. the 2.9.x fix for leftover loose files) | Not checked | Not checked | Unclear: each needs its own check against the Deck budget and 1.7.104. Falskaar adds a new worldspace | [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980) |
| Legacy of the Dragonborn - Hall of Forgotten | Unverified | Unofficial extra museum hall, opened with a crystal delivered by a courier. Adds narrative loot to the checklist | Unofficial add-on. A Bruma patch updated its Hall of Forgotten files "for LotD v6+"; the add-on's own LotD 6 minimum is not stated | Not stated | Not stated | Unclear | [Nexus 64117](https://www.nexusmods.com/skyrimspecialedition/mods/64117) |

## Museum utilities

| Mod | Author | What it adds | LotD integration | 1.7.104 status | Texture size | Fits constraints? | Source |
|---|---|---|---|---|---|---|---|
| Legacy Of The Dragonborn - Mark Items | Unverified | Adds `[M]` next to inventory items that can still be displayed; skips items already on display. UI only, no save changes, no new game | Built for LotD (requires it) | Page: "tested on game version 1.7.104". Requires SKSE64 and Address Library. 1.6.x added in v1.1.1, 1.6.1170 pending. SE 1.5.97, VR, LE not supported | n/a | Yes. Save-safe, so it can also go in after the freeze | [Nexus 196422](https://www.nexusmods.com/skyrimspecialedition/mods/196422) |
| The Curator's Companion | see above | see above | see above | see above | n/a | Yes, without moreHUD | [Nexus 38529](https://www.nexusmods.com/skyrimspecialedition/mods/38529) |
| moreHUD SE (5.4.9.0) | Unverified | HUD icons when looking at items. 5.4.7.0 added museum display icons via the Completionist API; 5.4.9.0 restored TCC in-world icons | Shows TCC and Completionist icons | SKSE plugin. Changelog 5.4.0.0: "updated for runtime 1.7.99". No 1.7.104 entry found | n/a | No, until the page states 1.7.104 (ADR-0007) | [Nexus 12688](https://www.nexusmods.com/skyrimspecialedition/mods/12688) |
| moreHUD Inventory Edition | Unverified | Same icons inside the inventory | Shows TCC icons | SKSE plugin. Page lists "Skyrim SE Version 1.6.317 or greater", SKSE 2.1.3+. No explicit 1.7.104 | n/a | No, until 1.7.104 is stated | [Nexus 18619](https://www.nexusmods.com/skyrimspecialedition/mods/18619) |
| Completionist - Skyrim Completion Tracker (NG) (5.0.0.4) | Unverified | Item and quest tracker with a Museum Mode page and statuses "Displayed", "Occupied", "Displayable" | Has LotD museum support | SKSE plugin (needs Address Library, PapyrusUtil, SkyUI). Latest entry 5.0.0.4: "Updated for Game Version 1.7.99". No 1.7.104 | n/a | No, until 1.7.104 is stated. Overlaps with TCC; one tracker is enough | [Nexus 46358](https://www.nexusmods.com/skyrimspecialedition/mods/46358) |

## Not a fit

| Mod | Reason | Source |
|---|---|---|
| Legacy of the Dragonborn - The Curator's Companion - PBR | PBR is excluded by ADR-0004 | [Nexus 177087](https://www.nexusmods.com/skyrimspecialedition/mods/177087) |
| Parallax Textures For Vanilla Game and Various Mods (has LotD 6.10.0 support) | Parallax is excluded by ADR-0004 | [Nexus 125527](https://www.nexusmods.com/skyrimspecialedition/mods/125527) |
| Legacy of the Dragonborn Cleaned Textures (Kartoffels) | No upscaling; the author calls the improvement "not amazing". The Legacy Textures Upscaled page calls it outdated because LotD dropped the files it overwrote | [Nexus 42975](https://www.nexusmods.com/skyrimspecialedition/mods/42975), [Nexus 72484](https://www.nexusmods.com/skyrimspecialedition/mods/72484) |
| LotD 4K-2K main 4K file | 4K exceeds the 2K ceiling. Only its 2K-1K or 1K-512 file is a candidate | [Nexus 84058](https://www.nexusmods.com/skyrimspecialedition/mods/84058) |
| Legacy of the Dragonborn SSE - Settings Loader | Targets LotD 6.2.1 to 6.7.0, not 6.11.0 | [Nexus 70356](https://www.nexusmods.com/skyrimspecialedition/mods/70356) |
| Moon and Star immersion patch | LotD already includes this; reported incompatible with LotD 5.0+ | [Nexus 4301](https://www.nexusmods.com/skyrimspecialedition/mods/4301?tab=posts) |
| moreHUD SE, moreHUD Inventory Edition, Completionist | For now only: no 1.7.104 statement. Belong under "Waiting for 1.7.104 support" | see Museum utilities |

## Open points

1. None of the Nexus pages could be opened directly (HTTP 403). Every row needs a check on the page itself: version, requirements tab, files tab.
2. The full list of officially supported mods could not be read. It lives in the Official Patches FOMOD and on the LotD wiki ([Supported Mods SSE](https://legacy-of-the-dragonborn.fandom.com/wiki/Supported_Mods_SSE)), which returned HTTP 402. The FOMOD itself is the most reliable list: it shows which patches exist for the installed mods.
3. Whether the 4K-2K pack's 2K-1K or 1K-512 file still matches LotD 6.11 meshes. Not stated on its page.
4. Whether Awesome Artifacts' LotD patch (July 2023) works with LotD 6.11 and Awesome Artifacts 3.7.0, and whether the official hub now covers Awesome Artifacts.
5. Whether TCC installs any SKSE DLL. None is reported; if one exists it needs a 1.7.104 check.
6. Whether moreHUD SE or Completionist have released a 1.7.104 build since the indexed changelogs. Track this in [#15](https://github.com/breuerid/kb-skyrim/issues/15).
7. Authors of TCC, Relic Hunter, Awesome Artifacts, Mark Items, Completionist and moreHUD were not confirmed.
8. Texture sizes of the quest and artifact mods were not checked.
9. Unrelated to LotD but noticed: README.md still names 1.7.99 in "Tools" and in the design principles, while ADR-0007 pins 1.7.104.

## Follow-up: The Forgotten City and Wyrmstooth

Accessed 2026-12-03. Nexus and UESP pages again returned HTTP 403, so claims marked *excerpt* come from search-engine excerpts of the cited page. Lexy's LOTD SE guide was read directly; it pairs both mods with Legacy of the Dragonborn Patches (Official) 6.10.10, the version in this load order.

### Wyrmstooth

- Current version is 1.20.3 on Nexus SE (*excerpt*, [Nexus 45565 files](https://www.nexusmods.com/skyrimspecialedition/mods/45565?tab=files)). Lexy installs that file ([Lexy part 1](https://lexyslotd.com/guide/mod-installation-part-1/)).
- The old LotD FAQ that says SSE Legacy does not support Wyrmstooth (*excerpt*, [LotD FAQ](https://www.nexusmods.com/skyrim/articles/49974)) dates from the unofficial Archive.org port. The official SE release, 1.19, came in February 2021 (*excerpt*, [UESP](https://en.uesp.net/wiki/Skyrim_Mod:Wyrmstooth)). The official patch hub still lists Wyrmstooth on FOMOD page 5 (Quest Displays) and fixed it in 6.10.0 ([Lexy part 10](https://lexyslotd.com/guide/mod-installation-part-10/); *excerpt*, [Nexus 30980](https://www.nexusmods.com/skyrimspecialedition/mods/30980)). No source names 1.20.3 for the patch explicitly.
- No SKSE plugin; SKSE and SkyUI are only used for its MCM (*excerpt*, Nexus 45565). ADR-0007 does not apply.
- Adds an island worldspace north of Solitude (*excerpt*, UESP). Base texture sizes and Deck FPS are unverified. The island needs LOD ([#14](https://github.com/breuerid/kb-skyrim/issues/14)).
- Azurite Weathers III needs *Wyrmstooth Multiple Weathers Patches* (Lexy part 2). Survival Mode Improved detects Wyrmstooth regions itself (*excerpt*, [Nexus article 5460](https://www.nexusmods.com/skyrimspecialedition/articles/5460)).
- By default the quest starts at level 10 after *Way of the Voice*; the MCM can change that (*excerpt*, [Nexus 106606](https://www.nexusmods.com/skyrim/mods/106606)).

### The Forgotten City

- Nexus SE version 1.8 (*excerpt*, [Nexus 1179](https://www.nexusmods.com/skyrimspecialedition/mods/1179)); UESP says 1.8.1 (*excerpt*, [UESP](https://en.uesp.net/wiki/Skyrim_Mod:The_Forgotten_City)). Lexy installs 1.8.
- No dependencies and no SKSE plugin listed (*excerpt*, Nexus 1179). `ForgottenCity.esp` has 7 ITMs to clean in SSEEdit (Lexy part 1).
- On page 5 (Quest Displays) of the official patches 6.10.10 (Lexy part 10).
- Azurite needs *Forgotten City - Azurite Weathers 3 Patch* (Lexy part 2). Known incompatibility: M.H.A.R.P.I.N., not in this load order (*excerpt*, Nexus 1179).
- A 2017 port; texture sizes and Deck FPS are unverified.
