# Skyrim load order voor Steam Deck

Immersieve wereld met goede gameplay, voor korte sessies (± 1,5 uur) op de Steam Deck.

## Tools

- Amethyst Mod Manager
- Skyrim AE **1.7.99** · SKSE **2.3.1**

> **Hoe de volgorde werkt in Amethyst:** het **hoogste prioriteitsnummer wint** bij conflicten.
> Kijk naar de nummers, niet naar boven/onder op het scherm (dat hangt af van de sortering).
> Groen plus = wint een conflict, rood min = verliest. Na elke wijziging: **Plug-ins sorteren**.

---

## Gouden regels

1. **Elke SKSE-plugin eerst checken op 1.7.99.** Staat er alleen 1.6.1170 of 1.7.104? Niet installeren of wachten.
2. **Een paar mods tegelijk** toevoegen, starten, pas dan verder. Bij een SKSE-melding staat de naam van de falende `.dll` erin.
3. **Steam-updates:** Skyrim → Eigenschappen → Updates → *Alleen updaten als ik het spel start*. Na een update eerst SKSE en Engine Fixes bijwerken.
4. **Geen ENB, Community Shaders, parallax, CPM-diepte of PBR** op de Deck. Kies 1K/2K-textures.
5. **Nieuw spel** na het toevoegen van gameplay-, AI-, quest- of NPC-mods.
6. **Testplekken:** een grot (Bleak Falls Barrow), Whiterun 's nachts, de Bannered Mare, en een bos met gras.
7. **Framelimiet Deck:** 40 FPS (30 in zware plekken zoals een museum).

---

## Lay-out

Elke mod staat in een groep, en de groepen hebben een vaste nummering. Module 1 laadt als eerste (laagste prioriteit), module 9 als laatste en wint alles. In Amethyst heten de groepen zoals in de kolom *Naam in Amethyst*.

| Module | Groep | Naam in Amethyst | Wat hoort erin |
|---|---|---|---|
| **1. Fundament** | 1.1 | Game & Engine Altering | SKSE, Address Library, Engine Fixes, USSEP/UCCP, frameworks (SPID, KID, BOS, PapyrusUtil, SkyPatcher), bugfixes, UI-basis (SkyUI, I4) |
| | 1.2 | Settings | Instel- en survivalsysteem-mods (Survival Mode Improved, Starfrost) |
| **2. Karakter & verhaal** | 2.1 | Magic | Magie-overhauls (Mysticism) |
| | 2.2 | Enchanting | Betoveren |
| | 2.3 | Perks | Perk-overhauls (Adamant) |
| | 2.4 | Quests | Questmods (Legacy of the Dragonborn) |
| **3. Wereld & sfeer** | 3.1 | Core Graphics | Basis-modellen en -textures (SMIM, Skyland Bits and Bobs) |
| | 3.2 | Bob Ross | Landschap: bergen, flora, gras, landschapstextures, wegen, water |
| | 3.3 | Weather & Lighting | Weer, licht, vuur, rook |
| | 3.4 | Audio | Geluid (eigen toevoeging) |
| **4. Locaties** | 4.1 | Places | Steden, dorpen, nieuwe locaties |
| | 4.2 | Player Homes | Spelerhuizen |
| | 4.3 | Maps | Kaarten |
| **5. Personages** | 5.1 | NPC | NPC-uiterlijk, dieren, wezens, draken |
| | 5.2 | Followers | Volgers |
| | 5.3 | Body & Beauty | Huid, haar, ogen, rassen (alleen vanilla lichaam) |
| | 5.4 | Skeleton / Ragdoll | Skelet en ragdoll |
| | 5.5 | Idles & Animations | Animaties |
| **6. Uitrusting** | 6.1 | Weapons, Armor & Clothing | Wapens, harnassen, kleding |
| | 6.2 | Gear & Equipment | Mantels, tassen, uitrusting (Winter Is Coming) |
| **7. Gameplay** | 7.1 | Gameplay Tweaks & Systems | Gevechten en systemen (Smilodon) |
| | 7.2 | Crafting | Crafting en koken (Gourmet, Crafting Categories) |
| | 7.3 | Alternate Start | Alternate Start |
| **8. AI & dialoog** | 8.1 | AI | AI-overhauls (Immersive Citizens) |
| | 8.2 | Dialogue & Conversations | Dialoogmods |
| **9. Patches** | 9 | Patches | Alle compatibiliteitspatches, altijd als laatste |

