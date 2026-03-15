# Debugging FP2Lib (and other mods)

Latest version of Doorstop Bepinex uses allows for connecting to a debugger. To enable that functionality, following settings in ``doorstop_config.ini`` have to be enabled:

```ini
# If true, Mono debugger server will be enabled
debug_enabled = True

# When debug_enabled is true, specifies the address to use for the debugger server
debug_address = 127.0.0.1:10000

# If true and debug_enabled is true, Mono debugger server will suspend the game execution until a debugger is attached
debug_suspend = true
```
The last option is optional, and will make the game wait till it detects the debugger connection before launching. Please be aware that while waiting it will not even show a window, so if you then decide 'actually i don't want to debug' you will need to kill the process by hand.

Once this is done, launch a .NET debugger like dnSpy or Visual Studio, and set them to listen on 127.0.0.1 with port 10000.

On dnSpy it is done by selecting "Debug" > "Start Debugging" and selecting "Unity (Connect)" as the debug engine:
<img width="502" height="197" alt="image" src="https://github.com/user-attachments/assets/02dfdfd8-6574-42f2-82ee-73f68120af4d" />

Afterwards launch the game, and your debugger should pick it right up.
For better results when debugging mods they should be compiled with 'Debug' preset, you will also need to copy over the .pdb file your compiler generated and place it next to the .dll in the mod's folder.

One of the most common features you might wish to use is 'Breakpoint on Exception', wherein the execution of the program will be paused when encountering an exception of selected types, and you will be sent to the line of code which caused it. In dnSpy you can select what exception types should cause a break in the "Exception Settings" window.