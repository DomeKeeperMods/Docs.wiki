Knowing which script and which part of the script we want to modify, we can create a new script in our mod to extend or modify the behaviour of a vanilla script.

## Adding a new Script
Our first step will be to create a new script. We recommend mirroring the original project folder structure when doing so. This is technically not neccessary, but it's good practice and will make working on more complicated mods much more easy!.

Let's create the new script and the neccessary folders. First we need to add the `extensions > content > gadgets > drillbot` folders.

![wiki_extending_code_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/d98716d5-cbcc-4993-97e5-de5499cc5621)

After this, right click on the `drillbot` folder and click `New Script`. Let's call this script `Drillbot.gd`.

## Extending the vanilla script
This script will **extend** the vanilla `Drillbot.gd` script.

To tell Godot that this should happen, the **first line** in our new **modded** `Drillbot.gd` needs to look like this:
```GDscript
extends "res://content/gadgets/drillbot/Drillbot.gd"
```

To find the path to the vanilla script, just search for it in the File System, right click and select `Copy Path`:

![wiki_extending_code_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/65a6431e-4473-4c60-92be-2c93cccb5168)

To add functionality to our script, we need to *overwrite* the functions that are relevant for our mod, `goToSleep()` and `wakeUp()`:

```GDscript
extends "res://content/gadgets/drillbot/Drillbot.gd"

func goToSleep():
	print("Drillbert goes ZzZ...")

func wakeUp():
	print("Good morning Drillbert!")
```

Before we can do a first test in the game, we need to tell ModLoader that we have a file that needs to be extended.
To do this, we need to change some code in our `mod_main.gd`:
```GDscript
extends Node

const MYMODNAME_MOD_DIR = "Raffa-DrillbertSleepIndicator/"
const MYMODNAME_LOG = "Raffa-DrillbertSleepIndicator"

var dir = ""
var ext_dir = ""

func _init(modLoader = ModLoader):
	ModLoaderLog.info("Init", MYMODNAME_LOG)
	dir = ModLoaderMod.get_unpacked_dir() + MYMODNAME_MOD_DIR
	ext_dir = dir + "extensions/"
	
	# Add extensions
	ModLoaderMod.install_script_extension(ext_dir + "content/gadgets/drillbot/Drillbot.gd")
```

## First test run
💡 **Tip:** It will save you a lot of time testing your mod in Dev Mode, [read more about it here](https://github.com/DomeKeeperMods/Docs/wiki/Testing-your-Mod).

When we test it in the game now, it will print the command in the bottom center `Output` tab whenever Drillbert goes to sleep.
But you will also notice that Drillbert will not really go to sleep. This is because we **overwritten** the original functions from the vanilla script.

To still execute the original code from the extended script, we have to call the original methods. To do this, add a call to the original methods with a prefixed dot.
```GDScript
func goToSleep():
	.goToSleep()
	print("Drillbert goes ZzZ...")

func wakeUp():
	.wakeUp()
	print("Good morning Drillbert!")
```

Now, the original methods will be called by the game, following our new code! Great! Now we have everything setup to add a new Hud Element.

**✨ Next Step: [Adding HUD Elements](https://github.com/DomeKeeperMods/Docs/wiki/Adding-HUD-Elements)**