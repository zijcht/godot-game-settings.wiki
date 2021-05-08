# How to Use GGS
In this guide, you'll learn most of the things you need to know to use GGS effectively. For this guide, I recommend you download the [GGS Demo](https://github.com/PunchablePlushie/GGS-Demo) and follow along.
Should you encounter any errors during this guide, you can check out the [Troubleshoot page](https://github.com/PunchablePlushie/godot_ggs/wiki/Troubleshoot) to help you with resolving your issue.
___
# Installing GGS
Open the base version of the demo project and install GGS through the asset library. Alternatively, you can download the plugin from this page and manually add the `addon/GGS` folder to the base demo project.

After you're done, enable the plugin through `Project/Project Settings/Plugins`.

You might encounter an error mentioning that the `ggsManager` is not declared the first time you enable the plugin on a project. Simply ignore this error as it happens when `ggsManager.gd` isn't defined as an autoload. When the plugin is enabled, it'll automatically add the script to the autoload list. Simply restart the plugin (by disabling and enabling it again) and you're good to go.
___
# How GGS Works
The concept behind GGS is fairly simple. The user can create a list of settings, with each setting requiring a default value and a script. The user can then use components provided by GGS to execute these scripts with the correct values whenever a player interacts with that component.

`ggsManager.gd` handles saving and applying both user-defined settings related to the game and settings related to the plugin itself. Unlike the previous versions of GGS, as a user, you are not expected to change or understand the plugin code itself.

All settings are stored as JSON files. While in the editor, the JSON file is saved in the project directory at `addons/GGS/settings_data.json`. After the game is exported, however, the file is stored at `user://`. Learn more about the `user://` directory on the [Data Paths](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html#user-path-persistent-data) page of the Godot docs.
___
# Settings List
**The Settings List** is simply the list of all of the configurable aspects of your game. These can be traditional stuff like window size or controls, or they can be things unique to your own game.

## Adding a Setting
Click on the **"Game Settings"** icon at the top of the screen. This is the main GGS editor where you can define settings and their properties. Click on the **"Create Setting"** button to add a setting to the list.

## The Anatomy of a Setting
Each setting consists of 4 parts:
* **Index**: The index is the number displayed at the very left side of a setting item. You'll be using this to link components to their respective setting.
* **Name**: The name of the setting.
* **Value**: The default value for the setting. You can see and edit this by clicking on the **"Edit Value"** button which has the pencil icon. More on these later.
* **Script**: Each setting must have a script assigned to it so that it's executed when necessary. These scripts define what actually happens when the player interacts with a component or when a setting is loaded and needs to be applied to the game. In a way, these scripts contain the logic of the setting, hence the term "Logic Scripts". More on these later.

## Create a List
So go on ahead and create the following list. Don't worry about values or scripts for now. Just fill in the names with something similar and you're good to go.
<p align="center"><img src="https://i.imgur.com/zf9wDNi.png" width="300px"></p>

You might notice that every single aspect of the game has its own setting. So even though "kb_move_right" and "kb_move_left" are both technically in the same category of settings (Controls), they still have their own separate item in the Settings List. This is something to keep in mind when creating a list for your own game.

You can also guess that editing values and assigning scripts to all of these items might get quite cumbersome. Especially for settings that are similar or are of the same category (e.g. Audio and Control settings) as they use the same logic script and value structures. Fortunately, there are simple tools that can help you make that task much easier. More on them later.
___
# UI Components
There'd be no point in defining a settings list if your players couldn't interact with them, right? In this section, you'll learn how to choose suitable UI components based on each setting type and how to add said components to the scene tree.

## What Are Components?
The GGS components are basic Control-based nodes that are designed to execute the logic script of a setting when the player interacts with them. Unlike the components in the previous GGS version, these components are more flexible and their properties (e.g. size flags, range, rect, etc) can be modified far more easily.

## Choosing the Right Components
Click on the *"Add Component"* button on the toolbar. You can see that there are different components available and each component is suitable for a specific type of setting, depending on the type of values said setting takes.

For example, the "Fullscreen/Window Mode" setting in games is usually either "On" or "Off", AKA either `True` or `False`. This means any component that allows the player to easily switch between these two states is the most suitable one for it. So for our "Fullscreen" setting we can either use a *Boolean* component or an *Option List/Arrow List* component with only two list items.

You can learn more about each component on the [Components page](https://github.com/PunchablePlushie/godot_ggs/wiki/Components). Feel free to go through each component and familiarize yourself with the types of values they're compatible with.

## Adding Components to the Scene
Adding a component to the scene tree is really similar to how you add nodes in the Godot. Simply select a node, and add the component that you want through the **"Add Component"** menu. You will see that the component will be added as a child of the node that you had selected before.

When adding new components, you might notice that the newly added components are selected and inspected automatically. If you don't want this behavior, you can disable it in the **"GGS Settings"** tab by unchecking the **"Auto Select New Nodes"** option.

## Linking a Component to a Setting
Each component must be associated or linked to a specific setting in order to work properly. If you inspect the component that you just added, you can see that it has a property called **"Setting Index"**. This is the index of the setting that'll be associated with this component. Simply change the value to the index of your desired setting and you're done.

Now, when the player interacts with the component, the logic script of the setting associated with the component will be executed.

## Complete the OptionsMenu.tscn
In the demo project, you can find a scene called **"OptionsMenu.tscn"** located at `res://src/options_menu/OptionsMenu.tscn`. Open it and finish the menu by adding a suitable component for each setting. Don't forget to set the `Setting Index` of each component.
___
# Logic Scripts
As mentioned previously, logic scripts are just regular scripts that are assigned to a setting and contain the "logic" of what happens when the game needs to apply the said setting. This can be through interaction with a UI component or at the start of the game when `ggsManager.gd` loads and applies all settings.

## Assigning a Script
Assigning scripts to a setting is easy. Simply click on the *"Assign/Change Script"* button and you'll be greeted by the built-in script creation dialog of Godot.

The default path for where the logic script files are stored can be changed in the GGS settings. Once you're done creating your script, you can click on the *"Open Script"* button to open the script in the Script Editor.

For now, go ahead and assign the **"fullscreen.gd"** script to the **"fullscreen"** setting and don't worry about assigning script to other settings. The script is located at `res://addons/GGS/logic/fullscreen.gd`.

## The Structure of a Logic Script
There's only one rule when it comes to creating logic scripts:

* The script must have a function named `main` that takes only one argument and that argument should always be a dictionary.

You may notice the comments in the script as well. All of the default logic scripts provided by GGS are commented to provide info about the structure of the dictionary that they should receive in order to work properly.

## Default Logic Scripts of GGS
GGS comes with a few default logic scripts to help speed up the process of making a settings menu. These include scripts for changing:
* Fullscreen state
* Window size, through linear scaling or choosing a resolution
* Audio volume, both for slider components and for arrow lists
* Keyboard and Gamepad controls

You can find these scripts at `res://addons/GGS/logic/`.

## Assign the Rest of the Scripts
Go ahead and assign the correct scripts to other settings. To make things easier, you can copy the logic scripts in the GGS addon folder to the folder located at `res://src/setting_logic/`. Then change the default script path in the GGS settings to `res://src/setting_logic/`.

Some of the settings may not have logic scripts by default (such as audio mute ones). You can create these yourself. For example, the script for muting the audio of a specific bus would look something like this:
```gdscript
extends Node
# value: bool
#   Whether the bus is muted or not.
# bus_name: String
#   The name of the bus that'll be affected


func main(value: Dictionary) -> void:
   var bus_index: int = AudioServer.get_bus_index(value["bus_name"])
   AudioServer.set_bus_mute(bus_index, value["value"])
```
If you don't have the patience to write code for the other settings that don't have logic script by default, you can create a "blank" logic script like this so that you won't receive an error later:
```gdscript
extends Node


func main(value: Dictionary) -> void:
   pass
```
Or you can simply remove those settings from the list altogether.

## Copying and Pasting Scripts
Assigning scripts to settings can get quite annoying especially if they all use the same script such as the control settings. To remedy this, you can right-click on the **"Edit Script"** button and copy a script path. Then you can just assign the copied script to other settings by right-clicking on their **"Edit Script"** button and pasting the script path.
___
# Setting Values
Every setting in GGS has a default value. These values are all dictionaries and all UI components and `ggsManager.gd` expect a dictionary when they try to get a value from the save file. Additionally, the dictionary should always have a key named `"value"`. The components use and change the value stored in this key when the player interacts with them so having the key `"value"` is mandatory.

## Why a dictionary?
The default value is a dictionary because it allows to pass multiple arguments to the `main` function in the logic scripts while still keeping the GGS code clean and fairly unified without making a lot of "exception" versions of the UI components or defining "exceptions" in the `ggsManager.gd` when loading settings.

With dictionaries, you are essentially passing named arguments to the `main` function. Please note that however, due to limitations of the components, only the value stored in the `"value"` key is dynamic and can be changed using the UI components. The value of the other keys will stay static.

## Defining/Changing a Default Value
You can inspect the default value of a setting by clicking on the **"Edit Value"** button. When you do so, the index of the currently inspected setting will be highlighted and you'll be able to see and edit the dictionary on the right side of the GGS editor.

As mentioned previously, the `"value"` key is essential so you cannot change the key name or remove it. You can however change the value type that'll be stored in the key. Using the dropdown menu to the right, you can choose the type of value that the key will hold:
* Boolean: A boolean value. Either `True` or `False`.
* Number: A float value. An integer value is not available because when saving numbers to a JSON file, all integers are converted to float anyways.
* String: A String value.

You can add keys to the dictionary using the "+" button and you can remove keys using the "-" button on the right side of each key. You can also safely change the key name, value, and value type of any key at any time.

Remember that you should press ENTER on the input fields to actually confirm the value. A red input field means an unsaved value.

## Making a Working Dictionary
The structure of each dictionary is different for each setting type and that structure depends on the logic script that the setting will use. For example, the audio volume script takes a dictionary with a float `"value"` and a `"bus_name"` that is a string. So the dictionary for an audio volume setting would look something like this:
<p align="center"><img src="https://i.imgur.com/Taa1T9w.png"></p>
The dictionary structure that the default logic scripts use is provided as comments in each script.

## Copying and Pasting Values
Just like scripts, defining the value of similar settings can be a pain. And just like scripts, you can copy the default value of each setting and paste it in other settings. Simply right-click on the **"Edit Value"** button to access the dropdown menu.
___
# Test the Demo
You can go ahead and press F5 to launch the main scene of the project (which is **"Main.tscn"**). Press ESC and see if you can change the settings. Close the game, reopen it, and see if your changes persist through different sessions.

Also feel free to check out the finished version of the demo if you want to compare things.

You can check out the [Troubleshoot page](https://github.com/PunchablePlushie/godot_ggs/wiki/Troubleshoot) if you're having trouble.
___
# Export the Game
There wouldn't be any point to all of this if the settings didn't work that well after the game was exported.

In order to make sure that everything works fine after exporting the game, you have to remember a few things. When exporting the game:
* You must make sure JSON files are exported with the game. To do so, select the **"Resources"** tab in the Export window and add `*.json` to the **"Filters to export non-resource files/folders"**.
* The `settings_data.json` must still be present at `addons/GGS/`.
* The first time the game is launched, the setting values will be equal to what they were at the time of exporting the game. So make sure you reset the values to default before exporting the game. You can easily do this using the [Reset Component](https://github.com/PunchablePlushie/godot_ggs/wiki/Components#reset-button). Alternatively, you can keep a copy of the `settings_data.json` that contains the proper starting values and simply replace the old data with the copy when you're about to export the game.
* And finally, you must make sure the game is **NOT** exported with debug. When you click on the **"Export Project"**, uncheck the **"Export With Debug"** option at the bottom-left side of the popup window.
___
# Congratulations!
If you exported the demo and it worked properly, then well done! You've successfully made a working game settings menu. Remember to take a look at other pages of the wiki to familiarize yourself further with GGS.

Please post any bugs or issues that you encounter on the [issues page](https://github.com/PunchablePlushie/godot_ggs/issues) and thank you for using GGS.