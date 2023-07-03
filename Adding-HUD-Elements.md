When planning to add a new HUD element, it's recommended to check out how the original HUD elements work.

As always when creating new mod content, it's best to look into the content that is already in the game. You can find some of the HUD elements in `res://content/hud`.

For this tutorial we won't go into too much detail on how Godot's UI system works or how the new HUD scene is created. If you are interested in a deep dive into nodes of the `Control` class, make sure to check out the [official documentation](https://docs.godotengine.org/en/3.6/tutorials/ui/index.html).

🚨 **If this is a bit too much for you**, feel free to copy the `content/hud/DrillbertSleepingIndicator.tscn` scene/file from the [Example Mod](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator) to your first mod.

## Adding the HUD element to the Game
Let's assume you created the new HUD elements scene, added a script extending `HudElement` ([more about this here](https://github.com/DomeKeeperMods/Docs/wiki/HudElement-class)) and setup working values for the HudElement properties.

The new scene is saved at `res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.tscn` - now let's add it to the game!

To do this, we need to add some code to our `mod_main.gd` file:
```GDScript
func _ready():
	ModLoaderLog.info("Done", MYMODNAME_LOG)
	add_to_group("mod_init")
	StageManager.connect("level_ready", self, "addDrillbertHud")

func addDrillbertHud():
	var hud = Level.hud.addHudElement({"hud": "mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.tscn"})
```

The `Hud.tscn` scene already has a method to add new HUD elements called `addHudElement` and we can get access to the Hud by using `Level.hud`.
We just need to wait until the Hud is ready.

To do this we connect our script to the `level_ready` signal of the `StageManager`. This is signal is emitted when the level is ready. We recommend checking out the [official docs about signals](https://docs.godotengine.org/en/3.6/getting_started/step_by_step/signals.html).

With this code, our new `addDrillbertHud()` method will be called each time a new level is ready. When we start the game and start a new game, we can see that the HUD element is added to the game's interface.

![wiki_tut_hud_element_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/17ba7a08-4fb2-4732-a127-9eede39ffc3d)

## Connecting the HUD element
There are a lot of ways to communicate between the extended `Drillbot.gd` script and our user interface.
One of the easiest ways to do this is by making use of the `Data` singleton / class.