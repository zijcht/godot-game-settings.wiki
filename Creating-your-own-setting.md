The premade settings that are in the project can be good enough depending on your project but you may need your own settings that are unique to your own project. You can easily create custom settings by using the basic components provided in the project.

## Choose your setting type
Depending on what you want to do, you should use different basic components. For example, if your game has flashing lights and you want to add a setting that can disable these lights, you should use a *bool setting* basic component. Or you can use an *arrow lsit* that has only two values in its list.<br/>
Choose the type of basic component that you want to use, create a new scene *without any root nodes*, and instance that component in the scene.

## Create your own script
After instancing the base component in a completely empty scene, simply detach the current script and attach a new script of your own to it. The script should extend the basic component's class. For example, if you're using a bool setting, it should extend `BoolSetting`. If you're using an arrow list, the script should extend `ArrowList`.

## Giving your setting functionality
All of the basic components have a function named `update_value` and this function is where the main magic happens. In order to extend the functionality of the basic component, simply call the function in your own script and write your own logic for changing settings.<br/>
However, calling `update_value` in your script overrides the `update_value` in the parent, which is the base component. So in order to also call `update_value` in the base component (which is required), simply write `.update_value` inside the `update_value` of your own script.<br/>
Let's look at an example. Let's go back to our flashing lights case. The code for changing the flashing lights settings could look something like this:
```gdscript
extends BoolSetting

func update_value(state: bool) -> void:
  .update_value(state) # We call update_value in the parent first thing.
  Global.disable_flashing_lights = state
```
`disable_flashing_lights` is a variable that's initialized in an autoload script called "Global". It's basically a script where we'd store all of our global variables. This is simply an example, and how you handle such cases completely depends on you and your project.

## Making a logic function
We can write the logic of our code in the `update_value` function, but there's an issue with that. The setting won't actually be applied at the start of the game if we do that. For example, in our case, disabling flashing lights wouldn't actually be applied to the game until we open our settings menu.<br/>
This is not ideal because we don't want the player to go to a settings menu each time we want to actually apply the settings to the game. In order to fix that issue, we should set up *SettingsManager* to run our logic code at the start of the game.<br/>
So instead of writing the logic of our setting, which in our example is:
```gdscript
 Global.disable_flashing_lights = state
```
we can write it in a function, in *SettingsManager.gd*. The we can simply call that function whenever we need to apply that setting to the game.
```gdscript
func logic_disable_flashing_lights(disabled: bool) -> void:
  Global.disable_flashing_lights = disabled
```
Now in the script for our actual setting node, we'll have:
```gdscript
extends BoolSetting

func update_value(state: bool) -> void:
  .update_value(state)
  SettingsManager.logic_disable_flashing_lights(state)
```

## Applying the setting at the start of the game
*SettingsManager* has a function called `apply_settings`. Make sure to add your logic function to `apply_settings` functions so that it gets applied to the game when it starts.
```gdscript
func apply_settings() -> void:
  # other logic functions
  # . . .
  # . . .
  logic_disable_flashing_lights(get_setting("accessbility", "flashing_lights"))
```

## And you're done!
And that'll be it for making the setting. Add your new and custom setting to your settings menu, set `section_name` and `key_name` and you should be good to go.<br/>
Remember that you can add anything to your own script. As long as it extends the class of the base component your using and as long as you also call `update_value` in the parent, it'll work.<br/>
You can check out the demo to see a simple example of creating your own setting in action.

### Note
Remember that you shouldn't call `_ready` on the parent if you're going to use it in your script. So don't do something like this:
```gdscript
extends ArrowList

func _ready() -> void:
  ._ready() # This is a no-no!
  # some code

func update_value(value: int) -> void:
  .update_value(value)
  # some code
```
`_ready` function will be called on the parent regardless. If you also use `._ready()`, you'll call the ready function twice on the parent, which can cause issues with signals and potentially other things.