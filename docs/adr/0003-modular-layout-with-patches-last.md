# Modular layout, with all patches last

We sort mods with *The Ancient Gamer's Modular Load Order Framework for Skyrim on Xbox*: nine modules, each split into numbered groups that have the same names in Amethyst. It is a logical framework, and every mod has an obvious place in it.

We changed it in three ways for the Steam Deck. The cheat module is dropped, so module 8 starts at AI (8.1). 3.4 Audio is our own addition. Weapons, armor and clothing are merged into 6.1, and Gear & Equipment stays separate as 6.2.

Every patch goes in 9 Patches, even when its mod sits in another module. That way a patch always wins file conflicts. An NPC overhaul or its patch must load after the AI mods (otherwise NPCs get black faces), so that patch also goes in 9.

Groups set the mod priority only. Record conflicts follow the plugin order from *Plug-ins sorteren*, which doesn't have to follow the groups. How both orders stay right for patches and NPC overhauls is open in [#16](https://github.com/breuerid/kb-skyrim/issues/16).

The framework is a starting point. Moving a group or module is allowed when the load order needs it, as long as the change is added to this ADR.
