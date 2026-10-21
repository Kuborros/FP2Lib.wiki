Classes within Player package allow you to add new playable characters into a game, without lots of dedicated assembly patching.
They also ensure your character will be given a valid ID within the game, preventing conflicts and possible save corruption.

### Why this, and not my own code?
Using a shared library has a lot of benefits, and much less downsides than everyone writing their own code.

* For one, **most of the hard work was already done for you** - adding characters to arrays, setting up save files, coercing parts of the game to accept more characters, etc. All handled automatically, you just need to code things specific for _your_ character.
* Additionally it **avoids** the issue of **mod conflicts** - all the hooks are centralised and handle every character mod together, lowering the chances of multiple hooks conflicting. Two mods trying to patch one ``switch`` case in Assembly doesn't end well (for one of them).
* Finally, the library code allows you **not to worry about runtime id** of your character - no fear of another mod yoinking the same id and now both of you being broken. Everyone gets assigned an id, which remains persistent in user's install - removing a mod still _retains data_ about it, ensuring someone else will not try to use that now 'empty' slot, and end up with a bunch of mangled saves from the previous id owner. (_Users can elect to wipe this local 'cache', but they do so on their own risk_)

The downsides are two, if you consider these as downsides at least:
* Library code might be _restricting_ if you wish to pull of very complicated stunts. I know it. It's designed to allow simpler character mods to work without learning how to hack IL Assembly. 
I do however support you registering a 'skeleton' of a character (uid and name) which will be assigned ID within the library and treated as not loaded mod. You will then need to poke the public array in ``PatchMenuFile`` to set your character as available. From there you are free to handle everything yourself - just be wary that many methods have hooks in them.

* _It's just me coding it._ I will admit i am not a C# expert, as it's not the programming language i commonly used before modding FP2. As such, if i make any coding mistakes they will affect all mods using this feature. I test every release with a pre-made set of save files containing different game states, simulated corruption, and non-existent characters, but something might always slip the testing. I will do my best to fix it, if reported.
I am open to contributions, especially in this section of the code! :3

## Usage

A playable character can be registered by calling following methods on ``FP2Lib.Player.PlayerHandler``:
```c#
/// Returns true on successful run.
bool RegisterPlayableCharacterDirect(PlayableChara character)
```
This method expects already prepared ``PlayableChara`` object, unlike the other Registerx functions of the library. This is caused by the fact that a player object requires _much much more_ data than an NPC or Vinyl.

