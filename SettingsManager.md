The *SettingsManager.tscn* is the core of the project. This is the node that handles most of the stuff such as saving, loading, and actually applying the settings to the game.

The scene should be added to the autoload list of the project otherwise none of the other components will work properly. You can do this by going to `Project > Project Settings > Autoload tab`.

## Saving and Loading Data
*SettingsManager* uses the built-in *ConfigFile* class of Godot to save data. The files have a similar syntax to `.ini` files and can have any extension and named anything. As long as they're formatted like an `.ini` file, Godot can parse the data and use it.<br/>
Some examples can be:
* config.cfg
* settings.cfg
* settings.save
* game_config.game_name
* reallylongnamenotsurewhyyouwouldwanttodothis.astupidlylongextensionwhichdoesntmakesense

## Exported Variables
*SettingsManager* has several exported variables. Setting these to proper values is essential for the manager to work properly.
| Variable | Description |
| --- | --- |
| `Save Path` | The location where the save file will be saved to and loaded from. It's recommended to use `res://` until you're done building your settings menu, after which you should change the path to `user://` which saves the file in the app data location of the OS. This path is different on each platform. You can see more info about it on [the Data Paths](https://docs.godotengine.org/en/3.2/tutorials/io/data_paths.html) page of the Godot documentation.
| `Default File` | An `.ini` formatted file that has the default values for each setting. The manager won't work properly without this. See `default_settings.cfg` in the root directory for an example.
| `Use Basic Window Scaling` | There are two types of premade nodes for scaling window. One uses simple scaling similar to the game Celeste. The other one is the classic "choose your resolution". You can only use one of them for your game and this setting determines which one you're going to use. Set this to false if you're planning to use *WindowResolution* nodes instead of *WindowScale* nodes. Enabled by default.
| `Min Window Scale` | Determines the minimum scale that the window can have. Defaults to 1. Has no effect if `Use Basic Window Scaling` is disabled.
| `Window Resolution` | A dictionary containing all of the available resolutions for the game. The key name should always be a number in form of a string, starting from 0. Each key number will correspond to an index when using *WindowResolution* nodes. Has no effect if `Use Basic Window Scaling` is enabled.
| `Use Slider For Audio` | Whether you want to use *AudioSlider* for audio settings or *AudioAL*. Setting it to true means you'll be using *AudioSlider*.
| `Audio Buses` | The list of audio buses that you'll be using for your game. Note that the names should be **exactly** the same as the bus names you define in the audio panel at the bottom of Godot editor.
| `Use Gp Settings` | Whether you want to be able to change gamepad controls when using *KeybindSetting* node. **This feature might not work as expected and might be buggy.**
| `Actions List` | The list of actions that you want to be rebindable. The action name should be exactly the same as the name you use in the Input Map.
| `Use Audio System` | If enabled, SettingsManager will play defined sound effects when selecting and focusing UI elements. You might want to keep this disabled if you use your own audio system.
| `Select Sfx`| Audio that'll be played when selecting an option such as pressing a button.
| `Focus Sfx` | Audio that'll be played when focusing an option such as hover over it with the mouse or selecting it using the keyboard buttons.
| `Error Sfx` | Audio that'll be played when the player cannot do something.

## Code
The code of the manager can be divided into three sections: Public methods, logic methods, and local utility methods.

All of the regular public methods (e.g. `get_setting`, `play_sfx`, etc) are easy to understand and are self-explanatory.

Logic functions are functions that handle the logic of changing each aspect of the game. For example `logic_fullscreen` contains actually *how* Godot should change the window to fullscreen. These functions are later called in other components such as *WindowFullscreenBool* or *AudioSlider*.<br/>
They're also used in the `apply_settings` function and `_apply_*_setting` utility functions.

Local utility functions are mainly functions made to make the code easier to read and maintain.