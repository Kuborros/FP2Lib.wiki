Classes within Stage package allow you to add new Stages, without lots of code.

Adding the stage here will generate it a numerical id used by numerous parts of the game, as well as allow for easy linking in custom world maps - as shown in the world map documentation. *This linking also functions in non-modded world maps.* Linked stages will display their Vinyl and Item collectible status properly as well.

Registered stages will also show properly in the Results tab of the pause menu, set up a valid par time, and reserve a slot in the save file for the best stage time. 

List of registered stages is available for reading by another mods allowing for easy creation of level select, or cross-mod interactions.
Example of such mod is [Custom Stage Select](https://github.com/Kuborros/CustomStageSelect) which will show all the custom stages in it's menu (if they elect to be shown in such).

## Usage

A custom stage can be registered by calling following methods on ``FP2Lib.Stage.RegisterStage()``:
```c#
/// Returns true on successful run.
bool RegisterStage(CustomStage stage)
```
This method expects already prepared ``CustomStage`` object, unlike the simpler Registerx functions of the library.

The ``CustomStage`` object requires following fields to be filled:

```c#
    /// Unique Identifier string for the stage.
    public string uid;

    /// Name of the stage.
    public string name;

    /// Description of the stage. Not shown in vanila game UI (it used to be during the beta!), but Zao's VR Arcade Mod (WIP) and other map loaders can show it.
    public string description;

    /// Name of the author. Same as description in terms of being shown.
    public string author;

    /// Version of the stage. Optional.
    public string version = "1.0.0";

    /// Should this stage be shown in other mods that list custom stages. 
    /// It's not *enforced*, and is therefore just a suggestion to other mod if you wish to show this stage or not.
    public bool showInCustomStageLoaders = true;

    /// Par time for the stage.
    /// Stored in format used by FPStage.TimeToString();
    public int parTime;

    /// Name of the scene which contains the level.
    /// Must be a valid FP2 stage! Only minimal validation will be made!
    public string sceneName;

    /// Is the stage a HUB stage? These follow different rules with ID assignments.
    /// Hubs also do not track score, time, and such.
    public bool isHUB;

    /// Stage ID used in save files and world map warps
    public int id = 0;

    /// Id of the vinyl collectable on the stage.
    /// FPMusicTrack.NONE for none.
    /// Ignored when vinylUID is set.
    public FPMusicTrack vinylID;

    /// Item collectable on the stage.
    /// <c>FPPowerup.NONE</c> for no item.
    /// Ignored when itemUID is set.
    public FPPowerup itemID;

    /// Set to UID of a custom track to automatically assign right vinylID at runtime.
    public string vinylUID;

    /// Set to UID of a custom item to automatically assign right itemID at runtime.
    public string itemUID;

    /// Menu/Map preview sprite.
    public Sprite preview;

    /// Prefab used for the quickshop menu in the world maps. 
    /// Should be a GameObject containing MenuClassicShopHub component and all it's sub-components. 
    /// Despite the name it is also used in Adventure mode.
    /// Any menu-like GameObject will get instanced, so you *can* have a custom menu here if you choose to.
    /// Null means no shop, or that you are using the NPC shop option below (shopkeeper).
    /// Used only for Hubs.
    public GameObject quickShop;

    /// On which story flag should the quickshop unlock.
    /// Default value of 0 will have it essentially always unlocked.
    /// If there is no shop set, this value is ignored.
    /// Used only for Hubs.
    public int quickShopStoryFlag = 0;

    /// NPC to take the shop from.
    /// This will also copy the shop over from the one in NPC's prefab.
    /// It directly opens the NPC's shop when clicking "Quick Shop" button on stage confirm menu, and sets up said menu for you.
    /// Used very scarcely (a single time and even then it's skipped) in the base game, as usually the shop menu is instanced from MenuClassicShopHub object instead.
    /// If you do that, then just leave this at Null.
    /// And of course, Null here and in quickShop means no shop.
    /// Used only for Hubs.
    public FPHubNPC shopkeeper;
```
#### Shop Menu or Shop Keeper

There are two mutually exclusive ways to define a shop which will be present in Quick Shop option of the stage select confirmation.
You can either:
- Create a complete GameObject which _should_ include ``MenuClassicShopHub`` component, alongside all of it's requirements and sub-components. The game will instance this menu for you, alongside all it's options. Shops of type NPC_SHOP need a shopkeeper NPC defined in the respective slot of the ``shopkeepers`` array, as well as said NPC object needs to have it's shop settings defined.
The complete object then goes into the ``quickShop`` var in the StageData. The easiest way to set it up is to copy existing prefabs in the game files, and alter them accordingly. _Do note that there is no actual restriction on what you instance here - custom menus can and will work!_

- Skip directly to adding the NPC to the ``shopKeeper`` variable. This will directly instance their shop the moment player clicks "Quick Shop" option. This setup skips the shop selection menu that usually follows pressing that button -  limiting you to just that shop, but simplifying the setup.
Data will only be loaded if ``quickShop`` is set to null, otherwise the object defined there will take precedence.



#### Item chests:

If you define a custom UID for an item/vinyl, it allows you to automatically insert said item into an item chest on your stage.
Simply place a chest, set it's contents to 'Powerup' and set the ``Powerup Type`` value to "Random". It will be replaced with the item you assigned to the stage when it loads in-game.

Same in case of Vinyls, in which case you set the contents to "Music" and set the ``Powerup Type`` to "Random" as well. You also need to set _some_ MusicID there, it will be overwritten at runtime.

#### Classic Mode:

For Classic world map can create your own ``MenuClassicTile`` to add your level directly to the map. 
Since the map is shared, you will need to find a suitable location for your prefab. You can fill in remaining values in the editor, and get the stage id at runtime. Simply adding it to the ``MenuClassicTile[] stages`` of ``MenuClassic`` will be enough. Confirmation menu is patched to respect the extra ids.

Alternatively you can not add the stage yourself and instead depend on a 'Custom Stages List' mod (like [Custom Stage Select](https://github.com/Kuborros/CustomStageSelect)) or similar, which will display it's own menu of custom stages. In that case, remember to set ``showInCustomStageLoaders`` to true!