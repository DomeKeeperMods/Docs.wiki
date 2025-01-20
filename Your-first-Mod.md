## Table of Contents

- [Introduction](#intro)
- [Understanding Godot Engine & GDScript](#godot)
- [Working with GDScript Mod Loader](#gdscript)
- [Enabling Mods in the Local Project](#enabling)
- [Creating a New Mod](#creating)
  - [Mod Structure](#structure)
  - [manifest.json](#manifest)
  - [mod_main.gd](#mod_main)
- [Testing the Mod](#testing)
- [Next Step](#next)

---

# Introduction <a name="intro"></a>

In this guide, we're going to explore the process of setting up a project for modding. Specifically, we're adding a "**Drillbert Sleep Indicator**" to the game's user interface after [decompiling and importing Dome Keeper](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started) into the Godot Engine. For a glimpse of the finished mod, you can find it [here](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator).

![domekeeper_mod_drillbert_sleep_indicator](https://github.com/DomeKeeperMods/Docs/assets/9423774/9bd9ae77-c98f-44d3-962e-4af71f93dc45)

# Understanding Godot Engine & GDScript <a name="godot"></a>

Before diving into mod creation, familiarize yourself with GDScript and Godot if you're new to both. Here are a few resources to kickstart your learning:

- [Godot's official documentation](https://docs.godotengine.org/en/3.6/getting_started/step_by_step/index.html)
- [GDQuest](https://www.gdquest.com/)
- [Godot Recipes](https://kidscancode.org/godot_recipes/3.x/) by KidsCanCode

# Working with GDScript Mod Loader <a name="gdscript"></a>

Dome Keeper utilizes the [GDScript Mod Loader](https://github.com/GodotModding/godot-mod-loader) for mod loading, management, and interaction. Its [documentation](https://github.com/GodotModding/godot-mod-loader/wiki) provides in-depth guidance on the required file structure, available API methods, and more. Be sure to familiarize yourself with the following documentation pages:

- [Mod Structure](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure)
- [Mod Files](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Files)
- [Mod Loader API](https://github.com/GodotModding/godot-mod-loader/wiki/ModLoader-API)

# Enabling Mods in the Local Project <a name="enabling"></a>

To allow Dome Keeper to load mods when testing the game locally, you need to enable a specific setting. Navigate to the `res://addons/mod_loader/options/profiles/current.tres` file in Godot's File System and double-click it.

![wiki_first_mod_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/8b4238c3-9984-4e3e-9eb7-974c96358378)

⚠️ Ensure the `Enable Mods` checkbox is checked in the Inspector (usually in the top right).

# Creating a New Mod <a name="creating"></a>

Let's dive into creating a new mod. Start by generating a set of necessary files and directories as per the [GDScript Mod Loader docs](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure).

## File Structure <a name="structure"></a>

The correct file and folder structure for a mod appears as follows:

```
res://
└───mods-unpacked
    └───Author-ModName
        ├───mod_main.gd
        └───manifest.json
```

We advise creating the folders within Godot. For the main mod folder name (Author-ModName), choose something short and unique. With these two files and the folder name, the Mod Loader will identify your mod.

## manifest.json <a name="manifest"></a>

The `manifest.json` file stores crucial information about the mod. Here's an example of what this file might look like:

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
      "authors": ["Raffaele Picca"],
      "compatible_game_version": ["4.2.0"],
      "compatible_mod_loader_version": ["7.0.0"],
      "description_rich": "",
      "image": null,
      "incompatibilities": [],
      "load_before": [],
      "optional_dependencies": [],
      "tags": []
    }
  }
}
```

## mod_main.gd <a name="mod_main"></a>

This file represents the primary code for the mod, written in `GDScript`. For more guidance on GDScript, visit the [Godot Engine docs](https://docs.godotengine.org/en/3.6/tutorials/scripting/gdscript/index.html).

The example below is a starter code setup. It's easily expandable and specific to Dome Keeper:

```GDScript
extends Node

const MYMODNAME_LOG = "Raffa-DrillbertSleepIndicator"

func _init():
	ModLoaderLog.info("Init", MYMODNAME_LOG)

func _ready():
	ModLoaderLog.info("Done", MYMODNAME_LOG)
	add_to_group("mod_init")

func modInit():
	pass
```

# Testing the Mod <a name="testing"></a>

After setting up the directory and the two files, you can now test your new mod in the game! [Start the project](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started#starting-the-game) and click on modding in the main menu. If all is correctly set up, your new mod should appear in the list:

![wiki_first_mod_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/9c8d5e6f-97b8-4228-8e55-5289e34f6416)

## Next Step <a name="next"></a>

**✨ Once you have successfully tested your mod, proceed to the [Game Investigation](https://github.com/DomeKeeperMods/Docs/wiki/Game-Investigation) section for further development.**
