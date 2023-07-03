## Creating a project to work on the mod
After [decompiling and importing Dome Keeper](https://github.com/DomeKeeperMods/Docs/wiki/Devs:-Getting-Started#decompiling-and-running) into the Godot Engine, you have a project that you can use to create and test your mod in.

You probably already have an idea for what you want to mod!

For this introduction, the plan is to add a "**Kill Counter**" to the user interface of the game.

## Godot Engine & GDScript
If you are completely new to GDScript and Godot, here are a couple of resources to get you started:
- [GDQuest](https://www.gdquest.com/) offers a lot of free tutorials and fantastic courses.
- 

## GDScript Mod Loader
Dome Keeper is using [GDScript Mod Loader](https://github.com/GodotModding/godot-mod-loader) to load, manage and interact with mods.
You can find it's [documentation here](https://github.com/GodotModding/godot-mod-loader/wiki), explaining in more detail which file structure you need to create, which API methods are available and much more.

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

To make Dome Keeper load the mods when you test the game locally you have to change one setting in the mod profiles.


## Integrating the mod into the game
## Adding new properties to Data
## Overwriting a file
## Extending a file
## Testing your mod