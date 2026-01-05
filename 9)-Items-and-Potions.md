# Items and Potions

**WIP (Feature in works for v0.5)**

These two are a special case - each in-game potion is also an item, for the purposes of inventory and unlocks.
In fact, every potion will function perfectly well when forced into the item slot due to some leftover code from before potion bar was a thing.


Because of that, both are treated as one kind of an item in FP2Lib - if you are adding a potion, you would have to define every item-related field anyway. A potion really is just an item with extra steps.

Still, ``ItemHandler`` is here to make adding both of them easier.

## Usage 

An Item (or Potion) can be registered by calling following method on ``FP2Lib.Item.ItemHandler``

If you wish to register an item, you might call:
```c
RegisterItem(string uid, string name, Sprite inventorySprite, string description, IAddToShop shop, int starCards, int goldGemsPrice, float gemsBonus)
```
Registering a potion can be done with:
```c
RegisterPotion(string uid, string name, Sprite inventorySprite, Sprite spriteBottleBottom, Sprite spriteBottleMid, Sprite spriteBottleTop,
            string description, string effectDescription, PAddToShop shop, int starCards, int goldGemsPrice, float effectPercent)

```
Due to the amount of the parameters, you might wish to pre-make the ItemData object yourself, and register it with:
```c
RegisterItemDirect(ItemData item)
```
This method works for **both** items and potions.

Return values indicate if the process was successful.
Returns ``true`` on success.
Value of ``false`` might imply an item with this uid was already initialised.



_Selecting any of the NPC merchants will also automatically assume you want the item to be present in classic mode shop (as they are not accessible there)._

If you need to access the Item after it has been registered (maybe you want the already loaded Sprites, or maybe to edit it for your custom character) you can obtain a reference to the data object storing it using:

```c
ItemData GetItemDataByUid(string uid)
```
Be aware that if you request a vinyl which does not exist, this method will return ``Null``.

Because of internal workings of FP2, each Potion has 2 distinct ID numbers - one belonging to it's item part (used in player inventory, loading sprites) as well as it's own potion ID (used for the potion bar and some other parts of the code). Items which are *not* potions, have potion ID of ``-1``.

You can locate items and potions by both their IDs using:
```c
ItemData GetItemDataByRuntimeItemID(int id)
ItemData GetItemDataByRuntimePotionID(int id)
```

To ensure your mod doesnt load without the lib (and therefore explode horribly) you can add a bepinex dependency:

```c#
[BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
```