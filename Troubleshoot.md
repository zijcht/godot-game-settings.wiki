# Plugin Data in Use / Safe Save Error
```
Safe save failed. This may be a permissions problem, but also may happen because you are running a paranoid antivirus. If this is the case, please switch
to Windows Defender or disable the 'safe save' option in editor settings. This makes it work, but increases the risk of file corruption in a crash.
```
Sometimes when exporting the project, Godot might give the above error multiple times during the export process. Unfortunately, I'm unclear on what the source of it is exactly. This seems to be especially prevalent in Windows. If you encountered this during the export process:
1. Restart the project and try again. Consider exporting the game before doing anything else in the project.
2. Temporarily disable your anti-virus.
3. Let Godot finish the process. It'll take a few seconds but Godot will be able to finish the export process. The exported executable should still work properly and all settings should function.
4. Disable Safe Save in the Editor Settings. Doing so you will no longer guarantee that files will be fully written by Godot (in the event of a crash or power failure). 

Please open an issue if you know the source of the issue or know how to solve it.

# Setting Type Error
```
Invalid type in function 'apply' in base 'Resource ()'. Cannot convert argument 1 from <somet_type> to <some_other_type>.
>>> ggs_globals.gd:63
```
When launching the game, you may encounter the above error, which leads to `ggs_globals.gd` line `63`. If so, check your setting scripts. Make sure the type the `apply()` method receives is correct. For example, your `apply()` method might expect a `bool` value but it's receiving a `String`.