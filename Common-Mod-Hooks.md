## `modInit()`
Initializing a mod can be a bit tricky. It's not always clear when a mod is completely loaded and at which point it is safe to execute certain code that tries to interact with Dome Keepers code.

A good example would be parsing additional YAML files for your mod.

To make this easier, we provide you with a function called `modInit()`.
To use this, your mods `mod_main.gd` script must be in the group `mod_init`.

Adding your mod to this group can be done by adding the following line to the scripts `_ready()` function:

```GDScript
func _ready():
   `add_to_group("mod_init")`
```

Then you can add the modInit() function and add what you need to do:

```GDScript
func modInit():
	Data.parseUpgradesYaml("res://mods-unpacked/Your-ModName/yaml/upgrades.yaml")
	GameWorld.unlockElement(UPGRADE_NAME)
```

## `level_ready` signal
A lot of times you want your mod to run code when a level is "ready" and loaded.
StageManager offers an useful signal for this: `level_ready`

One way of using this could look like this:

```GDScript
func modInit():
   StageManager.connect("level_ready", self, "testMod")

func testMod():
   Level.stage.applyGadget(UPGRADE_NAME)
```

## `prepareGameMode()`
This is especially relevant if you plan to change anything game mode related with your mod (or even want to add your own game mode!).
When a new game is started, `GameWorld.gd` will call a method called `prepareGameMode()` on all nodes that are in the group `gamemodes-prepare`.

The method is called with two parameters, the `modeId:String` which is the "name/id" of the game mode and `levelStartData:LevelStartData` which contains a lot of information relevant for generating the level.

An example of using this looks like this:

```GDScript
func _ready():
   add_to_group("gamemodes-prepare")

func prepareGameMode(modeId:String, levelStartData:LevelStartData):
   if modeId == "your-mods-game-mode-name":
      # change the loadout
```

## `parseUpgradesYaml()` / `parsePropertiesYaml()`
A **lot** of information in Dome Keeper is saved in it's original `upgrades.yaml` file in the top level project folder.

From the different game modes, keepers, domes, upgrades and much more. Every property is defined in `upgrades.yaml`.

It's also the file that will define how the tech tree looks. The vanilla `upgrades.yaml` is parsed at the **start of the game**.

To make it easier for mod creators to add new content or change the vanilla content we added a function to parse additional yaml files.
You can find the function in `Data.gd`.

A good example on how a new gadget can look like is available in the [Hydra Launcher's yaml file](https://github.com/DomeKeeperMods/DomeKeeper-HydraLauncher/blob/main/src/mods-unpacked/Raffa-HydraLauncher/yaml/upgrades.yaml).

This file's path is then used as a parameter on the `Data.parseUpgradesYaml(path:String)` function:

```GDScript
func modInit():
	var pathToModYaml : String = ModLoaderMod.get_unpacked_dir() + MYMODNAME_MOD_DIR + "yaml/"
	Data.parseUpgradesYaml(pathToModYaml + "upgrades.yaml")
```

This way, Dome Keeper will parse the file and add it to the gadgets and in-game, can also display the tech tree!

The similar function is `parsePropertiesYaml(path:String)` which is used to add or change game properties. We recommend looking into both vanilla yaml files to understand where and when to change or use which of the two files and their respective functions.