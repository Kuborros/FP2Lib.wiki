Classes within NPC package allow you to easily add new NPC characters into a game, without lots of code.
They also ensure your NPC will be given a valid ID within the game.

**If you want to add a simple NPC without writing any C# code, head over to EzNPC guide!**

## Usage

An simple NPC can be registered by calling following methods on ``FP2Lib.NPC.NPCHandler``:

```c#
bool RegisterNPC(string uID, string Name, string Scene, GameObject Prefab, int Species, int Home, int DialogueTopics)
```
or:
```c#
bool RegisterNPC(string uID, string Name, string Scene, GameObject Prefab, FPCharacterSpecies Species, FPCharacterHome Home, int DialogueTopics)
```

- uID - Your unique identifier for character. It's used internally to properly match character data between restarts. Set it to something unique.
- Name - Character name as seen in-game.
- Scene - Name of the map your character should be loaded on. To load them in multiple areas, register them multiple times with different uIDs.
- Prefab - GameObject containing the NPC itself, can be loaded from AssetBundle, or constructed within your mod itself, as long as it is valid.
- (Optional) Species - Species ID of your character.
- (Optional) Home - ID of location listed as 'Home' of your character.
- (Very, very recommended) DialogueTopics - Amount of dialogue topics your character has. Needs to be equal or higher to amount set in the Prefab. Fallback default will set a single dialogue if not defined, as it is required for minimal function.

If you want your NPC to appear in multiple scenes, but share the same ID, you can use following methods:

```c#
bool RegisterNPCMultiScene(string uID, string Name, Dictionary<string,GameObject> Prefabs, FPCharacterSpecies Species, FPCharacterHome Home , int DialogueTopics)

```
As well as it's ``int`` based counterpart.
Major difference here is, that you define multiple prefabs within ``Dictionary<string,GameObject> Prefabs``. Each set of key-value pair includes a prefab, and a scene name they are meant to be loaded in.

*Scene names are not limited to Hubs*, and the library will instance a character into any level you put in. Mind you, that mileage might vary on some less typical stages.

To ensure your mod doesnt load without the lib you can add a bepinex dependency:
```c#
    [BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
``` 

## Internal ID's

For both ID's convenient enums (``FPCharacterSpecies`` and ``FPCharacterHome``) are provided. You can use numeric values if you prefer so, listed below:

Species ID's are as follows:
```
0 (default/fallback): "Unknown"
1: "Cat"
2: "Bird"
3: "Bear"
4: "Panda"
5: "Red Panda"
6: "Monkey"
7: "Dog"
8: "Deer"
9: "Fox"
10: "Rabbit"
11: "Dragon"
12: "Bat"
13: "Boar"
14: "Otter"
15: "Raccoon";
16: "Goat"
17: "Hedgehog"
18: "Reptilian"
20: "Mouse"
21: "Ferret"
22: "Plant"
23: "Robot"
24: "Pangolin"
```
Number 19 is missing within the game's code, and is therefore an invalid ID.

Home ID's are:
```
0 (default/fallback): "Unknown"
1: "Shang Tu"
2: "Shang Mu"
3: "Shuigang"
4: "Parusa"
```

## Setting up required prefab

While creation of an assetbundle and npc prefab is outside the scope of this Wiki, below are some very simplified steps:

- If not yet done, decompile the game with [AssetRipper](https://github.com/AssetRipper/AssetRipper) - A [guide is available](https://github.com/Kuborros/FreedomManager/wiki/5\)-Modding-Guide) on how to do so.
- Create new working directory within Assets folder in the editor
- Copy an existing NPC or create new object with FPHubNPC script, SpriteRenderer, and Animator
- Edit the fields as needed, replace Animation Controller, Sprites, Dialogue, etc.
- Export assets and prefab into a new AssetBundle
- Within your mod's code load the bundle with your preferred sync/async approach (for example. ``AssetBundle.LoadFromFile()``)
- Register the NPC

## Example code

Following mod will load an NPC prefab from file "mods/npc.assets", and instance them at Shuigang

```c#

    [BepInPlugin("com.author.fp2.modname", "ModName", "1.0.0")]
    [BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
    [BepInProcess("FP2.exe")]
    public class Plugin : BaseUnityPlugin
    {
        //AssetBundle
        public static AssetBundle modBundle;
        //NPC Prefab
        public static GameObject npcObject;
        private void Awake()
        {
            //AssetBundle loading logic
            string assetPath = Path.Combine(Path.GetFullPath("."), "mods");
            moddedBundle = AssetBundle.LoadFromFile(Path.Combine(assetPath, "npc.assets"));
            if (moddedBundle == null)
            {
                //Bundle failed to load, or does not exist. It would be wise to abort here.
                Logger.LogError("Asset bundle not found.");
                return;
            }
            //Load the prefab
            npcObject = moddedBundle.LoadAsset<GameObject>("NPC_Example");
            //Register the NPC
            NPCHandler.RegisterNPC("com.author.npcname", "Example NPC", "Shuigang", npcObject, FPCharacterSpecies.UNKNOWN, FPCharacterHome.UNKNOWN, 1);
        }
    }
```