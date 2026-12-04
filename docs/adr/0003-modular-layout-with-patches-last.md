# Modular layout, with all patches last

We sort mods with *The Ancient Gamer's Modular Load Order Framework for Skyrim on Xbox*: nine modules, each split into numbered groups that have the same names in Amethyst. It is a logical framework, and every mod has an obvious place in it.

We changed it in three ways for the Steam Deck. The cheat module is dropped, so module 8 starts at AI (8.1). 3.4 Audio is our own addition. Weapons, armor and clothing are merged into 6.1, and Gear & Equipment stays separate as 6.2.

Every patch goes in 9 Patches, even when its mod sits in another module. That way a patch always wins file conflicts. An NPC overhaul or its patch must load after the AI mods (otherwise NPCs get black faces), so that patch also goes in 9.

Groups set the mod priority only. Record conflicts follow the plugin order, which comes from *Plug-ins sorteren* (Sort Plugins) and doesn't follow the groups ([#16](https://github.com/breuerid/kb-skyrim/issues/16), [research](../research/amethyst-plugin-order.md)). Sort Plugins runs LOOT with its masterlist and our `userlist.yaml`. We never use *Sync*: it orders plugins by mod priority and ignores LOOT, so it would put an NPC overhaul in 5.1 before Immersive Citizens in 8.1.

- **Patches.** LOOT always loads a plugin after its masters, so a patch that has the patched mods as masters needs no rule. A patch that must win over a mod that isn't one of its masters gets a *Plugin Rules* entry that loads it after that mod.
- **NPC overhauls.** The LOOT masterlist puts Immersive Citizens in its own group after `default`, so an NPC overhaul without a rule loads before it and loses the NPC records: black faces. The userlist therefore has a group `NPC Appearance` that loads after `Immersive Citizens`. Every NPC appearance plugin and its patches go in that group (right-click, *Add to group…*). An NPC overhaul whose plugin is master-flagged can't load after Immersive Citizens; it needs a normal patch plugin in `NPC Appearance`, or it isn't used.

We don't use plugin locks: a lock pins a position, and a sort that conflicts with it fails. After every sort we deploy, because the game reads a copy of `plugins.txt` in the Proton prefix. Then we check that Immersive Citizens loads before every NPC appearance plugin.

The framework is a starting point. Moving a group or module is allowed when the load order needs it, as long as the change is added to this ADR.
