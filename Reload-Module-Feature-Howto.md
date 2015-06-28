This is how to use the reload the addon module feature.
1. Create your addon directory for Blender in the place where Blender addons are stored e.g. in Windows it is `%appdata%\Blender Foundation\Blender\2.75\scripts\addons` (your version number may be different).

2. Create or paste the addon initialization file `__init__.py` in this directory.

2. Make sure this directory name is the same as the addon name as in the `bl_info` dictionary of the addon.

3. Open the addon python file in Sublime Text

4. Make sure Blender is running and [SublimeBlender](https://github.com/svenfraeys/SublimeBlenderAddon) connection is open.

5. Reload the addon from SublimeText with the command `Blender : Restart Module` by pressing `alt+shift+p`. Your addon should be now restarted in blender.

Troubleshooting:
Toggle SublimeText console as well as Blender System Console (in Window menu). There are some messages that may be useful for your troubleshooting process.
Make sure your user addon directory matches running Blender version number.
Check communication port number between SublimeText and Blender.
Double-check every point above.


