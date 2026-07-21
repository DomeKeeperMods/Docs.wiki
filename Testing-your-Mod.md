## Table of Contents

- [Switching to Dev Mode](#dev-mode)
- [Utilizing the Cheat Menu](#cheat-menu)
- [Exploring the Remote Tree](#remote-tree)
- [Testing for multiplayer](#multiplayer)
- [Testing Your Mod Zip Locally](#local-testing)
- [Testing Your Mod in Steam](#steam-testing)
- [Additional Godot Debugging Tools](#debugging-tools)

---

For effective development and optimization of your mod, frequent testing is a must.

# <a name="dev-mode"></a>Switching to Dev Mode

In `Game.tscn`, you'll find a variety of properties in the Inspector. One such property is `Dev Mode`. 

![wiki_testing_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/fdb2d7fc-b145-4f16-87bd-a0e251641d4d)

Once activated, `Dev Mode` runs the game with many debugging options and development tools. This mode also bypasses the intro sequence once the map finishes loading.

Within `Game.gd`'s `_ready()` function, you can adjust various startup defaults in `Dev Mode`, like the default keeper or the scene that loads on startup. Use these settings to streamline your testing process.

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

# <a name="cheat-menu"></a>Utilizing the Cheat Menu

While in Dev Mode, pressing `F1` during gameplay opens the cheat menu, which makes it easier to add gadgets, initiate enemy waves, accelerate mining, etc.

![wiki_testing_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/0bec5c12-c046-4d58-868e-ae8efef1db4d)

# <a name="remote-tree"></a>Exploring the Remote Tree

The Godot Engine offers a helpful feature called the `Remote Tree`. By clicking on `Remote` while the game runs, you can view the game's real scene tree.

![wiki_testing_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/e8957433-1ad9-4d56-bf9b-f07d69ccb6e8)

The `Remote Tree` allows you to view all nodes currently in the game, including your mod. In the Inspector, you can examine all real values or variables during runtime.

# <a mame= "multiplayer"></a>Testing for multiplayer

You simply can test the multiplayer scenario using the local splitscreen. But we generally recommend testing with multiple clients, which godot has a helpful debugging feature: multiple run instances. 

Navigate to Debug -> Customize Run Instances...

![multiplayer_1](https://github.com/user-attachments/assets/a09ab4cf-d7ce-4098-9e69-59cbfdfca4b0)

In here you can set the checkmark Enable Multiple Instances and set the amount of instances you want to start

![multiplayer_2](https://github.com/user-attachments/assets/8f09b9d8-f606-4d70-8b65-0530a9ab8f2a)

With that set, Godot will now always start the number of set instances which can be used to test in local network. 

# <a name="local-testing"></a>Testing Your Mod Zip Locally

You can test the mod in the zip file by placing it into a folder named `mods` in your Godot project (`res://mods/`).

# <a name="steam-testing"></a>Testing Your Mod in Steam

Test your mod via Steam by zipping your mod and placing it in the Steam Workshop folder in your Steam directory:

`...\Steam\steamapps\workshop\content\1637320\` (1637320 is Dome Keeper's Steam game id)

Here, create a new folder with an unused name and place your mod's [zip file](https://wiki.godotmodding.com/guides/modding/mod_structure/#zips). Now, when launching the game via Steam, your mod will appear in the list, allowing you to test it in Dome Keeper's live version.

# <a name="debugging-tools"></a>Additional Godot Debugging Tools

Godot provides various tools for debugging your mod, from breakpoints to a call stack. To get an overview of these options, we recommend referring to the [official Godot Engine documentation](https://docs.godotengine.org/en/3.6/tutorials/scripting/debug/overview_of_debugging_tools.html).
