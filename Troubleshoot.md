On this page, you can find info about common errors and problems you may run into when using GGS. Please note that these errors might not be exactly the same for you however, the reasons might be the same.
___
```gdscript
>>"The identifier 'ggsManager' isn't declared in the current scope."
```
* Make sure `ggsManager.gd` is loaded as autoload. Then restart the plugin (simply disable and enable it again).
___
```gdscript
>>"Attempt to call function 'new' in base 'null instance' on a null instance."
```
* If this error happens on `ggsManager.gd` or any of the UI components, then it might mean that there's no logic script attached to one of the settings. Make sure all of the settings have a valid logic script attached to them.
___
```gdscript
>>"Invalid get index '<something>' (on base: 'Dictionary')"
```
* **On UI components**: If the invalid index is a number, then it might mean that the `Setting Index` on one of the components points to a setting that doesn't exist. Make sure all of your components have the correct setting index.
* **On a logic script**: If the invalid index is a string, then it might mean that the dictionary structure that was passed to the function was not correct. Check the value of the setting that's associated with that script and make sure it has the correct structure.
___
```gdscript
>>"Any other error related to value types"
```
* Make sure the `Setting Index` of your UI components are set to the correct setting
* Make sure the values of all of the settings have the correct structure for their logic scripts.
___
```gdscript
>>"The values seem fine in the GGS editor but I'm still getting index or type errors."
```
* Try reloading the editor once and check the values again. If that didn't have any results, check the `save_data.json` file located at `addons/GGS/` and make sure both the "default" key and "current" key on all of the settings have the correct structure. If not, you can simply fix the issue right in the file, save it, and then reload the GGS editor by pressing the **"Reload"** button.
___
```gdscript
>>"When I export the game, it crashes when I go into the settings menu."
```
* You might have forgotten to include JSON files when exporting your game. When exporting your game, click on the **"Resources"** tab and make sure `*.json` is included in the **"Filters to export non-resource files/folders"**.
* The `settings_data.json` must also be present at `addons/GGS/` when exporting the game. The game might crash or the settings might not work properly if this file is missing.
___
```gdscript
>>"When I export the game, my settings work but they don't seem to be saved because after I restart the game, they're back to their previous values."
```
* You might have exported the game as a debug build. When exporting the game, after you click on the **"Export Project"** button, make sure the **"Export with Debug"** option at the bottom-left corner of the popup menu is **unchecked**.