### Vuistregels

- Een patch hoort in 9, ook als hij bij een mod uit een andere module hoort. Zo wint hij altijd.
- Een NPC-overhaul (of de patch ervoor) moet na de AI-mods laden, anders krijgen NPC's zwarte gezichten. Zet die patch daarom in 9.
- Een mod zonder groep in Amethyst wijst op een vergeten stap: ken altijd een groep toe.

### Bron

De indeling volgt *The Ancient Gamer's Modular Load Order Framework for Skyrim on Xbox*, met drie aanpassingen voor de Steam Deck:

- De cheatmodule uit het origineel vervalt, dus module 8 begint bij AI (8.1).
- 3.4 Audio is een eigen toevoeging.
- Weapons, Armor en Clothing zijn samengevoegd tot één groep (6.1). Gear & Equipment blijft apart (6.2).

---

## 1.1 Game & Engine Altering

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Skyrim Script Extender (SKSE64) Steam | 2.3.1 | |
| Address Library All in One | v13 (t/m 1.7.104.0) | Offsets-bestanden niet nodig |
| Engine Fixes beta for Skyrim AE 1.7.99 | 7.0.21 | Preloader (deel 2) is voor 1.7.99 **niet** nodig → `[Root_Folder]` blijft leeg |
| Unofficial Skyrim Special Edition Patch | 4.3.9c | |
| Unofficial Creation Club Content Patch | 8.5 | Na USSEP |
| Spell Perk Item Distributor (SPID) | 7.3.3 | Framework |
| Keyword Item Distributor (KID) | 4.1.0 | Framework |
| Base Object Swapper | 3.5.0 | Framework |
| PapyrusUtil AE SE | 4.8 | Framework |
| SkyPatcher | 8.0.1 | Framework |
| Bug Fixes SSE | 10 (voor 1.7.99.0 en later) | |
| powerofthree's Tweaks | 1.18.0 | Standaard-ini |
| SkyUI | 6.11 | Nodig voor MCM-menu's, Crafting Categories en I4. Bij handelaars met de controller: **Switch Tab** instellen via MCM > SkyUI > Controls |
| Inventory Interface Information Injector (I4) | 1.1.1 | UI; vereist SkyUI |

## 1.2 Settings

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Survival Mode Improved SKSE | 1.7.0 | Op de Creation *Survival Mode*; mild afstellen in het menu |
| Starfrost – A Survival Overhaul | 2.0.0 | Simonrim-survivaloverhaul voor de Creation *Survival Mode*, naast Survival Mode Improved |

---

## 2.1 Magic

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Mysticism – A Magic Overhaul | 2.5.0 | Main + **Survival Spells Addon**. Geen Jump Spells, geen Ordinator-patch. Slower Spell Unlocks = smaak |

## 2.2 Enchanting

_(nog leeg)_

## 2.3 Perks

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Adamant – A Perk Overhaul | 6.0.4 | Main + **Crossbow Addon**, **Smithing Addon**, **Simonrim Attack Speed Fix**, **Saints and Seducers Smithing Fix**. **Geen** Blade & Blunt Integration, **geen** Scrambled Bugs Settings. Melding over Scrambled Bugs: *Negeren* |

## 2.4 Quests

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Legacy of the Dragonborn | 6.11.0 | Nieuw spel vereist. FPS in het museum testen |

---

## 3.1 Core Graphics

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| SMIM SE | 2-08 | **Lite (Same as XBox One Lite)**. Geen Farming CC-patch tenzij je die Creation hebt |
| Skyland Bits and Bobs – Performance | 1.91 | |

## 3.2 Bob Ross

