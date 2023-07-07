## Setting Up a Project for Modding
After [decompiling and importing Dome Keeper](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started) into the Godot Engine, you're ready to develop and test your mod in your project.

Assuming you already have an idea for your mod, this guide will walk you through adding a "**Drillbert Sleep Indicator**" to the game's user interface. You can check the finished example [here](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator).

![domekeeper_mod_drillbert_sleep_indicator](https://github.com/DomeKeeperMods/Docs/assets/9423774/9bd9ae77-c98f-44d3-962e-4af71f93dc45)

## Godot Engine & GDScript
If you're new to GDScript and Godot, here are some helpful resources:
- [Godot's official documentation](https://docs.godotengine.org/en/3.6/getting_started/step_by_step/index.html) contains a "Getting Started" section.
- [GDQuest](https://www.gdquest.com/) offers numerous free tutorials and excellent courses.
- [Godot Recipes](https://kidscancode.org/godot_recipes/3.x/) by KidsCanCode

## GDScript Mod Loader
Dome Keeper uses the [GDScript Mod Loader](https://github.com/GodotModding/godot-mod-loader) to load, manage, and interact with mods. Its [documentation](https://github.com/GodotModding/godot-mod-loader/wiki) provides detailed information on creating the required file structure, the available API methods, and more.

To get started, review the following Mod Loader documentation pages:
- [Mod Structure](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure)
- [Mod Files](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Files)
- [Mod Loader API](https://github.com/GodotModding/godot-mod-loader/wiki/ModLoader-API)

## Enabling Mods in the Local Project

For Dome Keeper to load mods when testing the game locally, enable a particular setting. Open the `res://addons/mod_loader/options/profiles/current.tres` file in Godot's File System and double-click it.

![wiki_first_mod_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/8b4238c3-9984-4e3e-9eb7-974c96358378)

⚠️ Ensure the `Enable Mods` checkbox is checked in the Inspector (usually in the top right).

## Crafting a New Mod
Start creating a new mod by first generating a few files ([GDScript Mod Loader docs](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure)).

The correct file and folder structure for a mod appears as follows:
```
res://
└───mods-unpacked
    └───Author-ModName
        ├───mod_main.gd
        └───manifest.json
```
We advise creating the folders within Godot. For the main mod folder name (Author-ModName), choose something short and unique. With these two files and the folder name, the Mod Loader will identify your mod.

Let's begin by creating these two files.

### manifest.json
The `manifest.json` file stores general information about the mod, including the mod's name, authors, website URL, version information, etc. Here's an example of what this file might look like:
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
This is the primary code file for the mod. Mods in Dome Keeper are written in `GDScript`, just like the game itself. Comprehensive documentation on GDScript is available at the [Godot Engine docs](https://docs.godotengine.org/en/3.6/tutorials/scripting/gdscript/index.html).

💡 **Tip:** You can press `F1` (or Alt+Space on Mac) within the Godot Engine to access the Documentation Search.

The example below is a starter code setup. It's easily expandable, and specific to Dome Keeper.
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
The lines `add_to_group("mod_init")` and `func modInit():` are specific to Dome Keeper. The first line adds the mod to the group `mod_init`, and Dome Keeper will call the

`modInit()` function once the game has finished loading.

## Mod Testing
With the directory and the two files created, you can now test your new mod in the game! [Launch the project](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started#starting-the-game) and click on modding in the main menu. If everything has been set up correctly, your new mod should appear in the list:

![wiki_first_mod_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/9c8d5e6f-97b8-4228-8e55-5289e34f6416)

**✨ Next Step: [Game Investigation](https://github.com/DomeKeeperMods/Docs/wiki/Game-Investigation)**