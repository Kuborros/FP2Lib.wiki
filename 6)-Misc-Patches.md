## Screenshot resolution patch
This library includes a patch to fix screenshots taken at higher internal resolutions on older versions of the game, that depended on external patches to change internal resolution. The screenshot will now properly match the newly set internal resolution.

The developers have, when adding built-in resolution scaling, stated that they wish the screenshots to remain low-res, and added code _specifically_ to make them low-res even on higher internal scale. _Respecting their wishes_, this function is disabled in FP2 1.2.6 and newer.

In-game previews will scale the image down to required size.

## Potion inventory size fix
Included is a patch which fixes a typo within unused part of game's code handling the upgrade of player's potion slots.
In base game, any size of the upgrade above 0 is improperly treated as level 1 upgrade. This library fixes it, so level 2 upgrade is properly treated as such. 
The code is never used by default, as player has no way to upgrade the potion slots (at the time of writing), however mods attempting to use it would have encountered mentioned issue.

## Missing Potion/Item fix

Some mods manually add extra potions and items into the game. Due to an oversight in game's code, removing a mod like this will cause the save menu to break, rendering it unusable. The sanitization code the game comes with runs just a tad bit too late, and is prevented from running by the menu object breaking before it's called. This fix catches the exception and cleans up the state, to then rerun the menu code - with the fixed state the game's code will finish the job of fixing missing items to proper state.
