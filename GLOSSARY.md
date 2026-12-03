# Dad Gaming load order

A Skyrim load order for short play sessions on the Steam Deck, built around Legacy of the Dragonborn.

## Language

### Load order

**Load order**:
The whole set of mods, with their mod priority and plugin order.
_Avoid_: mod list, collection

**Mod priority**:
A mod's number in Amethyst. The highest number wins a file conflict.
_Avoid_: load order, position

**Plugin order**:
The order of the plugins (.esp, .esm, .esl). The later plugin wins a record conflict.
_Avoid_: load order

**Patch**:
A mod that only exists to make other mods work together. It always sits in 9 Patches.
_Avoid_: compatibility fix, addon

**Creation**:
Paid content from Bethesda, formerly called Creation Club.
_Avoid_: CC, CC content

**Test location**:
One of the fixed places where a change gets tested: a cave (Bleak Falls Barrow), Whiterun at night, the Bannered Mare, and a forest with grass.
_Avoid_: benchmark spot

**Deliberately not used**:
A rejected mod, recorded with the reason.
_Avoid_: blacklist, banned

### Layout

**Module**:
One of the nine numbered blocks of the layout. A higher module loads later and wins conflicts.

**Group**:
A numbered part of a module, such as 3.2 Bob Ross. Every mod belongs to exactly one group, and each group has a group of the same name in Amethyst.
_Avoid_: category, section, separator

**Empty by choice**:
A group that stays empty on purpose, with the reason recorded.
_Avoid_: still empty

**Open group**:
A group that has no mods yet and whose content is not decided.
_Avoid_: still empty

### Museum

**Display**:
A place in the Legacy of the Dragonborn museum that holds one specific item.
_Avoid_: showcase, slot

### Playing

**Playthrough**:
The one long-running save that starts with a new game on a frozen load order.
_Avoid_: run, save (for the game as a whole)

**Freeze**:
The moment David declares the load order ready and the playthrough starts. After it, only save-safe changes are allowed.
_Avoid_: release, lock

**Session**:
One sitting of about 1.5 hours in the playthrough.
_Avoid_: playtest (for a session)

**Test save**:
A throwaway save for checking the load order, before or after the freeze. It is never the playthrough.
_Avoid_: test run, test game

**Save-safe**:
A change to the load order that an ongoing playthrough survives without a new game.
_Avoid_: mid-game safe

**Wish list**:
The candidate mods that aren't in the load order yet, ordered first by phase (before the freeze, after the freeze, waiting for 1.7.104 support, next playthrough) and then by preference. A candidate is not a commitment.
_Avoid_: to-do list, planned mods
