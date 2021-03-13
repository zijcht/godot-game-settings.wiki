# GameSettings.tscn
`GameSettings.tscn` is the core component of this project. It handles everything from saving and loading settings to actually applying said settings to the game. It's located at `src/manager/GameSettings.tscn`.

Every child of the root `GameSettings` node represents a setting that can be changed. The script attached to each node is the logic script. It handles actually changing the specific aspect of the game related to that setting. For example, the script attached to `WindowSize` handles how the game changes the window size.

Common settings that are found in most games are available by default and you don't really have to change anything about the code to use them. You'd need to write your own logic for the custom settings of your own project however which is an easy task. Visit [Custom Settings](https://github.com/PunchablePlushie/godot_ggs/wiki/CustomSettings) page to learn more.

GGS uses the built-in `ConfigFile` class of Godot to save and load the settings. `ConfigFile` saves files in INI style and can parse files that are in INI style. You can see an example of this at the root directory, the `default_settings.cfg` file. If you're unfamiliar with INI files, it's basically a way of storing data by using key-value pairs under user-defined sections.
```ini
[section_name]
key_name1 = value
key_name2 = value
```

# Setup the GameSettings
After adding GGS to your project, you have to setup GameSettings so that it works properly.
## 1. Add to autoload
Add `GameSettings.tscn` to the autoload list. You can this through `Project/ProjectSettings/AutoLoad`.

## 2. Setup file path and default file
Select the root `GameSettings` node. It has two exported variables:
* Save Path: This is the save path for the file that's going to keep all the settings data. It can be named anything and it can have anything as its extension however I recommend using something explicit and easy to read such as "settings.cfg" or "game_settings.save".<br/>
Additionally, it's better to use `res://` when still debugging and making settings for your game but after you're done, you should use `user://` as the location.

* Default File: The file that contains the default settings data. The file must be INI styled and it *must* be provided, otherwise, GameSettings won't work properly. Check out `default_settings.cfg` for an example.

## 3. Add audio buses
You must add the audio buses of your game so that GameSettings can adjust them properly. Notice the `AudioVolume` node? Every child of this node will be considered an audio bus. So to add new buses, simply duplicate the `Master` node that's provided by default and rename it so that it **exactly** matches the name of your desired bus.<br/>
For example, let's say your game has three buses: *Master*, *Sfx*, *Music*. *Master* is already there. Duplicate the `Master` node twice. Name one "Sfx" and the other "Music". Voila! You're done.<br/>
If for some odd reason you don't or can't duplicate the `Master` node, you can also add a `Node` to the tree. Rename it to the bus name and make it a child of `AudioVolume`. After that, simply attached the script called `audio_volume.gd` to it. The script can be found at `src/manager/settings/audio_volume/audio_volume.gd`.

For more info about how the `AudioVolume` node works, visit [Audio Setting](https://github.com/PunchablePlushie/godot_ggs/wiki/Audio-Setting).

## 4. Add input actions
This is similar to the thing you did for audio buses. Except for this time, you add all of the input actions *that you want to be re-bindable*. You can see that by default it has two nodes: `move_left` and `move_right`. Similar to the audio buses, the name should match the action *exactly*. You define these actions in the Input Map (`Project/ProjectSettings/InputMap`). <br/>
There are two variants for the controls. One is for the keyboard controls called `KbControls` and the other is for the gamepad, called `GpControls`. If your game doesn't support a gamepad, simply remove all the children from `GpControl`.

For more info about setting up the Input Map and the Control settings in general, visit [Controls Setting](https://github.com/PunchablePlushie/godot_ggs/wiki/Controls-Setting).

## 5. Setup section and key names
You may have noticed that each setting (or child of setting in case of audio and controls) has two exported variables called `Section` and `Key`. <br/>
`Section` is the name of the section that corresponds to this setting and `Key` is the key name. For example, for the window size setting, the section name is "display" and the key name is "window_size". This will correspond to this value in the config file:
```ini
[display]
fullscreen = false
window_size = 1  #This value here

[audio]
master_volume = 0.8
```
Remember that you can change these default names to whatever you like, as long as they correspond to a valid key-value pair in your settings file.

### And you're done!
That's it for setting up the GameSettings. You may want to take a closer look at individual nodes, however.