The character object requires following fields to be filled:
```c#
// Unique Identifier string - unique id of your Character. Some string that is unique and specific to your mod
/// Any value is fine, but i would recommend some longer name to avoid conflicts. "author.character" will do.
/// Very important as that's how everything internally identifies your character by. Avoid weird characters that will break JSON encoding and such.
string uid;

/// Character's name
string Name = "";

/// Tutorial scene name. Can be any of the built-in ones, but all non-Lilac ones require character-specific attacks to proceed.
/// Can be a name of a custom scene loaded by the mod. As long as it has all the flags marking it as tutorial, all will behave as intended.
/// Defaults to tested working Lilac tutorial. Keep it so if you don't have your own.
string TutorialScene = "Tutorial1";

/// Description field for "SOMETHING Type". (RANGED Type, EXPLORER Type, etc.)
string characterType;

/// First button skill
string skill1;

/// Second button skill
string skill2;

/// Third button skill
string skill3;

/// Fourth button skill
string skill4;

/// Description shown in the item menus for the "Powerup Start" item.
/// Defaults to generic description if not set.
string powerupStartDescription = "You begin the stage with your character's unique powerup.";

/// Airship to use on world map
/// 0 - Zao's Aiship, 1 - Cargo Airship,
/// If you add your own sprites to the array, set this to their index.
int airshipSprite = 0;

/// Should the mod use it's own code and objects for all the cutscene and stage dialogue logic. 
/// This includes all the cutscenes, mid-stage dialogue, and things like Sky Bridge's and Nalao Lake's special cutscenes.
/// Enabling this disables automatic rerouting of all these functions to character selected in <c>eventActivatorCharacter</c>
/// Use only if you know what you are doing - there are only basic checks in place, and if you don't add the needed array elements there will be red all over your console window. For example, you *will* need to extend arrays in object dealing with Sky Bridge cutscenes.
/// This is intended for *major* alterations of the game - like a complete custom story etc. where you want to do your own cutscenes in all stages.
/// For simple edits you are *much better off* simply editing the event array in existing EventSequence object.
bool useOwnCutsceneActivators = false;

/// Should the mod use it's own code and objects for all the parent activator logic. 
/// Unless doing *major stage modifications* you will likely want to use the built-in ones.
/// Enabling this disables automatic rerouting of all these functions to character selected in <c>eventActivatorCharacter</c>
/// Basically everything in hubs is managed by these. So, again, use this only if you want to do it all by hand.
bool useOwnParentActivators = false;

/// Should the character be listed in Adventure Mode character select. Disabling this will remove them from the wheel - preexisting Adventure save files will not be locked out. Character Change mod will by default not allow switching to the character in Adventure mode with it disabled.
bool enabledInAventure;

/// Should the character be listed in Classic Mode character select. Good for characters you want injected into game code, but not available to manually choose. (Defaults to true)
bool enabledInClassic;

/// Method delegate which will get called on <c>Action_Character_AirMoves</c> in <c>FPPlayer</c>
/// Perform all your airtime player logic here.
Action AirMoves;

/// Method delegate which will get called on <c>Action_Character_GroundMoves</c> in <c>FPPlayer</c>
/// Perform all your grounded player logic here. Reference existing code for other characters to get the idea what will be needed.
Action GroundMoves;

/// Method delegate which will get called on ItemPickup in ItemFuel.
/// Perform the code related to the powerup logic here. 
Action ItemFuelPickup;

/// Method delegate called when useOwnCutsceneActivators is enabled, and FPEventSequence fires it's event start logic.
/// Use this to run your own event logic. Spawn a new sequence, edit the current, anything is possible with enough code!
/// Current instance of FPEventSequence the method was fired in is provided for convenienience as first method argument.
/// For simple edits you are *much better off* simply editing the event array in existing EventSequence object - you can do this in a simple Postfix.
/// Only called when EventSequenceTrigger Predicate defined below is not set.
Action<FPEventSequence> EventSequenceStart;

/// Predicate called when <c>useOwnCutsceneActivators</c> is enabled, and <c>FPEventSequence</c> fires it's logic to check if you are playing as it's set character.
/// In Classic Mode, this is checked when the object starts, and on the collision loop. In Adventure, only the collision loop is checked.
/// Return <c>true</c> to match the object to your character. The subsequent checks are still ran if matched.
/// Basically, you are answering the question - "should this sequence activate for this character".
/// You can also use this to run your own event logic - likely by gutting out it's contents and replacing them with your own version (or instancing a new one). Or, you can just mix and match existing ones belonging to different characters.
/// Current instance of <c>FPEventSequence</c> the method was fired in is provided for convenienience as first method argument.
/// Because of this method being called quite often, avoid running too heavy code in it every time it's fired. You can cache results when needed.
Predicate<FPEventSequence> EventSequenceTrigger;

/// Predicate called when <c>useOwnCutsceneActivators</c> is enabled, and <c>ParentActivator</c> starts.
/// Return <c>true</c> to match the object to your character.
/// Basically, you are answering the question - "should this object be active for this character". Other logic like story flags remains intact.
/// In simplest form, you can filter out exactly what activators you want on a given stage, mixing and matching characters as needed.
/// Current instance of <c>ParentActivator</c> the method was fired in is provided for convenienience as first method argument.
Predicate<ParentActivator> ParentActivatorTrigger;

/// ID of the *built-in* character (don't try modded ones, i can tell you right now _it will break_) which we should pretend to be for all of the event/cutscene/dialogue logic.
/// Not used if useOwnCutsceneActivators is set to True.      
FPCharacterID eventActivatorCharacter;

/// Gender identity of your character, for purpose of dialogue and other mod logic. 
/// By default it changes how the Battlesphere Announcer refers to your character. Other mods might use it to change dialogue.
/// Defaults to Non-Binary they/them which should avoid gendered lines.
CharacterGender Gender;

/// Element your character represents. 
/// Affects what damage type Element Burst generates.
/// Defaults to "Fire" as this is the base game behaviour.
CharacterElement element = CharacterElement.FIRE;

/// Character profile picture shown in File Select, Menu, and Pause screen
/// In-Game sprites use very wonky coordinates for their pivot, so test it in editor first!
Sprite profilePic;

/// Big Sprite, same as used on character select wheel. While wheel calls the sprite from provided prefab, this gives easier access to the sprite itself, in case one plans to emulate the beta era cutscenes.
Sprite keyArtSprite;

/// Big Sprite used in the credits.
Sprite endingKeyArtSprite;

/// Sprite containing the name and "The something" for your character (eg. Lilac The Dragon).
Sprite charSelectName;

/// Sprite for being stuck in Acrabelle's Pie. Must contain the pie.
Sprite piedSprite;

/// Sprite for being damaged in Acrabelle's Pie. Must contain the pie.
Sprite piedHurtSprite;

/// Sprite used for Zaoland baseball. Must contain the ball itself as well.
Sprite zaoBaseballSprite;

/// Sprite used for Fuel Powerup. Despite the name, this can be coded to do basically anything to the character, so be creative!
Sprite itemFuel;

/// Sprite shown next to character name in World Map's pause screen.
/// Base characters show 1st frame of their idle there, but you can put any smug pose you want in there.
Sprite worldMapPauseSprite;

/// Sprite used for getting instakilled by Bakunawa Fusion's stab - both in stealth and boss fight.
/// Base game uses one of the KO sprites, but it is not a requirement. Can be anything that you think will look cool.
/// Default of null means you deal with it yourself in your own mod code.
Sprite bfImpaleSprite = null;

/// 3 Frames for live icon animation. Frame 0 is shown for most of the time, frames 1 and 2 are used for the blinking animation.
/// Frame 0 is also used for all the locations where icon of your character is shown (Menus, Arena Race, Shops, Character Select, File Menu, etc.)
Sprite[] livesIconAnim;
/// World Map idle animation. Recommended sprites: 7. Can be any number higher than 1.
Sprite[] worldMapIdle;
/// World Map walking animation. Recommended sprites: 2+. Can be any number higher than 1.
Sprite[] worldMapWalk;

/// Animator for Saga block capturing the player. It has to include animation called "TrapPlayer" which plays your character being trapped, as well as the default animation set.
RuntimeAnimatorController sagaBlock;
/// Animator for Syntax Saga block capturing the player. It has to include animation called "TrapPlayer" which plays your character being trapped, as well as the default animation set.
RuntimeAnimatorController sagaBlockSyntax;

/// Music track to play at the end of the stage. Consider adding it as a vinyl too!
AudioClip resultsTrack;
/// Music track to play during the credits.
AudioClip endingTrack;

/// Default acceleration value for your character. Should be the same as set in the prefab.
/// All base characters but Neera use 0.110625 here. Can be usually left at default.
float StatDefaultAcceleration = 0.110625f;

/// Default air acceleration for your character. Should be the same as set in the prefab.
/// All base-game characters use 0.22125 here. Can be usually left at default.
float StatDefaultAirAcceleration = 0.22125f;

/// Default deceleration of your character. Should be the same as set in the prefab.
/// The most common value is 0.110625. Can be usually left at default.
float StatDefaultDeceleration = 0.110625f;

/// Default initial jump speed. Should be the same as set in the prefab.
/// All base-game characters use 4.5 here. Can be usually left at default.
float StatDefaultJumpRelease = 4.5f;

/// Set the default jump strength of your character here.
/// All base-game characters use 10.5 here. Can be usually left at default.
float StatDefaultJumpStrength = 10.5f;

/// Set the top speed value for your character. Should be the same as set in the prefab.
/// All base-game characters use 7.5 here. Can be usually left at default.
float StatDefaultTopSpeed = 7.5f;

/// Allows you to disable swimming for a character. 
/// This will prevent them from ever entering swimming state, instead treating the water as air. 
/// The <code>targetWaterSurface</code> is still set, so you can still tell if you are underwater. 
/// Water physics caused by <code>Action_SetWaterFlag</code> will also remain in effect, unless you disable them yourself (a short prefix will do the job).
bool disableSwimming = false;

/// Lets you define a custom scene which should be played after beating Merga (no time capsules) or Bakunawa Fusion (with time capsules).
/// Default is "Cutscene_Ending2" which will play the usual ending sequence for you.
/// Yes, "Ending2". Ending1 does not exist, seemingly being cut somewhere before release.
/// For individual controls, you can also modify this value at runtime in its respective objects.
string endingScene = "Cutscene_Ending2";

//Following objects will be explained in more detail below:

/// MenuPhotoPose object with all your photo pose sprites set-up.
MenuPhotoPose menuPhotoPose;
/// PlayerBoss version of your character, if you have one. Can be used by a mod (yours, or someone else's) for adding your character in Battlesphere or Dojos.
/// Optional, as it's not used automatically. You might wish to set it up in a way that works both as an ally and enemy for the player.
/// Null means you don't have one.
PlayerBoss playerBoss = null;
/// Game object containing your playable character's Character Select Wheel Prefab.
GameObject characterSelectPrefab;
/// Game object containing your playable FPPlayer character prefab.
GameObject prefab;
/// The MenuInstruction prefab, consisting of complete MenuInstructions menu.
/// Null here disables replacing of the menu, and lets you handle the implementation yourself (or not at all).
GameObject MenuInstructionPrefab = null;
/// Asset Bundle containing all the character data
AssetBundle dataBundle;
```

