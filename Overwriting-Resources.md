## Overwriting Resources
Any resource can be *overwritten* in Godot using the engine's function `take_over_path` ([official docs](https://docs.godotengine.org/en/stable/classes/class_resource.html#class-resource-method-take-over-path)).

This is a very useful function to use in your mod.

A good way of handling this is by placing a file with the file name `overwrites.gd` in the top level folder of your mod.
The Mod Loader will then run the `_init()` function of this file on start up.

Here is an example:

```GDScript
func _init():
	var overwrite = preload("res://mods-unpacked/Raffa-HydraLauncher/overwrites/content/icons/hydralauncher.png")
	overwrite.take_over_path("res://content/icons/hydralauncher.png")
```

In this example we will take the `hydralauncher.png` and *virtually copy* it to `res://content/icons` allowing Dome Keeper to automatically find the icon for this mod's tech tree.

You can read more about this in the Mod Loader [docs about overwrites](https://github.com/GodotModding/godot-mod-loader/wiki/Overwriting-Game-Resources) or look inside the [Hydra Launcher mod `overwrites.gd`](https://github.com/DomeKeeperMods/DomeKeeper-HydraLauncher/blob/main/src/mods-unpacked/Raffa-HydraLauncher/overwrites.gd).

**⚠ You should be aware of one thing:**

Overwriting resource paths of already existing game resources can make it very hard for other mods to work.
If your mod overwrites important scripts like `StageManager.gd` or `LevelStage.gd` it is very likely that other mods break.

Please keep this in mind and [extend before overwrite](https://github.com/DomeKeeperMods/Docs/wiki/Best-Practices#extend-before-overwrite).

There are some use cases where taking over paths can be extremely useful like the mentioned icons.

There are some cases where Dome Keeper *assumes* files with a certain name convention in a certain folder (like eg. icons). In this case, using `overwrites.gd` is the perfect solution.