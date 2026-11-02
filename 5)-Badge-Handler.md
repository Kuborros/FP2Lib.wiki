Classes within Badge package allow you to easily add new badges, without lots of code. They also ensure your Badge will be given a valid ID within the game and be present in selected shops.

Badges are contained to each save profile separately - that means unlike vanilla where they are global, each save profile will have it's own set of badges and ids (this is caused by mods adding massive amounts of badges, and thus having to be contained).

## Usage

An Badge can be registered by calling following method on ``FP2Lib.Badge.BadgeHandler``
```c
bool RegisterBadge(string uid, string name, string description, Sprite sprite) <- Minimal form, will assume defaults
bool RegisterBadge(string uid, string name, string description, Sprite sprite, FPBadgeType type, FPBadgeVisible visibility) <- Full
```
Return value indicates if adding it was successful.
Returns ``true`` on success.
Value of ``false`` might imply a badge with this uid was already initialised.

* ``uid`` - unique identifier for the badge. Can be really any string, but try making it unique enough to avoid duplicates.

* ``name`` - Name shown in all the Menus.

* ``description`` - Description shown in-game.

* ``sprite`` - Sprite for the unlocked state of the badge.

* ``type`` - Colour of the badge in the locked state. Supported enum values are GOLD and SILVER, defaults to SILVER.

* ``visible`` - Should the description of the badge be shown even when it's locked. Default value is ALWAYS.

_"Why enums and not booleans?"_ - the game technically fully supports ranges outside just 0 and 1, as the ``type`` field simply selects what background to pull from an array - so if that were to be extended, you might want to pass higher values. Hidden option also uses integer options, with place for expansion.

To unlock the badge, after handling the logic needed to confirm it should be unlocked, you can use:
```c
bool UnlockBadge(string uid)
bool UnlockBadge(int id)
```
Both methods function the same, however it is more convenient to use the first one - no need to manually obtain id of your badge.
The method will perform validation if the badge can be unlocked, and if so unlock it + return ``true``.
Method will return ``false`` if the badge is already unlocked, or does not exist.


If you need to access the Badge after it has been registered (for getting it's numeric id for example) you can obtain a reference to the data object storing it using:

```c
BadgeData GetBadgeDataByUid(string uid)
```

To ensure your mod doesnt load without the lib (and therefore explode horribly) you can add a bepinex dependency:

```c#
[BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
```

#### Technicalities:

Local database of ids is stored withing BadgeStore.json file in the current save profile.

This data is used to show badges even when the mod is removed, to avoid corrupting save files on mod removal. While the library will account for manual edits to the file, it is quite ill-advised to edit it by hand.