You can easily construct the object in c# using following structure:
```c#
new PlayableChara() {
    field = value,
    field2 = value
};
```

``MenuPhotoPose`` is a in-game object used for photo mode. In it's empty form it will perform most basic function of not crashing the game, however you might wish to fill it's following arrays with sprites you want in photo mode:
```c#
public Sprite[] groundSprites;
public Sprite[] airSprites;
```

``characterSelectPrefab`` is the GameObject used in the character select wheel. You will likely want to build it in Unity Editor, and not in code.
It consists out of following elements:
* Sprite Renderer - set your sprite there! Material should be Sprites/Default. Layer should be FG Plane A.

* MenuCharacterWheel (Script)
```
Set Starting pos. to x:320 y:-160
and Distance to x:160 y:16
Rotation offset is set at runtime, so you can keep it at 0.
```

``prefab`` is your player character object! It _really_ should be made in Unity Editor.
It needs following components:

* Sprite Renderer - set your editor preview sprite there! Material should be Sprites/Default.
* Animator - set your animator here.
* FPPlayer (Script) - All the character variables, outside of this guide's scope. The character ID field will be overwritten at runtime, you might wish to set it to something like 5 however.

``MenuInstructionPrefab`` is the GameObject used to display the "Guide" menu in pause screens.
* The default menu used by the game exists in a prefab called MenuInstruction, and can be edited to suit your needs. Best start is to gut out all the character child objects for each page, except one that feels closest to what you want (of example, just ``PageX_Lilac``) and edit them from there.
* Unlike base game, you need not to worry about activating specific sprites - since each custom character gets their own object, its fine to simply have them all active out of the box.
* The game can automatically set right button icons if they are linked properly in the MenuInstruction object. It contains arrays for each button the game uses ('Button Left', 'Button Right', etc.). Every time you wish a button to be displayed in your guide, you create a sprite renderer with default icon and link it there. At runtime, the icon will be replaced with the proper button object for selected keybind.
* The number of pages is not set, and you can increase/decrease it at will. Even the generic info pages can be removed, if you wish so.


