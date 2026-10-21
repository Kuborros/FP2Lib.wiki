Save redirection is not exposed directly, as the user is meant to interact with it using Freedom Manager, or configuration file.

By default, the redirection is disabled unless specifically enabled by the user, and a profile is selected.
Once this is done, all save-related reads/writes will be redirected to a folder within the game's directory:

```
./Saves/ProfileX/
```
Where X is the current profile selected. Profiles are currently limited to **9** which in turn offers 90 possible saves (including profile 0 aka. original saves).

A special ``Profile0`` folder is also provided for storing extra data related to 'default' set of files in ``%appdata%``.
You can use ``GameInfo.getProfilePath()`` to get a path to a directory where you are free to keep profile-specific configs.

A mod can request to be assigned it's own profile. This is most useful for randomisers and similar mods, where you 100% want to isolate your files from vanila ones, or whatever profile the player uses.

This can be done with following method:
```c#
SaveRedirectHandler.RequestProfileRedirect(string profileName, int priority = 100)
```
Where ``profileName`` becomes the name of the profile (in filesystem, it will result in ``Saves/Profile_profileName`` folder) while priority controls which mod gets to have their redirect take priority - there can only be one active at the time.
Default value of ``priority`` is 100, and higher value means higher priority.

*Registering a redirect force-enables the redirects feature.*

Following config settings are available to influence the base behaviour:

```ini
[Save Redirection]

## Enable save file redirection.
# Setting type: Boolean
# Default value: false
Enabled = false

## Makes JSON files more human-readable.
# Setting type: Boolean
# Default value: false
Fancy Json = false

## Select save redirection profile.
# Setting type: Int32
# Default value: 1
Profile = 1
```

Please note that changing these at runtime, *while supported*, is **not recommended** unless you specifically know when and why.
For example, if you were to change the profile while on stage, *the current save file will blindly overwrite its counterpart in newly selected profile*.