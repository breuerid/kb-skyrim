# How Amethyst Mod Manager orders plugins

Research note. Accessed 2026-12-04. Load order context: Skyrim AE 1.7.104 on SteamOS (Steam Deck), managed with Amethyst Mod Manager. Groups (separators) in Amethyst set the mod priority, which decides file conflicts. The plugin order, set with the *Plug-ins sorteren* (Sort Plugins) button, decides record conflicts. Every patch sits in group 9 Patches ([ADR-0003](../adr/0003-modular-layout-with-patches-last.md)), and NPC overhauls must win both file and record conflicts over Immersive Citizens - AI Overhaul (group 8.1), otherwise NPCs get black faces. This note answers the four questions in [#16](https://github.com/breuerid/kb-skyrim/issues/16).

## How the sources were read

There is one Amethyst Mod Manager: [ChrisDKN/Amethyst-Mod-Manager](https://github.com/ChrisDKN/Amethyst-Mod-Manager) on GitHub, GPL-3.0, described as "A Linux native mod manager for a variety of games". The latest release is [v2.6.4](https://github.com/ChrisDKN/Amethyst-Mod-Manager/releases/tag/v2.6.4) of 2026-11-18. A GitHub search for the name also returns forks, packaging repos (Nix, AppImage) and resource repos for the same program, and an unofficial macOS port; none of them is a separate mod manager. The [wiki FAQ](https://github.com/ChrisDKN/Amethyst-Mod-Manager/wiki/1.-FAQ) says it is developed on the Steam Deck.

Sources read in full:

- **Amethyst source at tag v2.6.4** (commit `6c5d068`), cloned from GitHub. Links below point to that tag. Code is the main evidence; the README, the [Changelog](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/Changelog.txt) and the [wiki](https://github.com/ChrisDKN/Amethyst-Mod-Manager/wiki) say little about plugin sorting.
- **The LOOT masterlist for Skyrim SE**, branch `v0.29` (the branch for libloot 0.29.x, which Amethyst bundles), at commit [`8374f45`](https://github.com/loot/skyrimse/blob/8374f45853188f9fcb2e45c5059ac93386ec5466/masterlist.yaml) of 2026-11-13.
- **LOOT documentation**: [sorting](https://loot.readthedocs.io/en/latest/app/sorting.html), [groups editor](https://loot.readthedocs.io/en/latest/app/usage/groups_editor.html), [plugin editor](https://loot.readthedocs.io/en/latest/app/usage/plugin_editor.html) and the [plugin metadata syntax](https://loot-api.readthedocs.io/en/latest/metadata/data_structures/plugin.html).
- **libloot 0.29.6 source** ([loot/libloot](https://github.com/loot/libloot/tree/0.29.6)), only to settle how userlist and masterlist metadata merge, which the docs leave open.

Not checked: the Nexus page of Immersive Citizens and the NPC overhauls named in the README. The exact plugin file names and master flags of those mods are therefore unverified. No Dutch translation ships with Amethyst ([translations folder](https://github.com/ChrisDKN/Amethyst-Mod-Manager/tree/v2.6.4/src/translations) holds English only), so where the Dutch label *Plug-ins sorteren* comes from is unverified. The button behind it is *Sort Plugins*.

## Summary

- **Sort Plugins is LOOT.** Amethyst bundles libloot and sorts with the LOOT masterlist, the LOOT prelude and a LOOT `userlist.yaml`. It does not use the mod priority or its own rules for this button. A separate *Sync* button does the opposite: it orders plugins by mod priority and ignores LOOT.
- **Patches end up after the mods they patch**, because LOOT treats a plugin's masters as a hard rule. Putting a patch in group 9 has no effect on the plugin order. A patch that must beat a mod it does not list as a master is not covered.
- **NPC overhauls end up before Immersive Citizens.** The masterlist puts `Immersive Citizens - AI Overhaul.esp` in its own LOOT group *Immersive Citizens*, which loads after *default* and *Low Priority Overrides*. An NPC overhaul plugin without masterlist metadata sits in *default* and so loads before Immersive Citizens. The masterlist has no NPC overhaul group and no rule that puts Northbourne, Modpocalypse or a Jarls overhaul after Immersive Citizens. This is the order that gives black faces.
- **Fixed rules go in the userlist.** Amethyst has *Groups* and *Plugin Rules* buttons and a right-click *Add to group…*. They write `userlist.yaml` in the profile folder, which LOOT reads on every sort. A sort overwrites manual drag-and-drop changes, except where no LOOT rule decides. A per-plugin lock exists, but it pins an index, and the sort fails when the lock conflicts with a LOOT rule.
- **Storage:** the order lives in `plugins.txt` and `loadorder.txt` in the Amethyst profile folder. On deploy Amethyst writes a copy of `plugins.txt` into the Proton prefix (`.../compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim Special Edition/plugins.txt`). After a sort you must deploy again (or have *Auto deploy* on) before you start the game from Gaming Mode.

Practical recommendation:

- **(a) Patches.** Always use *Sort Plugins*, never *Sync*. No extra rule is needed for a patch that has the patched mods as masters. When a patch must win over a mod that is not one of its masters, add a *Plugin Rules* entry "patch after that mod". After sorting, check in the plugins panel that each patch in group 9 sits below the plugins it patches.
- **(b) NPC overhauls vs Immersive Citizens.** In *Groups*, create a group, for example `NPC Appearance`, with the rule "NPC Appearance after Immersive Citizens". Put every NPC appearance plugin and its patches in that group (right-click, *Add to group…*), then sort. Keep the NPC overhaul mods above Immersive Citizens in mod priority as well, so their facegen files win. If an NPC overhaul plugin is master-flagged (.esm, or an ESM-flagged .esp/.esl), no rule can move it after Immersive Citizens. It then needs a normal plugin (a patch) that carries its NPC records and loads in `NPC Appearance`. Do not use locks for this.

## 1. What Sort Plugins does

| Claim | Source |
|---|---|
| The README lists "Loot support - Libloot is built into the application and optimised for fast plugin sorting" | [README.md L27](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/README.md?plain=1#L27) |
| The plugins panel footer has the buttons *Sort Plugins*, *Refresh Plugins*, *Sync*, *Groups*, *Plugin Rules* and *LOOT* | [panel_controls.py L23-L30](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/panel_controls.py#L23-L30) |
| *Sort Plugins* runs LOOT ("Run isolated LOOT work"). Without libloot it shows "LOOT library not available - cannot sort." and does nothing | [app.py L21920-L21935](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L21920-L21935) |
| For Skyrim SE/AE the LOOT game type is `SkyrimSE` and the masterlist repo is `loot/skyrimse` | [skyrim_se.py L80-L86](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Games/Bethesda/skyrim_se.py#L80-L86) |
| The sorter fetches the masterlist and the LOOT prelude from the branch that matches the bundled libloot, and re-downloads them when the copy is older than 24 hours | [loot_sorter.py L71-L130](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/LOOT/loot_sorter.py#L71-L130), [Changelog L1054](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/Changelog.txt#L1054) |
| It passes a `userlist.yaml` from the profile folder, or else a global one from `~/.config/AmethystModManager/LOOT/<game>/` | [app.py L21955-L21967](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L21955-L21967), [Changelog L1050](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/Changelog.txt#L1050) |
| The order itself is `game.sort_plugins(...)`, the libloot call. Amethyst then only re-applies locked positions and the engine's fixed block of base-game masters | [loot_sorter.py L1077-L1131](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/LOOT/loot_sorter.py#L1077-L1131), [app.py L22096-L22121](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L22096-L22121) |
| *Refresh Plugins* runs LOOT for messages, dirty flags and Bash tags without changing the order | [app.py L21811-L21815](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L21811-L21815) |
| *Sync* has the tooltip "Match plugin load order to modlist priority". It sorts plugins by ascending mod priority, then by file name (names with "patch", "fix", "add-on" and similar go later within one mod), and keeps masters first. It does not read LOOT metadata | [panel_controls.py L54-L56](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/panel_controls.py#L54-L56), [app.py L21817-L21918](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L21817-L21918), [state.py L1681-L1711](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/plugins/state.py#L1681-L1711) |

*Sync* would put NPC overhauls (5.1) before Immersive Citizens (8.1), because it follows our group numbering. It also ignores LOOT's master and load-after rules beyond the master block. The next *Sort Plugins* replaces its result. Using both buttons on one profile gives two different orders.

## 2. Does the LOOT order fit patches and NPC overhauls?

### How LOOT orders plugins

From the [LOOT sorting page](https://loot.readthedocs.io/en/latest/app/sorting.html):

- Master-flagged plugins are sorted in their own graph, ahead of all other plugins.
- Hard rules come first: a plugin's masters, its requirements and its "load after" metadata. "If the plugin has any masters, edges are added going from each of them to the plugin."
- Group rules come next and are soft: "If applying a group rule would cause a cycle, LOOT ignores it." All plugins in a group load after all plugins in the groups it loads after, recursively. A plugin without a group is in `default`.
- Overlap rules come after group rules: of two plugins that edit the same records, the one that overrides fewer records loads after the other.
- Ties keep the current load order: "If both plugins have positions in the current load order, the function preserves their existing relative order."

So a patch that lists the patched mods as masters always loads after them. That is the common case for compatibility patches and for the official Legacy of the Dragonborn patches. Whether every patch in our group 9 lists its target as a master is unverified per patch.

### Groups in the Skyrim SE masterlist

The [masterlist groups](https://github.com/loot/skyrimse/blob/8374f45853188f9fcb2e45c5059ac93386ec5466/masterlist.yaml#L749-L923) run, in short: Main Plugins, Creation Club, Unofficial Patches, … Early Loaders, New Content, Underrides, **default**, Low Priority Overrides, **Immersive Citizens**, Palaces Castles Enhanced, Races & Classes, … Core Mods, Alternate Start, … High Priority Overrides, Late Loaders, … Conflict Resolution Patches (Late), Paper Maps, Dynamic Patches, Late Fixes & Changes, Dynamic LOD.

- Group *Immersive Citizens* loads after *Low Priority Overrides*, which loads after *default* ([L785-L790](https://github.com/loot/skyrimse/blob/8374f45853188f9fcb2e45c5059ac93386ec5466/masterlist.yaml#L785-L790)).
- Only `Immersive Citizens - AI Overhaul.esp` is in that group ([L15179-L15180](https://github.com/loot/skyrimse/blob/8374f45853188f9fcb2e45c5059ac93386ec5466/masterlist.yaml#L15179-L15180)). Its entry also lists incompatibilities (Breezehome and Arcadia's Cauldron plugins), compatibility warnings (Dawnstar, Better Cities, Dawn of Skyrim and others) and the Bash tag `Actors.AIPackages`.
- About 30 plugins have `after: Immersive Citizens - AI Overhaul.esp`, among them Sofia's IC patch, CFTO, ETaC, Arthmoor's town mods, Convenient Horses and Landscape For Grass Mods' IC patch. None of them is an NPC appearance overhaul.
- The masterlist has no group for NPC overhauls. Northbourne, Modpocalypse and Jarls overhauls have no group and no rule relative to Immersive Citizens. `RSkyrimChildren.esm` is in group *Fixes*, and as an .esm it loads among the masters anyway.
- *Late Loaders* holds two plugins (`VRWaterColor.esp`, `TESL-LS-VanillaLSRemover.esp`). *Dynamic Patches* holds generated patches (Bashed Patch, Smashed Patch, zPatch and similar). *Late Fixes & Changes* holds Synthesis.esp and ParallaxGen. They are not meant for NPC overhauls.

Result: after *Sort Plugins*, a plain NPC overhaul plugin (in *default*) loads before Immersive Citizens, and Immersive Citizens wins every NPC record both touch. With the NPC overhaul's facegen winning the file conflict, record and facegen no longer match. The only NPC overhaul plugins that come after Immersive Citizens are those with Immersive Citizens as a master, such as a dedicated IC patch. LOOT's docs and masterlist give no general NPC overhaul guidance (no group, no general message found).

## 3. Setting a fixed plugin rule in Amethyst

| Tool | What it writes | Survives Sort Plugins? | Source |
|---|---|---|---|
| *Groups* button | Groups and "group A after group B" rules in `<profile>/userlist.yaml`. `default` cannot be removed | Yes, LOOT reads it | [groups.py L1-L16](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/groups.py#L1-L16) |
| Right-click *Add to group…* / *Add selected to group…* | The plugin's `group:` in `userlist.yaml`. The list offers `default` and the groups in the userlist, not the masterlist groups | Yes | [menu.py L202-L227](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/menu.py#L202-L227), [userlist_bars.py L193-L215](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/userlist_bars.py#L193-L215) |
| *Plugin Rules* button / right-click *Add to userlist…* | Per-plugin "before" or "after" rules in `userlist.yaml`. Amethyst turns "before" into "after" on the other plugin before LOOT reads it, because LOOT metadata has no "before" | Yes | [rules.py L1-L15](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/rules.py#L1-L15), [userlist.py L116-L138](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/plugins/userlist.py#L116-L138) |
| Lock column (padlock icon per plugin) | `plugin_locks` in `profile_state.json` | Yes, but see below | [view.py L477-L480](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/view.py#L477-L480), [model.py L235-L243](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/plugins/model.py#L235-L243) |
| Drag-and-drop in the plugins panel, or editing `plugins.txt` / `loadorder.txt` | The order in those files | Only where no LOOT rule decides (tie-break on current order) | [LOOT sorting](https://loot.readthedocs.io/en/latest/app/sorting.html) |

How the userlist and masterlist combine, from libloot 0.29.6: for a plugin, the userlist entry is the base and the masterlist entry is merged into it. A group in the userlist wins, because the masterlist group is only used "if A has no value set"; "after" lists are merged ([database/mod.rs L265-L280](https://github.com/loot/libloot/blob/0.29.6/src/database/mod.rs#L265-L280), [plugin_metadata.rs L180-L200](https://github.com/loot/libloot/blob/0.29.6/src/metadata/plugin_metadata.rs#L180-L200), [metadata syntax](https://loot-api.readthedocs.io/en/latest/metadata/data_structures/plugin.html)). A userlist group with the same name as a masterlist group extends it with extra "after" rules ([database/mod.rs L360-L385](https://github.com/loot/libloot/blob/0.29.6/src/database/mod.rs#L360-L385)). So a userlist group can load after the masterlist group *Immersive Citizens* by naming it. The [groups editor page](https://loot.readthedocs.io/en/latest/app/usage/groups_editor.html) warns that LOOT breaks a cycle "by ignoring a plugin's group membership", so group rules that clash with masters can be dropped silently.

Locks: Amethyst keeps each locked plugin at its index, fills the other positions with LOOT's order, and sorts the result again. If that check differs, it stops with "Locked plugin positions conflict with LOOT's sorting rules" and saves nothing ([loot_sorter.py L1109-L1130](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/LOOT/loot_sorter.py#L1109-L1130), [state.py L1657-L1667](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/plugins/state.py#L1657-L1667)). A lock is an absolute position. Adding or removing a plugin above it shifts what that position means, and it cannot override LOOT. Userlist rules are relative and LOOT applies them.

Does sorting overwrite manual changes? Yes. *Sort Plugins* writes LOOT's order to `plugins.txt` and `loadorder.txt` ([app.py L22122-L22131](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L22122-L22131)). Manual moves stay only where LOOT has no rule between the plugins. *Sync* also overwrites, and refuses when it would move a locked plugin ([app.py L21866-L21874](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L21866-L21874)). Collection installs write their own `userlist.yaml` ([Changelog L987](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/Changelog.txt#L987)); that does not apply to this hand-built list.

Example userlist for recommendation (b). The plugin names are placeholders until checked in the plugins panel:

```yaml
groups:
  - name: NPC Appearance
    after: [ Immersive Citizens ]
plugins:
  - name: 'Northbourne NPCs of Whiterun.esp'
    group: NPC Appearance
```

## 4. Where the order is stored, and the Deck

- **Profile files.** `save_plugins` writes `plugins.txt` (mod plugins with `*` for enabled, base game and Creation Club plugins left out) and `loadorder.txt` (full order, base game included) to `<profile root>/profiles/<profile>/` ([state.py L238-L241](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/plugins/state.py#L238-L241), [state.py L1713-L1744](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/plugins/state.py#L1713-L1744)). The profile root is the game's staging folder; new installs default to `~/Games/Amethyst/...`, older installs to `~/.config/AmethystModManager/Profiles/<game>/` ([config_paths.py L104-L138](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/config_paths.py#L104-L138)). The exact folder on our Deck is unverified. `userlist.yaml` and `profile_state.json` (locks) sit in the same profile folder.
- **Proton prefix.** On deploy, step 4 writes a real copy (not a symlink since v2.0.0) of the profile's `plugins.txt` to `<prefix>/drive_c/users/steamuser/AppData/Local/Skyrim Special Edition/plugins.txt`, and to the GOG folder if that exists ([bethesda_base.py L476-L518](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Games/Bethesda/bethesda_base.py#L476-L518), [bethesda_base.py L1381-L1382](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Games/Bethesda/bethesda_base.py#L1381-L1382), [skyrim_se.py L440](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Games/Bethesda/skyrim_se.py#L440), [Changelog L557](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/Changelog.txt#L557)). For Steam the prefix is the one for app 489830 ([skyrim_se.py L58](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Games/Bethesda/skyrim_se.py#L58)), normally `steamapps/compatdata/489830/pfx`.
- **Deck caveat 1: deploy after sorting.** Because the prefix holds a copy, a sort only reaches the game after the next deploy. With *Auto deploy (on enable/disable/reorder)* switched on, the conflict rebuild after a sort triggers a deploy ([app.py L23136-L23160](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/gui_qt/app.py#L23136-L23160)). Otherwise press Deploy. The [wiki](https://github.com/ChrisDKN/Amethyst-Mod-Manager/wiki/5.-Deploy-and-Restore) says to deploy again after any change and to launch from Steam in Gaming Mode after deploying.
- **Deck caveat 2: edit the profile copy, not the prefix copy.** A hand edit of the prefix `plugins.txt` is replaced on the next deploy. Edit the order in Amethyst or in the profile files.
- **Deck caveat 3: Flatpak paths.** With the Flatpak build, the config folder (global userlist, masterlist cache) moves under `~/.var/app` ([config_paths.py L104-L130](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/src/Utils/config_paths.py#L104-L130)). Which build is installed on the Deck is unverified.
- Sorting can also run headless (`plugins.sort.start`, `plugins.userlist.edit`), for example from the CLI mode in Gaming Mode ([headless.md L966-L967](https://github.com/ChrisDKN/Amethyst-Mod-Manager/blob/v2.6.4/docs/headless.md#L966-L967)).

## Open points

1. Check the plugin file name of Immersive Citizens - AI Overhaul AE 0.4.0.2 in the plugins panel. The masterlist group applies to `Immersive Citizens - AI Overhaul.esp` only; another name would drop it into `default`.
2. Check the plugin names and master flags (ESM, ESL, ESM-flagged ESL) of the planned NPC overhauls: a Jarls overhaul, Modpocalypse NPCs v1 or Northbourne, RS Children. A master-flagged NPC plugin always loads before Immersive Citizens, whatever the userlist says.
3. Whether each NPC overhaul edits the same NPC records as Immersive Citizens, and whether an Immersive Citizens patch exists for it. Check in SSEEdit after sorting; a black face in game is the last check.
4. Whether every plugin in group 9 lists the mods it patches as masters. A patch without that link needs a *Plugin Rules* entry.
5. The Dutch label *Plug-ins sorteren* is not in Amethyst's repo. Confirm that the button used is *Sort Plugins* (LOOT) and not *Sync*.
6. The exact profile folder and prefix path on our Deck, and whether *Auto deploy* is on.
7. The masterlist changes daily. Line numbers and group positions above are for commit `8374f45`.
