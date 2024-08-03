Classes within Vinyl package allow you to easily add new Vinyls, without lots of code. They also ensure your Vinyl will be given a valid ID within the game, and present in selected shops.

## Usage 

An Vinyl can be registered by calling following method on ``FP2Lib.Vinyl.VinylHandler``
```c
bool RegisterVinyl(string uid,string name,AudioClip track) <- Minimal form, will assume defaults
bool RegisterVinyl(string uid,string name,AudioClip track, VAddToShop shop, int starCards, int crystalsPrice) <- Full
```
Return value indicates if adding it was successful.
Returns ``true`` on success.
Value of ``false`` might imply a vinyl with this uid was already initialised.

* ``uid`` - unique identifier for the vinyl. Can be really any string, but try making it unique enough to avoid duplicates.

* ``name`` - Name shown in all the Menus, Shops, etc.

* ``track`` - AudioClip of the track for the vinyl.

* ``shop`` - value from enum selecting the shop you want your vinyl to appear. Valid values are provided below. If not provided, it will default to ``Naomi``.

```c
        None, //Do not add it to shops (for Vinyls you want to put in stages!)
        ClassicOnly, //Only place in classic mode shop (if you want to give it during story!)
        Naomi, //Battlesphere Vinyl Venue
        Digo, //Adventure Square merchant
        Fawnstar //Paradise Prime merchant
        All //All of the above NPC
```

* ``starCards`` - How many stages player has to complete to unlock the vinyl in respective shop. Has no effect when shops are disabled. Default value is ``0``, meaning always available.

* ``crystalsPrice`` - How many crystals will the vinyl cost in selected shops. The default value is ``300`` which is the price for vinyls in the base game.


_Selecting any of the NPC merchants will also automatically assume you want the item to be present in classic mode shop (as they are not accessible there)._

If you need to access the Vinyl after it has been registered (maybe you want the already loaded AudioClip, or maybe to edit it) you can obtain a reference to the data object storing it using:

```c
VinylData GetVinylDataByUid(string uid)
```
Be aware that if you request a vinyl which does not exist, this method will return ``Null``.

To ensure your mod doesnt load without the lib (and therefore explode horribly) you can add a bepinex dependency:

```c#
[BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
```

#### Technicalities:

Local database of ids is stored withing VinylStore.json file in the Bepinex config dir.

This data is used to show vinyls even when the mod is removed, to avoid corrupting save files on mod removal. While the library will account for manual edits to the file, it is very ill-advised to edit it by hand.