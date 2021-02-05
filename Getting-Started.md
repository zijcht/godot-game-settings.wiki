# WIP
# Quick Start
In this guide, you'll see how you can use GGS to make a simple game setting menu and set it up properly so it saves the data and loads it upon game start.

## Before we begin...
It's recommended to use an entirely new project to follow this guide. That way you can familiarize yourself with the project without any distractions.<br/>
Do one of the following before continuing:
* Create a new Godot project. Go to the asset library and add GSS to the project.
* If you don't want to use the asset library, you can create an empty folder on your PC (on the desktop for example), make it a git directory and then pull the repository to that folder.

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
* Instance the **WindowFullscreenBool.tscn** scene as child of the Container. You can easily do this by clicking on the chain icon at the top and searching for the scene.<br/>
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