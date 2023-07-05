Testing your mod during development is something you want to do a lot of times.

## Switch to Dev mode
In `Game.tscn` you will find different properties in the Inspector. One of them is `Dev Mode`:

![wiki_testing_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/fdb2d7fc-b145-4f16-87bd-a0e251641d4d)

When this is checked, the game will run in Dev Mode, offering many options to debug and help with development of your mod.
The game will automatically skip the intro sequence when the map has finished loading.

Looking into `Game.gd`'s `_ready()` function, you can also change a lot of startup defaults when in Dev Mode.
There you can change things like the default keeper or which scene is loaded on startup.

Use this to make your testing easier and more efficient.
```GDScript
func _ready():
...
   if devMode:
      ...
      loadout.keeperId = "keeper2"
      ...
      StageManager.startStage("stages/title/title")
#     StageManager.startStage("stages/intro/intro")
#     StageManager.startStage("stages/landing/landing", [startData])
```

## Cheat Menu

In Dev Mode, you can press `F1` during the game to open the cheat menu. This makes it much easier to add a gadget, start enemy waves, speed up mining etc.

![wiki_testing_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/0bec5c12-c046-4d58-868e-ae8efef1db4d)

## Remote Tree
The Godot Engine has a very useful functionality called the `Remote Tree`.
By clicking on `Remote` (only available while the game is running), you can have a look into the real scene tree of the game.

![wiki_testing_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/e8957433-1ad9-4d56-bf9b-f07d69ccb6e8)

Here you can see all the nodes that are currently in the game, including your mod. In the Inspector you can inspect all the real values or variables during runtime.

## Testing your Mod Zip locally
By placing your mod's zip file into a folder called `mods` in your Godot project (`res://mods/`), you can test the mod in the zip file.

## Testing your Mod in Steam
You can zip your mod, just like you would do before uploading it into the Steam Workshop and test it via Steam. To do so, browse to the Steam Workshop folder in your Steam folder:

`...\Steam\steamapps\workshop\content\1637320\` (1637320 is Dome Keepers steam game id)

Here you can add a new folder with an unused name and place your [mods zip file](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure#zips).

When starting the game now through Steam, your mod will appear in the list and you can test it in the live version of Dome Keeper.

## More Godot Debugging tools
Godot comes with a lot of tools to debug your mod. From breakpoints, to a call stack, you can choose from a lot of options.
To get a good overview, we recommend visiting the [official Godot Engine documentation](https://docs.godotengine.org/en/3.6/tutorials/scripting/debug/overview_of_debugging_tools.html).