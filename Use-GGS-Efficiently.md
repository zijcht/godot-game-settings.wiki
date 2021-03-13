If you're new to GGS, go through the following articles one by one. It covers everything from using GGS without modifying anything to adding your own custom settings.

## Create a Project
I recommend using an empty project so that you can familiarize yourself with GGS without having to worry about everything else.
* Create an empty Godot project. From the assets library, search for "GGS" or "Godot Game Settings". Install the entire asset.

* Alternatively, if you use Git, you can create an empty folder, initialize it with Git and pull the repository. Open the folder with Godot once you're done.

## Step-by-Step Guide
### 1. [The GameSettings Scene](https://github.com/PunchablePlushie/godot_ggs/wiki/GameSettings)
`GameSettings.tscn` is the core component of GGS. It handles everything from saving and loading game settings, to actually applying said settings to the game. You find it at `src/manager/GameSettings.tscn`.