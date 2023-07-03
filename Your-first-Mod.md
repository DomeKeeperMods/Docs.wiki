## Creating a project to work on the mod
After [decompiling and importing Dome Keeper](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started) into the Godot Engine, you have a project that you can use to create and test your mod in.

You probably already have an idea for what you want to mod!

For this introduction, the plan is to add a "**Drillbert Sleep Indicator**" to the user interface of the game.
The finished example can be [downloaded here](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator).

![domekeeper_mod_drillbert_sleep_indicator](https://github.com/DomeKeeperMods/Docs/assets/9423774/9bd9ae77-c98f-44d3-962e-4af71f93dc45)

## Godot Engine & GDScript
If you are completely new to GDScript and Godot, here are a couple of resources to get you started:
- The ["Getting Started" section](https://docs.godotengine.org/en/3.6/getting_started/step_by_step/index.html) in the offial Godot docs.
- [GDQuest](https://www.gdquest.com/) offers a lot of free tutorials and fantastic courses.
- [Godot Recipes](https://kidscancode.org/godot_recipes/3.x/) by KidsCanCode

## GDScript Mod Loader
Dome Keeper is using [GDScript Mod Loader](https://github.com/GodotModding/godot-mod-loader) to load, manage and interact with mods.
You can find it's [documentation here](https://github.com/GodotModding/godot-mod-loader/wiki), explaining in more detail which file structure you need to create, which API methods are available and much more.

The most important documentation pages of the Mod Loader to get started are:
- [Mod Structure](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure)
- [Mod Files](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Files)
- [Mod Loader API](https://github.com/GodotModding/godot-mod-loader/wiki/ModLoader-API)

## Enable mods in the local project

To make Dome Keeper load the mods when you test the game locally, one setting must be enabled.
Find the `res://addons/mod_loader/options/profiles/current.tres` file in Godot's File System and double click it.

![wiki_first_mod_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/8b4238c3-9984-4e3e-9eb7-974c96358378)

🚨 **Make sure the `Enable Mods` checkbox is active in the Inspector (top right by default).**

## Creating a new mod
To start creating a new mod, we first have to create a couple of files ([GDScript Mod Loader docs](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure)).

The correct folder and file structure for a mod looks like this:
```
res://
└───mods-unpacked
    └───Author-ModName
        ├───mod_main.gd
        └───manifest.json
```
We recommend to create the folders from inside Godot.
For the main mod folder name (Author-ModName), you should select something short and unique.

With these two files and the folder name, your mod will be recognized by the Mod Loader.

Let's create those two files.

### manifest.json
In the `manifest.json`, general information about the mod is stored. The mod's name, author(s), website url, version information etc.
In our example, the file looks like this:
```json
{
	"name": "DrillbertSleepIndicator",
	"namespace": "Raffa",
	"version_number": "1.0.0",
	"description": "Adds a Drillbert Sleep warning indicator to the game's UI.",
	"website_url": "https://",
	"dependencies": [],
	"extra": {
		"godot": {
			"incompatibilities": [],
			"authors": ["Raffaele Picca"],
			"compatible_mod_loader_version": ["3.0.0"],
			"compatible_game_version": ["2.6"],
			"config_defaults": {}
		}
	}
}
```

### mod_main.gd
This is the mods main code file. Mods in Dome Keeper are written in the `GDScript` language (just like Dome Keeper itself).
There is an extensive documentation about GDScript over at the [Godot Engine docs](https://docs.godotengine.org/en/3.6/tutorials/scripting/gdscript/index.html).

💡 **Tip:** You can press `F1` (Alt+Space on Mac) inside the Godot Engine to open the Documentation Search.

In this file, your mod is initialized and setup.
You can find an example at the [Mod Loader Docs](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Files#mod_maingd), but in Dome Keeper, there is one additional part / method that can be very useful.

Here is the example code. You can get away with less, but this setup is easily expendable:
```GDScript
extends Node

const MYMODNAME_LOG = "Raffa-DrillbertSleepIndicator"

func _init(modLoader = ModLoader):
	ModLoaderLog.info("Init", MYMODNAME_LOG)

func _ready():
	ModLoaderLog.info("Done", MYMODNAME_LOG)
	add_to_group("mod_init")

func modInit():
	pass

```
The lines:
`add_to_group("mod_init")`
and
`func modInit():`
are specific to Dome Keeper. The first line will add the mod to the group `mod_init` and Dome Keeper will call the function `modInit()` after the game is done loading.

## Testing the Mod
With the directory and the two files created, we can already test our new mod in the game!
[Start the project](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started#starting-the-game) and click modding in the main menu.
If everything was done right, you should see your new mod in the list:

![wiki_first_mod_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/9c8d5e6f-97b8-4228-8e55-5289e34f6416)

**✨ Next Step: [Game Investigation](https://github.com/DomeKeeperMods/Docs/wiki/Game-Investigation)**