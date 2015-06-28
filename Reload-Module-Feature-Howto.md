This is how to use the reload the addon module feature.
1. Create your addon directory for Blender in the place where Blender addons are stored e.g. in Windows it is `%appdata%\Blender Foundation\Blender\2.75\scripts\addons` (your version number may be different).

2. Create or paste the addon initialization python file in this directory.

2. Make sure this directory name is the same as the addon name as in the `lb_info` dictionary of the addon.

3. Open the addon python file in Sublime Text

4. Make sure Blender is running and [SublimeBlender](https://github.com/svenfraeys/SublimeBlenderAddon) connection is open.

5. Reload the addon from SublimeText with the command `Blender : Restart Module` by pressing `alt+shift+p`