Landschap. Volgorde van laag naar hoog (hoogste wint):

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Majestic Mountains Darkside | 4.02 | **AE version**, Moss Rocks **ESL**, **geen** Effect Meshes, Sun Direction **North** |
| Skyrim Flora Overhaul | 2.74a | Bij FPS-problemen: `iMinGrassSize` hoger (60–80) in `skyrim flora overhaul.ini`. Geen tweede grasmod |
| Landscape Fixes For Grass Mods | 5.9 | |
| Skyland AIO 1k | 4.32 | Blended Roads **Yes** + SMIM-patch **Yes**, Snowy **Stone** Roads, Dirt Roads **No**, Mountains **Majestic Mountain Dark**, alle steden aan behalve Windhelm Donor Wall, Towns **Grey**, forts/ruïnes/boten/tenten/ramen **Yes**, alle mod-addons **uit**, road signs + lanterns **Yes**, waterkleur **geen**, Night Skies **None** (Azurite heeft eigen sterren). **Geen** Complex Parallax |
| YXZ Diversity Blended Roads Redone | v1.0 | **CPM – 1K** (geen PBR). Main roads **Default**, Reach roads **Moss Stone**. Na Skyland. Glimmen de wegen raar → uitzetten |
| Water for ENB | 2.21 | Style **Nordic Blue** (geen Shades of Skyrim), **2K**, LOD **Default**, watervallen **Transparent / 2K / No Parallax**, extra opties uit. **Moet winnen** (hoogste in deze groep) |

## 3.3 Weather & Lighting

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Azurite Weathers III | 3.35 | Gewone versie (niet *Enhanced/CS*). Helderheid interieurs/nachten in-game via de Azurite-power |
| Relighting Skyrim SE | 3.1 | Alleen hoofdbestand (Window Shadows-versie bewust overgeslagen voor FPS) |
| Cathedral – Luminosity | 4.2 | Alleen **Cathedral – Luminosity v4.2** |
| Smoking Torches and Candles | 1.76 | **Subtle**, **Optimized**, **ESPFE** |
| Embers XD 1K | 3.3.0 | Flames **Embers HD**, Particle Lights **None**, **Standard (Master + ESP)**, add-ons Fire Magick/Forges/Torches/Lava **aan**, Less Flying Embers, Minimize Light Leaks, Reduced Fake Glow, Solitude Braziers, Subtle Smoke. Patches: **Smoking Torches And Candles**, **Survival Mode Improved** (+ Survival Mode). Na STAC |

## 3.4 Audio

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Audio Overhaul for Skyrim | **3.4.4 (Non-SKSE)** | 4.1.3 vereist Sound Record Distributor, die faalde op 1.7.99. Melding over SRD: *Negeren*. Geen addon-patches |
| Immersive Sounds Compendium | 3.0 | Weapon Impact **Less Intense + Instant Impacts**, Unarmed default, Draw/Sheathe **Smooth Equip**, Bow **Realistic – No Twang**, Pull default, Arrow Impact **Less Intense**, Smooth Weapon Swings + Silent Arrow Loop **aan**, geen Extra Gory Killmoves, Demonic Draugr/Well-Mannered Wolves/Sensible Storm Atronachs **aan**, Nirnroot **Vanilla**, Silent Weapon Enchants + Silent Left Hand **aan**, Dungeon Ambiance **uit** |
| Audio Overhaul – Immersive Sounds Integration | 1.1.0 | Gemaakt voor AOS 4.x; klinkt iets raar → uitzetten |

---

## 4.1 Places

_(nog leeg)_

## 4.2 Player Homes

_(nog leeg)_

## 4.3 Maps

_(nog leeg)_

---

## 5.1 NPC

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Bellyaches Animal and Creature Pack SSE | 1.2 | **Default Replacement** |
| BellyAches HD Dragon Replacer | 1.4 | Niet het 8K/4K-pakket |

## 5.2 Followers

_(nog leeg)_

## 5.3 Body & Beauty

Alleen textures voor het **vanilla lichaam** (geen CBBE/3BA/BodySlide/HDT).

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Superior Lore-Friendly Hair | N/A | **Rough**, **Performance (1K)** |
| The Eyes of Beauty SSE | 1.2.1 | Optie die de vanilla-ogen vervangt |
| Argonian Retexture SE | 1.0 | Nu 4K → **liever 1K/2K** |
| CoverKhajiits | 1.3 | **2K** |
| Simply Skin – Female | 2.3 | |
| Simply Skin – Male | 2.1 | |

## 5.4 Skeleton / Ragdoll

_(nog leeg)_

## 5.5 Idles & Animations

_(nog leeg)_

---

## 6.1 Weapons, Armor & Clothing

Volgorde van laag naar hoog:

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Cathedral Armory | 3.21 | Inclusief CC-content waar mogelijk |
| Sleeves of Skyrim | 1.1 | Mouwen voor winterrealisme |
| Unique Armors and Weapons Retexture SE (Xavbio) | 1.4.0 | **Half Res**, alle vanilla + **Install Everything** CC, Savior's Hide **Black** + **Pants and Sleeves – Cubemaps**, geen Open Helmets-patch, geen mod-addons |
| Realistic Armor Overhaul | 5.3.3 (2K) | Stormcloaks/Imperials realistischer |
| Rustic Clothing SE | 3.0 (2K-1K) | **Laatste** in de groep, zodat kleding van Rustic wint |

