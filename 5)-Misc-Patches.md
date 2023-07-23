## Screenshot resolution patch
This library includes a patch to fix screenshots taken at higher internal resolutions.
The screenshot will now properly match the newly set internal resolution.
In-game previews will scale the image down to required size.


## Potion inventory size fix
~~Included is a patch which fixes a typo within unused part of game's code handling the upgrade of player's potion slots.
In base game, any size of the upgrade above 0 is improperly treated as level 1 upgrade. This library fixes it, so level 2 upgrade is properly treated as such. The code is never used by default, as player has no way to upgrade the potion slots (at the time of writing), however mods attempting to use it would have encountered mentioned issue.~~
Currently disabled to avoid conflicting with some mods.