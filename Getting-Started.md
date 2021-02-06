# Quick Start
In this guide, you'll see how you can use GGS to make a simple game setting menu and set it up properly so it saves the data and loads it upon game start.

## Before we begin...
It's recommended to use an entirely new project to follow this guide. That way you can familiarize yourself with the project without any distractions.<br/>
Do one of the following before continuing:
* Create a new Godot project. Go to the asset library and add GSS to the project.
* If you don't want to use the asset library, you can create an empty folder on your PC (on the desktop for example), make it a git directory, and then pull the repository to that folder.

## Setting up the Manager
The **SettingsManager** scene is the core of the project. This is where most of the magic regarding saving, loading, and actually changing the game settings happen.

You can find the scene at `src/SettingsManager.tscn`. Upon opening the scene and selecting the root node, named "SettingsManager", you can see that there are a few exported variables that you can set. You can read more about all of these on the [SettingsManager page](https://github.com/PunchablePlushie/godot_ggs/wiki/SettingsManager) but for now, we're only interested in **Save Path** and **Default File**.<br/>
* **Save Path** is where the final config file will be saved. For your own project, you might want to keep this as `user://<file_name>.<extension>`, but for this guide, we'll save the file to our project root. So set **Save Path** to `res://settings.cfg`.<br/>
* **Default File** is essentially an `.ini` file with the default values for our settings. If you don't know how to write an `.ini` file, you can simply take a look at the *default_settings.cfg*.<br/>
An `.ini` file is made of *sections* and each *section* has at least one *key*. Take a look at the code below:
```ini
[section_name]
key_1 = value
key_2 = value
```
You should create your own default file for your own game but for the purposes of this guide, the default file that's already with the project will do.

After doing that, make sure you add **SettingsManager* to the autoload list. You do that by going to `Project Menu > Project Settings > Autoload Tab`.

## Making the settings menu
Now that we're done setting up our manager, we can go ahead and make a settings menu.
* Create a new scene and add a **Control** node as its root.
* Add a **VBoxContainer** node to the scene and name it "Container",
* Instance the **WindowFullscreenBool.tscn** scene as a child of the Container. You can easily do this by clicking on the chain icon at the top and searching for the scene.<br/>
If you're having trouble finding the scene, the scene is located at `src/generic_components/window_fullscreen/WindowFullscreenBool.tscn`.
* Now do the same for these other scenes:
  * WindowScaleAL
  * AudioSlider
  * KeybindSetting
  * KeybindSetting

You can find all of those scenes in `src/generic_components`.
Your scene tree should look like something like this:
<p align="center">
<img src="https://i.imgur.com/1mAvwQg.png" alt="scene tree preview">
</p>

## Setting up the nodes
If you select any of the newly added nodes, you can see that all of them have two common exported variables: `Section Name` and `Key Name`.
These variables are used to determine where the data will be saved in the config file. For example, the section name of the fullscreen setting is "display" and the key name is "fullscreen". So the node saves the data under the "display" section and in the "fullscreen" key.

```ini
[display]
fullscreen = false  # Value will be saved here
window_scale = 2
```

The premade nodes already have their section-key information, but feel free to change them. Remember that the sections and keys must correspond to the sections and keys in your default settings file (which is `default_settings.cfg` in this case).

***

You can also see that all the nodes have an option called `Starts With Focus`. If this option is checked, the node grabs focus at the start of the scene. Please note that only one node should start with focus, typically the first item in the menu.<br/>
So go ahead and enable `Starts With Focus` on the fullscreen node.

***

Now let's set up the **WindowScaleAL** node so that it scales our game the way we want it. The *AL* in the name stands for "Arrow List" which is simply a list of items that you can select using two arrows. All arrow lists have an `options_list` exported variable. This is the list of the options available. Click on the exported variable and you can see that it's a string array. Remember that the text that you enter is simply the label for each option, the actual value that'll be saved in the config file is the index of that item (e.g. 0, 1, 2, etc).

Create this array using the editor: `["x2", "x3", "x4", "x5"]`. You should have something like this in the end:
<p align="center">
<img src="https://i.imgur.com/ooBmmd1.png" alt="scene tree preview">
</p>

But we still have an issue. **WindowScaleAL** scales the window up or down using the formula `(current_list_index + 1)`. So right now, the option "x2" actually scales the window by **1** because the index of it is **0** and `(0 + 1) = 1`. The same goes for the rest of the options. That is because our **minimum scale** is set to 1. If we go back to our *SettingsManager*, you can see that there's an exported variable called `Min Window Scale`. Simply set that to 2 and we should be good to go.

***

Now let's move on to **AudioSlider**. The only different thing here is the `Bus Name` variable, which is the name of the audio bus that this setting is going to affect. Right now, we only have one bus, called "Master", so the `Bus Name` should be set to "Master" which it is by default.<br/>
You can add or remove audio buses if you click on the "Audio" button at the bottom of the editor. Remember to also update the list of audio buses in the *SettingsManager* (using the `Audio Buses` exported variable).

You can also change the setting name using the `Setting Name` exported variable. In this case, simply set it to "Master Volume" if it's not that by default.

***

For our final setting type, we're going to change keybindings. You can see some familiar variables in the exported variables. The only new variable is the `Action Name` variable which corresponds to the input action that you're going to change. You can change your input actions in the **Input Map** section of the project settings.

Rename the first keybind setting to "Move Left" and rename the second one to "Move Right". Select the second one and set the variables like so:
* *Setting Name*: Move Right
* *Section Name*: controls
* *Key Name*: move_right
* *Action Name*: move_right

***

Now run the scene and play around a bit. Close the game and rerun the scene. You can see that your settings are saved and loaded properly.

This is how you can create a simple settings menu without really changing anything in the code. If you want more, however, such as creating your own settings, you should definitely check the code. Check the rest of the wiki for detailed info about how everything works and how you can make your own settings using the base components such as the *Arrow List*.