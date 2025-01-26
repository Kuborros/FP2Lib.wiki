## This page is a "Notepad" of sorts. Here i write all my loose documentation on how parts of the game function.

### Once the given part is properly documented, the respective section will be turned into a guide, or a proper wiki page.

#### Adventure World Map notes

- While messing with world map, remove the debug mode disabling code from the source of ``MenuWorldMap`` - this will let you set debug spawns and story flags!
- To disable path set direction to -1, Otherwise set id of destination in direction fields
- Roads wont draw if unlock requirement for path is 0.
- However, every other marker should have the requirement set to 0. Game WILL draw the road twice (both ways) otherwise, so plan carefuly.
- To make invisible road marker character won't stop at, add a node with "Skip if locked", type NONE, Skip X values identical to the destinations set. Unused skips need -1!
- While walking over invis tiles, the 'direction' is the button player pressed at the first node in the chain. Therefore every element of the chain **needs** to have path for that one direction set, even if _visually it's another direction_. The game will properly render it, identical destinations skip drawing path. Failure to set it will render the player stuck.
- Stage ID field loads data from ancient array in FPSaveManager. Custom stages will need to be appended there (or maybe patch in a separate list of custom levels?)
- Map ID works on exits, sends to map with that ID.
- Map ID 0 seems to contain broken planet map/debug warp room. None of destinations are set, roads pull map assets from early development.
- Stage markers need to contain name, and 2 unused values - Type (1) and par time (not to be confused with actual par time the game uses).
  Maybe reuse these fields for mod data? Like level UID??
- Use brain when naming nodes - preferably follow the naming style of other maps: <Type of marker> <Number in the marker array>. This will make finding them much much easier.
- Destination map ID's are stored in level data, save files, and other locations - modded world maps will need to either have some way to reserve their ID (another fp2lib feature??), or build custom scene for their map - in which case a hook in level exit logic will be needed to redirect the player to custom world map + code to handle cross-map exits. Thankfully at runtime the save manager automatically stores the map you entered a stage from, including custom ones.
- Loading custom levels from here will require tackling ``MenuWorldMapConfirm`` - this is what *actually* sends you off to a stage, the world map itself (``MenuWorldMap``) only provides destination id number. That number is then used with ``string[] hubSceneToLoad`` to find the scene name. Reserve ids for stages too maybe??? That would also ensure order in the save file. Missing levels can be replaced with ``ErrorScene`` to trigger a failsave. Bunch of other arrays in this class also use the id to display the stage preview, play intro cutscenes, and such.
- HUBs use separate array of ids!! Functionally same. These ids are also connected to quickshop arrays, and pull what shops to set up.
- Stage IDs in the markers need to be unique! Otherwise visual issues will arise!
- You very much want to use stage id's higher than default ones. While you could patch the code to load your stages with same id's as defaults, you will also have to then patch out all story logic.


(1): Types and examples:

"SPEED" Stages: Dragon Valley, Pheonix Highway, Tidial Gate

"MIXED" Stages: Shenlin Park, Airship Sigwada, Robot Graveyard, Zao Land, Globe Opera 1/2, Zulon Jungle, Magma Starscape, Bakunawa 1/2

"PLATFORMING" Stages: Avian Museum, Tiger Falls, Shade Armory, Sky Bridge, Lightning Tower, Ancestral Forge, Gravity Bubble

"COMBAT" Stages: Palace Courtyard, Snowfields, Auditorium, Nalao Lake, Diamond Point, Refinery Room, Bakunawa 3/4 (Inversion Dynamo/Lunar Cannon), Merga Boss, Weapon's Core

