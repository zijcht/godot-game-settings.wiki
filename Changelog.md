# 2.x Updates
## 2.3.1
* Fixed an issue where the would not unpause in the proper way when the keybind confirm dialog times out.

## 2.3.0
* GGS now supports analog stick inputs. So ggsKeybindGp components can now detect analog stick inputs (InputJoypadMotion) from the player.

## 2.2.1
* Fixed an issue where the name of the class `Utils` would conflict with the classes that are named the same in other plugins.

## 2.2.0
* Fixed focus issues when using the mouse to hover over the components.

## 2.1.0
* GGS now supports mouse buttons for keybinds. The keyboard keybind component now accepts mouse buttons when assignign a new key to an action.
* Slightly changed how the pausing works for the keybind popup dialog. Hopefully, It won't create issues anymore when you use get_tree().paused in your own game.

## 2.0.0
GGS has been completely reworked for the `v2.0` version. Instead of relying mostly on nodes themselves, GGS now optimizes plugin features of Godot to create an easier and more intuitive way to create and manage both settings and UI components.
* The way the user interacts with the plugin has been improved:
  * `GameSettings.tscn` is no more. The main manager is now called `ggsManager.gd`. Unlike the previous versions, users don't have to edit the core plugin code itself anymore to use GGS to it's full potential.
  * The plugin now adds a main screen editor to the Godot editor. Everything related to the plugin can be accessed through this new editor.
  * The settings are created and handled differently now. They're no longer node depedant, rather they're just entries in a dictionary. This makes it much easier to edit and maintain the settings list.

* The UI components have been reworked:
  * The Arrow List component uses texture for its arrows instead of text now.
  * The Keybind components (both keyboard and gamepad) now support glyph icons, in addition to just plain text. 
  * Components are no longer divided into "base" and "generic" groups.
  * Components can now be added to the scene through the main GGS editor. No more trying to find the component you want to instance in the Godot editor.
  * All components have a cleaner scene tree now. This makes modifying them through the Inspector much easier and adds more flexibility when designing the menu UI.
  * Three new components have been added: Text Field, Number Field, and Reset Button.

* Save data is handled differently now. Instead of using ConfigFile, GGS uses JSON files and dictionaries to save and load data.
* The way logic scripts are created and handled is slightly different now.
* Choosing a default value for each setting is done through the GGS editor and by using dictionaries, instead of the previous method of providing a default config file.
* The game settings should work properly after exporting the game now. The previous version had some issues with exporting.