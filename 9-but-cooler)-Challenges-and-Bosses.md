Classes within ``Challenge`` package allow you to add new Challenges, without lots of code. They also ensure your challenge/boss will be given a valid ID within the game, as well as handle logic regarding adding them to a right menu with the right settings.

## Usage

A world map can be registered using following methods in ``FP2Lib.Map.ChallengeHandler``
```c#
bool RegisterChallenge(string uid, string name, string destinationScene, int crystalReward, int unlockRequirement, string challengeDescription, Sprite challengeIcon)

bool RegisterHomeRun(string uid, string name, string destinationScene, int crystalReward, Sprite challengeIcon)

bool RegisterBoss(string uid, string name, string sceneName, int crystalReward, int unlockRequirement, string bossHome, Sprite bossIcon)

bool RegisterDojoBoss(string uid, string name, int crystalReward, int unlockRequirement, string bossHome, FPCharacterID bossCharacterID, Sprite bossIcon)

bool RegisterDojoChallenge(string uid, string name, string destinationScene, int crystalReward, int unlockRequirement, string challengeDescription)

bool RegisterChallengeDirect(ChallengeData challenge)
```

All methods other than ``RegisterChallengeDirect`` are convenience methods, and they assemble a basic ``ChallengeData`` object for you with provided values + sane defaults before registering it. For full control over the parameters, construct your own ``ChallengeData`` and pass it to ``RegisterChallengeDirect`` yourself.

Return value of the method indicates if adding the challenge was successful. A value of ``false`` indicates something went wrong - either a challenge with this UID already exists, or another issue has occurred - in that case, the logs might contain additional debugging information.

Each field is commented in the code with ``<summary>`` tags, below is a full list of them with descriptions:
```c#


/// Internal id of the challenge
/// Do not set it yourself. You *will* break things.
int id;


/// Unique identifier of the challenge
/// This string identifies your challenge within the library, and has to be unique.
string uid;

/// Name of the challenge, or the boss.
string name;

/// Type of the challenge.
/// While only bosses have unique fields, Home Run and Dojo get their own menus. 
/// Race used to have it's own menu, but it was removed in development and now it shares it with Challenges.
FPChallengeType type;


/// Scene which should be loaded
/// Needs to have a valid ArenaSpawner/ArenaController at the destination.
/// That's up to you to set up properly! It can be an existing or custom scene.
string destinationScene;


/// Reward in crystals for beating the challenge.
/// Once the challenge has been beaten once, this value is divided by 4 - so don't set it to lower than that.
int crystalReward = 100;

/// ID of the stage that has to be completed in order to unlock the challenge/boss.
/// Despite what the UI says, this is not related to the amount of Star Cards held.
/// Set this to -1 for 'always unlocked'.
/// Used only for bosses and challenges. 
/// While technically supported by Home Run and Dojo these menus lack assets needed to display them correctly, and *will* break.
int unlockRequirement = -1;

//Challenge Specific
/// Description of the challenge
string challengeDescription;

/// Sprite used for the challenge in the challenge list
Sprite challengeIcon;


/// Reward a Time Capsule. 
/// Here it primarily just sets up a sprite to show in the rewards field, and marks it as collected if you already have it.
/// Requires you to set the same Time Capsule up in the Arena Controller within the destination scene in order to *actually* give it as a reward.
int timeCapsuleID = -1;

/// Custom reward sprite (like one for VIP Room).
/// Leave as null to show either a Time Capsule (when selected above), or nothing.
Sprite rewardSprite;

//Dojo Challenge Specific
/// GameObject containing the 'preview' of the challenge seen above the list.
/// Used exclusively in Gong's Dojo, can contain arbitrary amount of child objects. Only used when your challenge is the only one added, as scrolling disables it.
GameObject dojoChallengePreview;

//Boss Specific
/// Location where the boss was originally encountered.
/// Used in the "Location: " text in the UI
string bossHome;


/// Should the boss be foreshadowed before being unlocked (renders their picture black on the list)
/// This *only* works with custom unblock conditions.
bool foreshadow;


/// ID of the playable character this boss represents.
/// Used for mirror mode UI changes like replacing their icon with Pangu.
/// Leave it empty if you are not interested in this effect, and for non-player bosses.
FPCharacterID bossCharacterID;


/// Sprite for the boss on the boss list
/// Follows the same sizing format as character profile pictures, but with a different pivot point.
Sprite bossIcon;


/// This method will be fired when checking for extra unlock requirements, other than the Star Cards one. 
/// Use this if you want to, for example, do something like Askal's fight does.
/// Return true for Unlocked, false for Locked. Leave as null in case you don't need it.
Func<bool> CustomBossUnlockCheck;
```

To ensure your mod doesn't load without the lib (and therefore explode horribly) you can add a bepinex dependency:

```c#
[BepInDependency("000.kuborro.libraries.fp2.fp2lib")]
```

Just like with custom stages, you need to provide the actual challenge/boss scene yourself. For sparring matches, patching the existing ``RoyalPalace_Sparring`` scene is usually enough - in that case, simply patch the ArenaSpawner there to append your new challenge's data, and set a correct ID you obtained by registering the challenge. 
This will be enough for it to function.
