## This page is a "Notepad" of sorts. Here i write all my loose documentation on how parts of the game function.

### Once the given part is properly documented, the respective section will be turned into a guide, or a proper wiki page.

#### Fun modding tips

- Use ``[HarmonyWrapSafe]`` when you feel like your code might encounter unexpected issues! It automatically wraps your patch code with try-catch block! It incurs a slight performance penalty so don't just wrap every patch in it tho.
- Consider how other mods will be affected by your patches. Especially prefixes that replace whole methods, or most transpilers.
- ``UnityEngine.Random.Range()`` is a funny creature when working with ``int``, first value is inclusive, but the second is exclusive. So, ``Range(0, 2)`` is a range from 0 to 1. [Documented in the second part of this Unity Doc](https://docs.unity3d.com/560/Documentation/ScriptReference/Random.Range.html). This does not apply to floats, as shown in the provided link.
- Game has some hardcoded values scattered along it's code. While the library tries to patch out all the ones i have spotted, there might be some more.
- "Hide" animation used by playable characters should force their hitbox (``hbTouch``) set to a small size (5x5 is fine), or be set to a mode that doesn't force it back on every frame - Bakunawa Chase depends on that to work. Base game characters have that animation set to 'no defaults' mode.
- You can be pulled out by force from your custom player states, be it by damage or other code. Make sure to account for that possibility when setting values like super armour.

#### Adventure World Map notes

- While messing with world map, remove the debug mode disabling code from the source of ``MenuWorldMap`` - this will let you set debug spawns and story flags!
- To disable path set direction to -1, Otherwise set id of destination in direction fields
- Roads wont draw if unlock requirement for path is 0.
- However, every other marker should have the requirement set to 0. Game WILL draw the road twice (both ways) otherwise, so plan carefully.
- To make invisible road marker character won't stop at, add a node with "Skip if locked", type NONE, Skip X values identical to the destinations set.
- While walking over invis tiles, the 'direction' is the button player pressed at the first node in the chain. Therefore every element of the chain **needs** to have path for that one direction set, even if _visually it's another direction_. The game will properly render it, identical destinations skip drawing path. Failure to set it will render the player stuck.
- Stage ID field loads data from ancient array in FPSaveManager. FP2Lib appends custom stages there so they will function just right!
- Map ID works on exits, sends to map with that ID. FP2Lib handles adding extra id for custom maps.
- Map ID 0 seems to contain broken planet map/debug warp room. None of destinations are set, roads pull map assets from early development.
- Stage markers need to contain name, and 2 unused values - Type (1) and par time (not to be confused with actual par time the game uses).
- Use brain when naming nodes - preferably follow the naming style of other maps: <Type of marker> <Number in the marker array>. This will make finding them much much easier.
- Stage IDs in the markers need to be unique! Otherwise visual issues will arise!
- You very much want to use stage id's higher than default ones. While you could patch the code to load your stages with same id's as defaults, you will also have to then patch out all story logic.
- If you use water distortion, you will likely want to add a backing texture to make sure the distortion doesnt make something shine trough (like default blue background, or _the void_ if you disable it.


(1): Types and examples:

"SPEED" Stages: Dragon Valley, Pheonix Highway, Tidial Gate

"MIXED" Stages: Shenlin Park, Airship Sigwada, Robot Graveyard, Zao Land, Globe Opera 1/2, Zulon Jungle, Magma Starscape, Bakunawa 1/2

"PLATFORMING" Stages: Avian Museum, Tiger Falls, Shade Armory, Sky Bridge, Lightning Tower, Ancestral Forge, Gravity Bubble

"COMBAT" Stages: Palace Courtyard, Snowfields, Auditorium, Nalao Lake, Diamond Point, Refinery Room, Bakunawa 3/4 (Inversion Dynamo/Lunar Cannon), Merga Boss, Weapon's Core

#### Stage Notes

- To function, the stage needs at the **very least**:
  - Copy of all the 'basic' objects, best copied from another stage. 

    ![image](https://github.com/user-attachments/assets/738852b3-38a2-415b-acb7-af1d728d0ca9)
    
    They are used to initialise the object pool for most of them, as well as running initial code in their ``Start()`` methods.

    While the stage will *start* without them, much of the game's code expects them to be always there and will crash with a null pointer otherwise.
    This pool can differ between stages, as some of them add extra objects (like BFF2000 missiles for example) - in my testing it's best to borrow a list from some simpler stage, and expand it as needed.

  - Stage Camera (``FPCamera``). This object also handles all the background cameras for parallax layers, set in it's parameters.
    Make sure all the graphics meant for parallax layers are set a proper layer! Effective boundaries of the stage are set here too.
  - Stage HUD (``FPHudMaster``). A prefab best copied from another stage (You can build it yourself tho, if you desire a custom HUD, based on requirements in ``FPHudMaster``), it contains all the elements of the hud.
  - Pause Menu (``FPPauseMenu``). Same as above. Weapon's core uses modified version of this prefab to be spookier.
  - Pixel Art Target. The render texture the final visuals are output to. Required to see anything.
  - Player Spawn Point (``PlayerSpawnPoint``). This is where the player will be spawned at, so it's quite important. This object also spawns the fuel powerup.
  - "Save Manager" (``FPSaveManager``). Despite the name, this object also usually contains ``InputManager`` handling input config, ``FPResources`` handling initialization of all the basic materials used in-game, and Rewired's ``UserDataStore_JSON``. Please note that Rewired section will be buggy if you have no Rewired license.
  - Stage Setup (``FPStage``). Main stage logic. Sets up stage name, id, weather, etc. It also contains ``FPAudio`` script handling the audio+music for the stage, as well as a ``Audio Source`` for said audio.

These will leave you with 'minimum viable' stage, which should - if all options are set properly - launch:

![image](https://github.com/user-attachments/assets/ee08c5ae-fae0-45a5-9561-3ee60cd2b1af)

(Ground platform added to avoid falling into the void. It's just a simple ``BoxCollider2D`` with a sprite on top)

- Things you will also very likely want:
  - Screen Transition prefab using ``FPScreenTransition``, copied from another stage. Identical between all levels in the base game, you can make it a custom one if you wish to have a fancier transition.
  - Cutscene Pause Menu (``MenuCutscenePause``). If you have any cutscenes in the stage, you will need it. Same case as normal pause menu otherwise.
  - Star Card (``ItemStarCard``). Means of finishing the level normally - while stages can be completed with other means, this is the most classic one. The ending logic is fired on touch, and landing afterwards is optional (you can have the character fall ofscreen, it will also just work.
  - Results Menu (``FPResultsMenu``). Prefab containing all the results screen assets. Needed for stages which end 'normally' with a score screen. Decompiled game should already have it as a prefab so you don't need to make your own copy.
  - Pushers (``FPPusher``) on stage edges to keep the player in, and kill zones (``FPExitZone``) around it in case they escape the level bounds.


If you are making a Menu-Only scene, you can skip most objects. 
The game still very much needs the following for a scene with just a menu: _Pixel Art Target, Camera, Save Manager, Stage Setup_. However unless you plan on making a really spartan menu, you will also likely at least want to keep Screen Transition too.

If making a HUB, make sure you add all the required dialogue prefabs, and the NPC Controller object!

#### Ferr2D

- All in-game stages use Ferr2D as the building blocks for it's geometry and collision. While replacements can be made with just simple ``ColliderBox2D`` or similar, it would be much harder to replicate some of the geometry by hand.
- Decompiled game comes with only the runtime part of Ferr2D, without any editor code. It is also slightly messed up by the decomp process.
- You can still buy Ferr2D for Unity 5.6 on itch.io (<https://ferrlib.itch.io/ferr2d>). This will provide you with a proper copy of it, as well as it's shaders! However, the version available there is newer than what the game uses - and Unity has removed it from the store, so the only way to get an older build would be to contact the author. This being said the version from itch.io can and will work fine enough.
- Before you even consider putting in full version of Ferr2D into the decompiled project **make a backup**. Please. 
- Because the decompilation process is lossy, the directory structure does not match. Even the files don't as inline classes and enums get decompiled into their own files. Much of Ferr2D also uses ``#if UNITY_EDITOR`` precompiler option to exclude code from final builds so you can't depend on decompiled code to have any editor parts. 
- This effectively means that you would have to gut entirety of Ferr2D and then install it properly - **however** simply doing that will cause all the objects in the scene to get disconnected from the script, rendering them completely broken. Instead, the way would be to replace every case of already existing file in-place and then add the extras. This however will be be a long and arduous process. Here's my general steps taken:
  - Export the unitypackage to another folder, using for example <https://github.com/Cobertos/unitypackage_extractor>
  - Import the package, deselecting everything but editor scripts and shaders/gizmos.
  - This will throw errors about missing parts of some existing scripts. It should be mostly classes which can be replaced from ``Ferr/2DTerrain/scripts``. You will also need to copy ``LayerUtil.cs`` and ``SOUtil.cs``.
  - Once that's done the game should now compile right. After reloading the scene you should be able to properly interact with Ferr2D objects.
  - When creating a new terrain using existing assets, 'Pixels Per Unit' needs to be set to 1.
  - The game uses Legacy Mode Ferr2D objects for everything - seemingly since Ferr2D 2.x has released midway trough the development - but you *can* use the newer ones, the game will handle them just fine and you can avoid all the pain related to the legacy system.
  - Walls you make should be exactly vertical - even a few degrees off will make it behave as ground or celling and _it will_ cause issues.
    Especially ground, as the characters *will magnetize to it* and try climbing it.

#### MenuInstruction

Menu handling the guide shown in the pause menu and during stages.
The default menu used by the game exists in a prefab called MenuInstruction, and can be edited to suit our needs.

Usually, the code activates sprites specific for given character based on character ID - however the default fallback mechanism is to simply activate nothing, which is perfect. 

As i cannot predict what every mod maker wants to put in their guide, i let you put in any compatible MenuInstruction gameobject in there. Unlike base game, there is no need to worry about activating specific sprites - since each custom character gets their own object, its fine to simply have them all active out of the box.

Important notes:
- The game can automatically set right button icons if they are linked properly in the MenuInstruction object. It contains arrays for each button the game uses ('Button Left', 'Button Right', etc.). Every time you wish a button to be displayed in your guide, you create a sprite renderer with default icon and link it there. At runtime, the icon will be replaced with the proper button object for selected keybind.
- The number of pages is not set, and you can increase/decrease it at will. Even the generic info pages can be removed, if you wish so.


### Item ID spaces.

Potion seller takes slots 80 - 99 for items. Because saves might still contain data from the mod even if it's removed, we just have to assume everything up to 99 is taken to not overwrite something by accident.

Best not to mess with _The Gap_ between base game and PS. Since it will be always set-up by either us or Potion Seller, and both treat it as 'taken' space, this can be technically used by mods who do not wish to use FP2Lib's item space.

### Challenge ID spaces

Bosses and battlesphere/dojo challenges share a single semi-linear challenge space.

Battlesphere challenges take the range of 0-19, dojo challenges are 20-29 (this space also includes cut races), bosses are 30-79, home run takes up 80 - 89. Everything above 90 is free real estate, and that's where modded challenges fit in.

You can also technically slip into gaps in some of these spaces - boss id 30 is a functional unused slot, you can likely also repurpose the old race id space for more dojo challenges.

Game hardcodes offsets into several objects - boss select uses offset of 30, home run has offset of 80. Challenges with ID higher than 19 are always treated as a race when shown in the battlesphere's challenge select.