#### Notes:

- "Hide" animation used by playable characters should force their hitbox (hbTouch) disabled, or be set to a mode that doesn't force it back on every frame - Bakunawa Chase depends on that to work. Base game characters have that animation set to 'no defaults' mode.

#### Technicalities:

This code is heavily based on my previous work in Spade Mod. As such, i might have missed some useful features or other details. Feel free to contribute!

Local database of ids is stored within CharaLibStore directory in the selected save profile's data directory.
Each character is given a file in this directory.

This data is used to identify characters even when the mod is removed, to avoid corrupting save files on mod removal.
For example, this lets us tell the player what character this file belonged to and instruct them to reinstall the mod in order to play it.

While the library will account for manual edits to the files (and for missing ones), it is extremely ill-advised to edit them by hand - deleting the file will delete the 'reservation' a given character has over the player id. Another mod can then claim it, causing possible issues. Creating gaps in player id order might generate unintended behaviour (invisible to the player in most cases).

When a file with id of a character that is not installed is loaded, the file menu will prevent the player from loading it (as otherwise they would enter the cursed realm of unspecified behaviours). If the .json file for that character id is missing, this protection will still fire, but will not be able to tell the player which character this file belonged to. In that case the next character mod which gets installed will claim the ID, and the saves (so no touchie the .jsons! If you have to delete them, delete *all* of them - characters will be re-registered according to mod load order, which should hopefully be the same as before)