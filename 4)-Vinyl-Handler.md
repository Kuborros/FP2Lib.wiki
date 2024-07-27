Classes within Vinyl package allow you to easily add new Vinyls, without lots of code. They also ensure your Vinyl will be given a valid ID within the game, and present in selected shops.

## Usage

An Vinyl can be registered by calling following method on ``FP2Lib.Vinyl.VinylHandler``
```
bool RegisterVinyl(string name,AudioClip track, VAddToShop shop)
```
name - Name shown in all the Menus, Shops, etc.

track - AudioClip of the track for the vinyl.

shop - value from enum selecting the shop you want your vinyl to appear. Valid values are:

```
        None, //Do not add it to shops (for Vinyls you want to put in stages!)
        ClassicOnly, //Only place in classic mode shop (if you want to give it during story!)
        Naomi, //Battlesphere Vinyl Venue
        Digo, //Adventure Square merchant
        Fawnstar //Paradise Prime merchant
```

Selecting any of the NPC merchants will also automatically assume you want the item to be present in classic mode shop (as they are not accessible there)

If you need to access the Vinyl after it has been registered (maybe you want the already loaded AudioClip, or maybe to edit it) you can obtain a reference to the data object storing it using:

```
VinylData GetVinylDataByName(string name)
```


To ensure your mod doesnt load without the lib (and therefore explode horribly) you can add a bepinex dependency:

```
    [BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
```