## 6.2 Gear & Equipment

_(nog leeg)_ Gepland: Winter Is Coming (zie de wensenlijst).

---

## 7.1 Gameplay Tweaks & Systems

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Smilodon – Combat of Skyrim | 2.00SSE | Casual, dicht bij vanilla. Niet samen met Blade & Blunt/Wildcat |

## 7.2 Crafting

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Gourmet – A Cooking Overhaul | 1.2.0 | Koken |
| Crafting Categories for SkyUI | 1.2.0 | Categorieën in de craftingmenu's; vereist SkyUI |

## 7.3 Alternate Start

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Alternate Start – Live Another Life | 4.2.6a | Nieuw spel vereist |

---

## 8.1 AI

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Immersive Citizens – AI Overhaul AE | 0.4.0.2 | Een NPC-overhaul (of patch) moet hierna laden, anders zwarte gezichten |

## 8.2 Dialogue & Conversations

_(nog leeg)_

---

## 9 Patches

| Mod | Versie | Keuzes / opmerkingen |
|---|---|---|
| Deck Name Fix | 0.3.2 | Lost het naamveld bij karaktercreatie op |
| Static Mesh Improvement Mod Patch (Relighting Skyrim) | 3.0 | Wint van SMIM |
| Cathedral Armory Patch (Sleeves of Skyrim) | 1 | Wint van Cathedral Armory en Sleeves |
| Legacy of the Dragonborn Patches (Official) | 6.10.10 | Officiële patches voor Legacy |

---

## Bewust niet gebruikt

| Mod | Reden |
|---|---|
| Sound Record Distributor / AOS 4.x | Faalde bij laden op 1.7.99. Opnieuw proberen na een update |
| Crash Logger | Niet compatibel met 1.7.99 |
| Scrambled Bugs | Nog geen 1.7.99-versie. Later toevoegen (dan Adamant opnieuw met *Scrambled Bugs Settings*) |
| Blade & Blunt | Te veel SKSE-vereisten die niet allemaal 1.7.99 ondersteunen |
| Lux, ELFX, RLO | Lux is voor ENB, ELFX niet meer onderhouden, RLO botst met Azurite |
| Window Shadows (RT) | FPS; flikkert met de volledige Relighting |
| ENB, Community Shaders, parallax, PBR | Te zwaar voor de Deck |
| DynDOLOD | Te zwaar en complex |
| Skyrim Souls | Menu's moeten kunnen pauzeren (kinderen 🙂) |
| Fluffworks, 4K/8K-pakketten | FPS |
| WSCO / WICO | Verouderd, UNP, veel patches |
| High Poly Head-NPC-overhauls (Bijin, Pandorable, HPNPC) | Zwaar, extra vereisten |
| Book of Silence | Dekt de CC-content niet |

---

## Wensenlijst (volgorde)

1. **Winter Is Coming – Cloaks** (6.2) + *Detailed NPCs – Winter is Coming for NPCs (SPID)*. Check een Survival Mode-patch voor warmte
2. **Wheeler** en **Quick Light** (controller-gemak)
3. **Wait Your Turn**, **Wet and Cold** (of SPID-alternatief)
4. Lichte animaties: **Animated Eating**, **Immersive Animated Looting**
5. NPC-uiterlijk als laatste: Jarls-overhaul, **Modpocalypse NPCs v1** of **Northbourne**, later **RS Children**
6. Could-haves: Player Spell Lighting, TB's Improved Dust Particles (512), Awesome Artifacts, Cutting Room Floor
7. Zodra 1.7.99 ondersteund: Crash Logger, Scrambled Bugs, SRD + AOS 4.1.3

---

## Aandachtspunten

Nog niet opgelost, alleen genoteerd:

1. **Survival Mode Improved** verliest conflicten (rood min in Amethyst), waarschijnlijk van Starfrost. Nagaan of beide mods samen bedoeld zijn.
2. **Realistic Armor Overhaul 2K** (5.3.3) toont een gele waarschuwing in Amethyst. De melding nog nalezen.
3. **Argonian Retexture** is nog 4K; advies is 1K of 2K.
